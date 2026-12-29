# Lesson 5 Assessment — Firecrawl Integration

**Topic 17 | Automated Knowledge Base Sourcing Agent**  
**Stack:** Firecrawl API • n8n • Hugging Face Embeddings • Pinecone  
**Documentation date:** 29 December 2026

## Project overview

This project provides asynchronous web crawling of public documentation, conversion to clean Markdown, structured page metadata retrieval, and a RAG ingestion pipeline. The eight-node indexing workflow matches the requested assessment design. A separate crawl-initiation workflow supplies credential checks and bounded exponential retries. A secondary content-processing workflow can export RAG-ready chunks without a vector database.

**Verification status:** Workflow JSON, connectivity between nodes, and isolated JavaScript tests were checked offline. Live Firecrawl authentication, crawling, webhook callbacks, embeddings, Pinecone indexing, public GitHub publication and demonstration video are not yet evidenced. Do not mark these tests passed until you execute them.

## Repository structure

Place the existing downloadable artifacts in a repository using this layout:

```text
firecrawl-rag-knowledge-base/
├── README.md
├── workflows/
│   ├── Topic_17_Firecrawl_01_Crawl_Initiation.json
│   ├── Topic_17_Firecrawl_Pinecone_RAG_Workflow.json
│   └── Topic_17_Firecrawl_02_RAG_Content_Processing.json
├── postman/
│   └── Firecrawl_Assessment.postman_collection.json
├── docs/
│   └── Lesson_5_Firecrawl_Integration_Assessment_Support.pdf
├── evidence/
│   └── (redacted screenshots from verified executions)
├── .env.example
└── .gitignore
```

The Postman collection, .env.example, Git repository, and actual execution screenshots must be added during completion; they are not included in these two documentation files. Export the Postman collection without saved secret values.

## Architecture

```mermaid
flowchart LR
    S[Start webhook] --> C[Credit check]
    C --> I[Initiate crawl]
    I --> F[Firecrawl asynchronous job]
    F -->|crawl.completed| W[Webhook]
    W --> H[HTTP Request: fetch results]
    H --> L[Item Lists / Split Out]
    L --> J[Code in JavaScript]
    J --> P[Pinecone Vector Store]
    E[Hugging Face Embeddings] -. embeddings .-> P
    D[Default Data Loader] -. documents .-> P
    T[Recursive Character Text Splitter] -. splitter .-> D
```

Use workflow 01 + the eight-node Pinecone workflow for the assessed end-to-end path. Workflow 02 is an **optional alternative** output path for RAG-ready JSON; do not send a callback to both unless intentionally maintaining separate outputs.

## 1. Developer environment and credentials (Exercise 1)

1. Register at https://firecrawl.dev and generate an API key. Verify that credits are available.
2. In n8n, create a **Bearer Auth** credential with the Firecrawl API key (the node adds the Bearer prefix).
3. Create a **Header Auth** credential for the start webhook (for example header `X-Topic17-Key`).
4. Create another **Header Auth** credential for the completion/indexing webhook: name `X-Firecrawl-Callback-Token`, value a strong random secret.
5. Create a Hugging Face API access token, grant the appropriate inference permissions, and configure the n8n Hugging Face credential.
6. Create a Pinecone API key and configure its n8n credential. Use an accessible existing index named `firecrawl-knowledge-base`, or select a different index explicitly.

For a self-hosted n8n instance, have the administrator configure the real callback token securely in the runtime environment (or an approved secret store). Use the same value in the webhook's Header Auth credential. The start workflow references `$env.FIRECRAWL_CALLBACK_TOKEN`; if access is disabled, ask the administrator to provide an approved secret expression, or run the manual Postman route below.

Example **.env.example** (placeholders only; do not commit a real .env):

```dotenv
FIRECRAWL_CALLBACK_TOKEN=
```

Postman environment variables (mark secret values sensitive; never export actual values):

- `firecrawl_api_key`
- `firecrawl_base_url` = https://api.firecrawl.dev/v2
- `crawl_id` = returned job ID
- `n8n_start_url` = start workflow production URL
- `n8n_index_url` = indexing webhook production URL
- `n8n_start_key`
- `firecrawl_callback_token`

Authentication/credits request:

```http
GET https://api.firecrawl.dev/v2/team/credit-usage
Authorization: Bearer {{firecrawl_api_key}}
```

Expected: HTTP 200, success true, data.remainingCredits and data.planCredits. Capture a redacted response. The initiation workflow gates the requested five-page crawl on available credits.

## 2. Start and complete the asynchronous crawl (Exercises 2–3)

The course requirement refers to API v1. This implementation deliberately uses documented API **v2**, with `limit` and `maxDiscoveryDepth` at the top level of the request.

### Automated mode (recommended)

1. Import the start and Pinecone workflows into n8n.
2. Bind the credentials in all applicable nodes.
3. Publish the Pinecone workflow first. Copy the production URL ending in `/webhook/topic17-firecrawl-vector`.
4. Open **Validate and Configure** in workflow 01 and replace the callback URL placeholder with the Pinecone workflow production URL. Configure the callback token as described above. The start workflow sends the callback header to Firecrawl.
5. Publish the start workflow. Send the request below, adding its configured header authentication.

