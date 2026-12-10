# MCP Server Plan: Meal Browser and Order Requests

A planned MCP server that lets an AI client search meals and manage order requests through a Flask API.

## Underlying API Selection

The DoorDash-inspired meal browser from Module 4 uses [TheMealDB](https://www.themealdb.com/api.php) to search for recipes and view meal details. The MCP server will make those results available to an AI client, which can help someone find a meal and prepare an order request.

TheMealDB provides the recipe data. A separate, planned Flask service will store order requests; it will not place real DoorDash orders or change TheMealDB. Meal and order IDs identify resources. Each REST request includes the information needed to handle it, so the server does not have to remember a previous conversation. Orders can still be saved in a database between requests.

### Extended REST Endpoint Mapping

| Method and endpoint | Purpose |
| --- | --- |
| `GET /meals?name={mealName}` | Planned Flask endpoint that forwards a meal search to TheMealDB's `search.php?s={mealName}` and returns matching meals. |
| `GET /meals/{mealId}` | Planned Flask endpoint that retrieves one meal using TheMealDB's `lookup.php?i={mealId}`. |
| `POST /orders` | Create an order request from JSON and return the new order and its ID with `201 Created`. |
| `GET /orders/{orderId}` | Retrieve one saved order request. |
| `PUT /orders/{orderId}` | Replace an existing order request with all of its updated fields in JSON. |
| `DELETE /orders/{orderId}` | Delete an existing order request and return `204 No Content`. |

The order API will validate requests and check that the caller may access the order. It will return `400` for invalid input and `404` for an unknown order.

## MCP Capability Mapping

The MCP server sits between the AI client and the planned Flask API. It uses JSON-RPC for requests and responses. For local use, the client will start the server and communicate over **stdio** (standard input and output). A future remote version could use Streamable HTTP with HTTPS and authentication.

### Tools

Tools use `@mcp.tool()`. The SDK builds their input schemas from Python types and descriptions. Each tool returns a dictionary containing data, a confirmation, or an `error` message.

The order fields used by `create_order` and `replace_order` are:

| Field | Type and rule |
| --- | --- |
| `meal_id` | Required, nonempty text identifying the selected meal. |
| `meal_name` | Required, nonempty text. |
| `customer_name` | Required, nonempty text. |
| `quantity` | Required integer from 1 through 10. |
| `order_type` | Required text: `Pickup` or `Delivery`. |
| `email` | Required text in an email format. |
| `notes` | Optional text, up to 250 characters. |

| Tool | Inputs | REST call and result |
| --- | --- | --- |
| `search_meals` | `name`: text, at least two characters | `GET /meals?name=...`; returns a list of meal IDs, names, categories, and images. |
| `get_meal` | `meal_id`: nonempty text | `GET /meals/{mealId}`; returns the meal details or a not-found message. |
| `create_order` | Order fields above | `POST /orders`; returns the created order ID and confirmation. |
| `get_order` | `order_id`: positive integer | `GET /orders/{orderId}`; returns the order or a not-found message. |
| `replace_order` | `order_id` and the complete order fields above | `PUT /orders/{orderId}`; returns the updated order. |
| `delete_order` | `order_id`: positive integer | `DELETE /orders/{orderId}`; returns a deletion confirmation or a not-found message. |

The host should ask for confirmation before creating, replacing, or deleting an order. Flask will still authenticate and authorize the request.

### Resources

Resources use `@mcp.resource()` to give the client data to read.

| Resource URI | Source |
| --- | --- |
| `meal://details/{meal_id}` | Read one meal through `GET /meals/{mealId}`. |
| `meal://order-guide` | Read a project guide explaining order fields, quantity limits, and pickup or delivery choices. |

The client fills in a meal ID to request its details. The server fetches them each time to avoid stale cached results. The order guide is a local file. Both resources are read-only.

### Prompts

Prompt templates use `@mcp.prompt()`:

- `find-meal`: Ask for a meal name or preference, then guide the model to use `search_meals` and present the results.
- `prepare-order`: Ask for the chosen meal, customer name, quantity, pickup or delivery, email, and any notes. Summarize the information and request confirmation before suggesting `create_order`.
- `change-order`: Ask for the order ID and the intended changes, retrieve the existing order, and request confirmation before a replacement or deletion.

The prompts provide instructions; the host and model decide whether to call a tool.

## Interaction Data Flow

```text
User asks the AI host to find a meal
    -> Host's MCP client connects to the MCP server using stdio
    -> Client discovers tools and resources through MCP
    -> Model selects search_meals with a name supplied by the user
    -> Server validates the input and calls GET /meals asynchronously
    -> Flask calls TheMealDB and returns the meal JSON
    -> MCP server returns the meal results to the client
    -> Host shows the results and asks which meal the user wants
```

For an order, the host gathers and confirms the fields, then calls `create_order`. The MCP server checks the arguments and sends JSON to `POST /orders`; Flask checks and stores the order. The returned ID can be used to retrieve, replace, or delete it later. Each call supplies its own parameters instead of relying on a remembered conversation; saved orders remain in the database.

The SDK checks the tool's input schema. The tool then checks rules such as quantity and order type before calling Flask, which validates and authorizes the request again.

An example of the planned retrieval tool is:

```python
from mcp.server.fastmcp import FastMCP
import httpx

mcp = FastMCP("Meal and Order Assistant")
API_URL = "http://127.0.0.1:5000"

@mcp.tool()
async def search_meals(name: str) -> dict:
    """Find meals by name. The name must contain at least two characters."""
    name = name.strip()
    if len(name) < 2:
        return {"error": "Enter at least two characters for the meal name."}

    try:
        async with httpx.AsyncClient(timeout=10) as client:
            response = await client.get(f"{API_URL}/meals", params={"name": name})
            response.raise_for_status()
            return {"meals": response.json().get("meals") or []}
    except httpx.HTTPStatusError:
        return {"error": "The meal service returned an error. Please try again later."}
    except httpx.RequestError:
        return {"error": "The meal service could not be reached. Please try again later."}
```

This example waits for the API asynchronously and returns its JSON in a dictionary. A `500` produces a readable error; no matches produce an empty list. The error dictionary is a normal tool result and does not itself set MCP's `isError` flag.

## Prompt Context and Parameter Extraction

The `prepare-order` prompt asks for missing fields and guides the model to summarize them for approval. It does not make a REST call; the host sends the selected tool and its arguments to the MCP server.

The tools will apply the order rules listed above. For example, an invalid quantity returns `Quantity must be between 1 and 10`, so the model can ask for a correction. Flask repeats the checks for requests from other clients. Credentials will be stored in configuration or environment variables, not in prompts or source code.

## Technology Stack

- Python and the MCP Python SDK's `FastMCP` for tools, resources, and prompts.
- `httpx` for asynchronous HTTP requests from the MCP server to Flask.
- Flask and SQLite for the planned REST API and order storage.
- TheMealDB for public recipe data.
- MCP Inspector or an MCP test client, along with `curl`, for checking the flow.
- Git and GitHub for version control and the planning document.

## Implementation, Testing, and Deployment Steps

1. Create a project folder and Python virtual environment, then install Flask, the MCP Python SDK, and `httpx`.
2. Extend the Module 4 REST plan into Flask endpoints for meal searches and order GET, POST, PUT, and DELETE. Store orders in SQLite and validate each request.
3. Test the REST endpoints with `curl`, including invalid input and unknown IDs, before connecting an MCP server.
4. Create the MCP server and implement the meal retrieval tools, then add the order tools and their input checks.
5. Add the read-only meal resource template and order guide, followed by the prompt templates.
6. Use an MCP test client to check tool discovery, valid and invalid parameters, resource reads, and returned errors. Test an unavailable API and a `500` response. Verify confirmation is requested before order changes.
7. Review the tool descriptions, permissions, and documentation. Run the first version locally over stdio and record how to start both Flask and the MCP server. Consider a separately secured Streamable HTTP deployment only if remote access is needed later.

## References

- [TheMealDB API documentation](https://www.themealdb.com/api.php)
- [Model Context Protocol: Build an MCP server](https://modelcontextprotocol.io/docs/develop/build-server)
- [Model Context Protocol transport specification, 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)
