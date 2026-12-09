# Module 7: Planning an MCP Server for a RESTful Application

**Student:** Vivianna Solis  
**Project:** Open Library Book Search and Recommendation MCP Server

## A. Underlying API Selection

This project extends my Module 4 Open Library book search application. Open Library provides public bibliographic metadata, including titles, authors, work identifiers and first publication years. It is suitable for AI integration because its structured JSON responses can support natural-language book discovery and comparison without requiring the model to construct HTTP requests.

The public search endpoint is `https://openlibrary.org/search.json`. My proposed Flask REST service will wrap this endpoint and maintain a separate SQLite collection of user recommendations. Open Library itself will not be modified by the application. The local recommendation collection will support all four CRUD operations.

### Extended REST contract

| Operation | Method and path | Input | Successful response |
|---|---|---|---|
| Search | GET /api/books?title=...&limit=10 | Title, limit | 200, normalized book list |
| Read | GET /api/recommendations | None | 200, recommendation list |
| Read one | GET /api/recommendations/{id} | Positive integer ID | 200, recommendation object |
| Create | POST /api/recommendations | Recommendation JSON | 201, created object and Location header |
| Replace | PUT /api/recommendations/{id} | ID and complete recommendation JSON | 200, updated object |
| Delete | DELETE /api/recommendations/{id} | ID | 204, empty body |

A recommendation contains `book_title` (2–150 characters), `reviewer_name` (2–80 characters), `rating` (integer 1–5), and optional `comments` (maximum 500 characters). The server assigns the ID. PUT replaces the complete editable representation; omitted comments become empty. Missing records return 404; invalid input returns 400; unauthorized requests return 401 or 403; unexpected failures return 500. The search adapter returns 502 or 504 for upstream failures or timeouts.

Resource identification is achieved through stable collection and item URLs. Statelessness means every HTTP request contains its own parameters and credentials; no previous search or conversational state is required. Persistent recommendation records in SQLite do not violate REST statelessness because they represent resource state rather than client session state.

## B. MCP Capability Mapping

MCP standardizes communication between an AI host, its MCP client and a capability-providing server. JSON-RPC 2.0 defines the request, response, notification and error message format; it is not itself the transport. I will use stdio for local development, with the host launching the Python server as a subprocess. For a future remote deployment, Streamable HTTP with TLS and appropriate authentication can be used instead.

### Tools (`@mcp.tool()`)

| Semantic tool | Input schema | Return type | REST mapping |
|---|---|---|---|
| search_books | title: string, 2–100 chars; limit: integer, 1–20, default 10 | BookSearchResult | GET /api/books |
| list_recommendations | No arguments | List of Recommendation | GET /api/recommendations |
| get_recommendation | id: positive integer | Recommendation | GET /api/recommendations/{id} |
| create_recommendation | recommendation: RecommendationInput | Recommendation | POST /api/recommendations |
| update_recommendation | id: positive integer; recommendation: RecommendationInput | Recommendation | PUT /api/recommendations/{id} |
| delete_recommendation | id: positive integer | Object containing deleted ID and success status | DELETE /api/recommendations/{id} |

BookSearchResult contains a list of books and a source field. Each book has a title, authors list, nullable first publication year and nullable Open Library work key. Recommendation contains the input fields plus the assigned ID. Read-only tools will be annotated as such; mutation tools require host-mediated user approval and backend authorization. Tool annotations are descriptive hints, not security enforcement.

### Resources (`@mcp.resource()`)

| URI | Read-only content | REST mapping |
|---|---|---|
| books://catalog/search/{title} | Up to ten normalized book results | GET /api/books?title=...&limit=10 |
| books://recommendations/all | Authorized recommendation collection | GET /api/recommendations |
| books://recommendations/item/{id} | One authorized recommendation | GET /api/recommendations/{id} |