```http
POST {{n8n_start_url}}
Content-Type: application/json
X-Topic17-Key: {{n8n_start_key}}
```

```json
{
  "url": "https://docs.firecrawl.dev",
  "limit": 5,
  "maxDepth": 2
}
```

Expected: HTTP 202, submitted status, crawl ID and status URL. Firecrawl delivers the completion event to the indexing webhook after the crawl finishes. The indexing webhook acknowledges receipt immediately; successful acknowledgment alone does not demonstrate successful vector storage.

### Manual API verification (Postman)

In Postman, create a collection and add these requests. The request to initiate a crawl consumes credits; only run it when ready to test.

```http
POST {{firecrawl_base_url}}/crawl
Authorization: Bearer {{firecrawl_api_key}}
Content-Type: application/json
```

```json
{
  "url": "https://docs.firecrawl.dev",
  "limit": 5,
  "maxDiscoveryDepth": 2,
  "allowExternalLinks": false,
  "allowSubdomains": false,
  "sitemap": "skip",
  "scrapeOptions": {
    "formats": ["markdown"],
    "onlyMainContent": true,
    "excludeTags": ["nav", "footer", "header", "script"]
  }
}
```

Expected: successful response with `id`. Save it as the `crawl_id` environment variable. Optional Postman **Tests / Post-response** script:

```javascript
pm.test("Crawl accepted", () => {
  pm.response.to.be.success;
  const result = pm.response.json();
  pm.expect(result.success).to.eql(true);
  pm.expect(result.id).to.be.a("string");
  pm.environment.set("crawl_id", result.id);
});
```

```http
GET {{firecrawl_base_url}}/crawl/{{crawl_id}}
Authorization: Bearer {{firecrawl_api_key}}
```

Wait until the response status is `completed`; avoid aggressive polling. Inspect every page's `markdown`, `metadata.title`, `metadata.description`, and `metadata.sourceURL` (or `metadata.url`). Follow any returned `next` URL only if it belongs to the same Firecrawl job. Capture the completion response with secrets redacted.

If no callback was configured on this manual crawl, manually trigger the indexing workflow once the crawl is completed:

```http
POST {{n8n_index_url}}
Content-Type: application/json
X-Firecrawl-Callback-Token: {{firecrawl_callback_token}}
```

```json
{
  "crawlId": "{{crawl_id}}"
}
```

For an actual Firecrawl callback, the payload includes the event type `crawl.completed`, success true and the crawl `id`. The workflow accepts either that completion event or the manual crawlId payload. Do not invoke the manual path after the automatic callback indexed the same job, because insert mode may generate duplicates.

## 3. Eight-node n8n ingestion pipeline (Exercise 4)

| Node | Configuration and purpose |
| --- | --- |
| Webhook | POST, path `topic17-firecrawl-vector`, Header Auth, immediate acknowledgment. |
| HTTP Request | Authenticated GET /v2/crawl/{crawlId}; validates ID and completion-event type; bounded same-job pagination; fixed-delay GET retries. |
| Item Lists (Split Out) | Split `data` into individual pages under `page`; keep other fields including status. |
| Code in JavaScript | Check completed status, filter empty/failed pages and unauthorized source hosts, deduplicate source URLs within the run, preserve titles/descriptions/URLs in the pages array and aggregate Markdown bundle. |
| Pinecone Vector Store | Insert Documents; index `firecrawl-knowledge-base`, namespace `topic17-firecrawl`. |
| Embeddings Hugging Face Inference | Example model `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions). Select a supported hosted model/endpoint. |
| Default Data Loader | JSON, load specific data via `$json.pageContent`; custom splitter; metadata: crawlId, sourceURLs, pageCount. |
| Recursive Character Text Splitter | 1000 characters per chunk, 100-character overlap. |

### Important metadata decision

The supplied eight-node export intentionally bundles the validated pages into one item because n8n AI sub-node expressions can resolve to the first input item. The bundle retains individual page title, description and source URL in the Code output and in the text, but the stored vector metadata is aggregate (crawlId, sourceURLs and pageCount). It does **not** guarantee exact page-level title and source metadata on every vector chunk.

For the assessment's strict Exercise 5 metadata criterion, enhance the workflow before final submission: modify the Code node to output one item per page, insert a **Loop Over Items** node (batch size 1) before Pinecone, connect the Pinecone success output back to the loop, and map the Data Loader metadata to `$json.title`, `$json.sourceURL`, `$json.description`, and `$json.crawlId`. Keep the same attached splitter and embeddings nodes. The eight-node export does not include this optional ninth node or its tested configuration. A single-page crawl is useful for initial testing but is not sufficient evidence of multi-page metadata accuracy.

## 4. Generate embeddings and store vectors (Exercise 5)

- Create/select a dense Pinecone index with cosine similarity and **384 dimensions** for the configured example model. If you choose another model, use its actual embedding dimension. Ensure the model is reachable through your Hugging Face account; hosted availability can change.
- In n8n, select your Hugging Face credential, your Pinecone credential, and the actual index in the Pinecone node.
- Run a completed crawl through the workflow and observe the splitter, embeddings, Data Loader, and Pinecone nodes. Verify the Pinecone namespace contains vectors.
- Inspect metadata in selected stored records. Confirm page title and source URL on individual chunks after the page-level enhancement. Query the index with a relevant question using the same embedding model; compare returned source and text with the crawled documentation.
- Do not clear the namespace unless you intentionally want to delete its contents. The supplied insert-mode workflow is not an idempotent upsert workflow.

## 5. Test plan (Exercise 6)

| Test | Procedure / expected outcome | Current evidence |
| --- | --- | --- |
| T01 | Valid credentials + credit request returns remaining credits | Live pending |
| T02 | POST crawl returns crawl ID; limit 5, depth 2 | Live pending |
| T03 | GET completed crawl returns clean Markdown and metadata | Live pending |
| T04 | Completed callback or manual ID executes 8-node pipeline | Live pending |
| T05 | Multiple page items produce metadata-preserving bundle; blank/duplicate sources filtered | Isolated JavaScript/topology checked; live pending |
| T06 | Incomplete crawl status rejected; invalid callback/ID blocked | Isolated logic checked; live pending |
| T07 | Text split creates bounded chunks; embedding call succeeds | Live pending |
| T08 | Pinecone namespace count increases; actual vector metadata inspected | Live pending |
| T09 | 429 retries 2, 4, 8 seconds in initiation flow; Retry-After respected within configured safety bound | Isolated logic checked; live pending |
| T10 | Query relevant documentation using the same model; retrieve appropriate sources | Live pending |
| T11 | GitHub public access and video links confirmed | Submission pending |

For each live test save: timestamp, execution ID, crawl ID, relevant HTTP code, expected and actual results, Pinecone vector count before/after, and screenshot filename.

## 6. Evidence and submission

- Screenshot 01: Firecrawl developer dashboard and credits (mask the key).
- Screenshot 02: successful authenticated API request.
- Screenshot 03: asynchronous crawl initiation with limit/depth and crawl ID.
- Screenshot 04: completed status, Markdown and metadata.
- Screenshot 05: n8n canvas and execution status.
- Screenshot 06: Code output and splitter/chunks.
- Screenshot 07: successful embeddings + Pinecone insert node execution.
- Screenshot 08: Pinecone index, namespace, vector count and sample metadata.
- Screenshot 09: semantic retrieval test.
- Screenshot 10: public GitHub repository checked while signed out.

**Loom/YouTube demonstration:** record 3–5 minutes showing the above steps; use actual successful runs and clearly identify any synthetic QA inputs. Do not show credentials. Add the real public repository URL and video URL to the LMS. Verify both are accessible without privileged account access.

### Laptop/repository hygiene

Create a .gitignore containing:

```gitignore
.env
.env.*
!.env.example
*.key
*.pem
postman/*environment*.json
```

Review every exported workflow, Postman collection and screenshot for API keys, bearer tokens, callback credentials and private content before publishing. Only upload sanitized evidence. Never commit secrets; rotate any that were inadvertently exposed.

## Challenges, assumptions and known limitations

- The supplied requirement references Firecrawl v1; v2 is used and documented explicitly.
- The older Item Lists node is represented by Split Out in current n8n.
- Web crawling is restricted to permitted public documentation at docs.firecrawl.dev, at most five pages and depth two. The site must permit crawling.
- The asynchronous start requires a reachable HTTPS callback and configured secret. Header authentication is provided; Firecrawl HMAC signature verification is not implemented in the supplied workflow. Use a trusted verifying gateway for production.
- The bounded exponential 429 retry logic is in workflow 01 and the optional processing workflow; the eight-node indexing workflow uses fixed-delay GET retries, not exponential retry.
- The vector workflow keeps source metadata in its Markdown bundle, but precise per-page vector metadata needs the page-level enhancement and a live test.
- Persisted deduplication/replay protection is not implemented in Pinecone insert mode. Run once per crawl or design deterministic upserts before production.
- Hugging Face model hosting, API credits, network access, and all external service integrations must be confirmed in the trainee's environment.
- No live successful execution, Pinecone vector count, public repository URL or recorded video was supplied when this README was prepared.

## References

- Firecrawl Crawl: https://docs.firecrawl.dev/features/crawl
- Firecrawl Credit Usage: https://docs.firecrawl.dev/api-reference/endpoint/credit-usage
- Firecrawl Webhook Events and Security: https://docs.firecrawl.dev/webhooks/events and https://docs.firecrawl.dev/webhooks/security
- n8n Split Out: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitout/
- n8n Pinecone Vector Store: https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.vectorstorepinecone/
- n8n Default Data Loader: https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.documentdefaultdataloader/