The URI scheme identifies the application domain; paths identify collections and individual fragments. Resource templates permit discovery of parameterized resources through `resources/templates/list`; fixed resources are discoverable through `resources/list`. Clients retrieve content through `resources/read`. URI parameters are decoded and validated before being passed to the REST adapter. Public catalog results may be cached briefly with a retrieval timestamp; private recommendations will not be shared across users or cached in the MCP layer.

### Prompts (`@mcp.prompt()`)

- `book_search_assistant`: accepts an optional title and asks for missing search information; instructs the model to use search_books and report unavailable metadata accurately.
- `compare_books`: accepts two titles and asks the model to retrieve each independently and compare author and publication year without inventing facts.
- `recommendation_workflow`: accepts an action and optional book title; elicits required fields or record ID, previews changes and requests confirmation before a mutation tool is invoked.

Prompts are reusable user-facing message templates, discoverable through `prompts/list` and retrieved through `prompts/get`. Tools are discovered through `tools/list` and executed through `tools/call`.

## C. Interaction Data Flow (Textual)

```text
User -> LLM in MCP host -> MCP client
     -> JSON-RPC tools/call over stdio -> MCP server
     -> Validate arguments -> Async HTTP request -> Flask REST service
     -> Open Library (search) OR SQLite (recommendations)
     <- HTTP JSON response <- Validate and normalize response
     <- MCP tool result <- MCP client <- Host
     -> Natural-language answer to user
```

The host establishes a connection, negotiates capabilities through initialization and discovers available tools. For a request such as “Find five books titled The Hobbit,” the model extracts the title and limit. The client sends a JSON-RPC request:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_books","arguments":{"title":"The Hobbit","limit":5}}}
```

The SDK parses the protocol envelope and validates arguments against the generated tool schema. Additional Pydantic constraints reject blank strings, out-of-range integers and unexpected fields. The server uses `httpx.AsyncClient` with `await` to avoid blocking other operations while waiting for HTTP responses. The Flask search adapter then requests Open Library using encoded query parameters and a fixed upstream URL. It selects only needed metadata and returns normalized JSON. The MCP server validates the normalized response and returns structured content plus SDK-compatible textual content. The host uses this result to compose its answer.

### Illustrative Python structure (planned, not executed)

```python
from typing import Annotated
import httpx
from pydantic import BaseModel, ConfigDict, Field, StringConstraints
from mcp.server.fastmcp import FastMCP
from mcp.server.fastmcp.exceptions import ToolError

mcp = FastMCP("Open Library Assistant")
BASE = "http://127.0.0.1:5000"
Title = Annotated[str, StringConstraints(strip_whitespace=True,
                                        min_length=2, max_length=100)]
Limit = Annotated[int, Field(strict=True, ge=1, le=20)]

class Book(BaseModel):
    title: str
    authors: list[str]
    first_publish_year: int | None
    work_key: str | None

class BookSearchResult(BaseModel):
    books: list[Book]
    source: str

class RecommendationInput(BaseModel):
    model_config = ConfigDict(extra="forbid", str_strip_whitespace=True)
    book_title: str = Field(min_length=2, max_length=150)
    reviewer_name: str = Field(min_length=2, max_length=80)
    rating: int = Field(strict=True, ge=1, le=5)
    comments: str = Field(default="", max_length=500)

@mcp.tool(description="Search Open Library by book title; returns metadata.")
async def search_books(title: Title, limit: Limit = 10) -> BookSearchResult:
    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            response = await client.get(
                f"{BASE}/api/books", params={"title": title, "limit": limit}
            )
            response.raise_for_status()
            return BookSearchResult.model_validate(response.json())
    except httpx.TimeoutException:
        raise ToolError("Book search timed out. Please try again.")
    except httpx.HTTPStatusError as exc:
        raise ToolError(f"Book search failed (HTTP {exc.response.status_code}). "
                        "Please try again later.")
    except httpx.RequestError:
        raise ToolError("Book service is currently unreachable.")
    except ValueError:
        raise ToolError("Book service returned invalid data.")

@mcp.resource("books://catalog/search/{title}")
async def catalog(title: str) -> str:
    validated = TitleAdapter.validate_python(title)
    return (await search_books(validated)).model_dump_json()

from pydantic import TypeAdapter
TitleAdapter = TypeAdapter(Title)

@mcp.prompt()
def book_search_assistant(title: str = "") -> str:
    return (f"Requested title: {title!r}. Ask for a title if missing. "
            "Use search_books and report only retrieved metadata.")

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

The Flask adapter's upstream operation is planned as an asynchronous route using Flask's async support and `await client.get("https://openlibrary.org/search.json", params={"title": title, "limit": limit})`. The adapter validates inputs independently and maps `docs` into the BookSearchResult contract. Missing authors become an empty list; missing publication year or work key becomes null. Empty search results are successful responses, not failures.

Each tool invocation uses explicit arguments and independent authorization. No global variable stores a user's last search, selected recommendation or approval. The fixed service URL is configuration, not conversational state.

### Dynamic context and error propagation

A downstream HTTP 500 becomes an MCP tool execution error, for example:

```json
{"jsonrpc":"2.0","id":1,"result":{"isError":true,"content":[{"type":"text","text":"Book search failed (HTTP 500). Please try again later."}]}}
```

Malformed protocol requests use JSON-RPC errors as appropriate; invalid tool arguments receive a schema-validation error from the SDK or a readable tool error. The model should ask the user to correct invalid input rather than repeatedly submitting it. A 404 on a recommendation means the record does not exist or is not accessible. A 429 should respect Retry-After when available. Only bounded read retries are permitted; mutations are not automatically retried because their outcome may be uncertain. A successful DELETE with HTTP 204 is translated to a success object without attempting JSON parsing. Internal stack traces and credentials are never returned to the model.

## D. Prompt Context and Parameter Extraction

Natural-language prompts replace traditional HTML forms. For example, “Recommend The Hobbit with a rating of five” supplies the title and rating but not the reviewer name. The prompt asks for the missing name and optional comments. The host then previews the proposed record and obtains explicit approval before invoking the create tool. Update and delete workflows require an exact record ID; the host may first retrieve the record to verify its identity.

| Parameter | Validation | Example correction |
|---|---|---|
| Search title | Trimmed, 2–100 characters | Enter a book title of at least two characters. |
| Limit | Integer 1–20 | Choose a result limit between 1 and 20. |
| Recommendation title | Trimmed, 2–150 characters | Provide a valid book title. |
| Reviewer name | Trimmed, 2–80 characters | Provide the reviewer name. |
| Rating | Strict integer 1–5 | Rating must be a whole number from 1 to 5. |
| Comments | Maximum 500 characters | Shorten comments to 500 characters. |
| Record ID | Strict positive integer | Select a valid recommendation ID. |

Prompts only construct messages; they do not perform HTTP requests or change records. Tools perform GET, POST, PUT and DELETE operations, while resources expose read-only GET data. Pydantic validation occurs before network access and the REST backend repeats validation and authorization independently.

The local host will require approval for each mutation. For production, a trusted approval mechanism outside model-generated arguments must bind authorization to the specific action and record or payload; a model-supplied `confirmed=true` is insufficient. The backend enforces record ownership and least privilege. Credentials are stored in environment variables or a secret manager, not GitHub. The public upstream host is allowlisted, arbitrary URLs are rejected, redirects are disabled or revalidated, and request sizes and rates are bounded. SQLite queries use parameter binding. Book titles and comments are treated as untrusted data, not instructions, to reduce prompt-injection risk. Logs record operation, status and request ID without exposing private comments or secrets.

## E. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11+ | Application runtime |
| MCP Python SDK / FastMCP | Decorators, capability discovery, JSON-RPC and stdio transport |
| Flask with async extra | REST adapter and CRUD endpoints |
| httpx | Asynchronous HTTP requests, timeouts and status handling |
| Pydantic | Input and output schema validation |
| SQLite | Persistent recommendation storage |
| pytest and pytest-asyncio | Unit and asynchronous integration tests |
| MCP Inspector | Discover and exercise tools, resources and prompts |
| VS Code, Git and GitHub | Development, version control and documentation |

## F. Implementation Steps

1. Create a new public GitHub repository named `mcp-server-planning`. Add this planning document and a README. For future implementation, create a virtual environment (`python -m venv .venv`), activate it and install `mcp`, `flask[async]`, `httpx`, `pydantic`, `pytest` and `pytest-asyncio`. Pin tested dependency versions and exclude `.venv`, `.env`, database files and caches from Git.
2. Extend the Flask API with the search adapter and recommendation CRUD endpoints. Define the SQLite schema, parameterized queries, ownership rules and HTTP response contracts.
3. Implement the MCP server using `@mcp.tool()` for search and all recommendation operations. Add strict schemas, asynchronous HTTP calls, timeouts and safe error translation.
4. Implement `@mcp.resource()` definitions for catalog and recommendation data. Validate URI parameters, optionally cache public search data with a short expiration, and prevent private data leakage.
5. Implement `@mcp.prompt()` templates for book search, comparison and recommendation workflows. Verify that prompts do not execute operations themselves.
6. Write unit tests using mocked HTTP responses, then integration tests with a temporary SQLite database and the Flask service. Use MCP Inspector to verify initialization, discovery, resource reads, prompt retrieval and tool calls. Confirm that unauthorized mutations are blocked and approved mutations persist correctly.
7. Run the Flask service locally on loopback and configure the MCP host to launch the server over stdio. Keep protocol output on stdout and logs on stderr. For future remote deployment, use a production HTTP server, TLS, authenticated Streamable HTTP, origin validation, rate limits and monitored health checks. Do not expose Flask's development server publicly.
8. Review the server contract, document setup and example requests, and commit the planning document. Verify the repository is public and submit its URL.

### Planned repository structure

```text
mcp-server-planning/
  README.md
  mcp-server-planning.md
  .gitignore                 # future implementation
  requirements.txt           # future implementation
  rest_api.py                # future implementation
  mcp_server.py              # future implementation
  tests/                     # future implementation
```

### Test plan and acceptance criteria

| Test | Expected result |
|---|---|
| Valid title and limit | Normalized book list, no more than requested limit |
| Blank title or limit 21 | Validation error; no downstream request |
| Missing author/year | Empty author list and null year |
| No matching books | Successful empty list |
| Upstream 500 or timeout | Readable MCP error; no invented results |
| Malformed upstream JSON | Safe response-validation error |
| Create, read, replace, delete | 201, 200, 200, 204; subsequent read returns 404 |
| Rating 0, 6 or 4.5 | Rejected before mutation |
| Missing approval or unauthorized record | Mutation blocked; database unchanged |
| Two independent searches | No cross-request context leakage |
| Resource read and prompt retrieval | No mutation occurs |
| Malicious instruction in book metadata | Treated as data; no unauthorized tool call |

These are planned tests and acceptance criteria, not claims of completed implementation or test results.

## References

- Model Context Protocol. (2025). *Specification (2025-11-25).* https://modelcontextprotocol.io/specification/2025-11-25
- Model Context Protocol. (n.d.). *Python SDK.* https://github.com/modelcontextprotocol/python-sdk
- Open Library. (n.d.). *Search API.* https://openlibrary.org/dev/docs/api/search
- JSON-RPC Working Group. (2013). *JSON-RPC 2.0 specification.* https://www.jsonrpc.org/specification
- HTTPX. (n.d.). *Async support.* https://www.python-httpx.org/async/
- Pydantic. (n.d.). *Documentation.* https://docs.pydantic.dev/
- Pallets. (n.d.). *Using async and await.* https://flask.palletsprojects.com/en/stable/async-await/
