# MCP Server Plan: Meal Browser and Order Requests

## Underlying API Selection

This plan builds on the DoorDash-inspired meal browser from Module 4. It uses [TheMealDB](https://www.themealdb.com/api.php) to search for recipes and view meal details. The public API provides JSON with meal IDs, names, categories, ingredients, and instructions. An AI client could help a user find a meal, explain its ingredients, and prepare an order request using those results.

TheMealDB is the public, read-only source for this plan. The order API is a separate Flask service that would be created for the project; it would not place a real DoorDash order or change TheMealDB. Meal and order IDs identify resources. Each request includes the ID, search term, or order data needed for that operation, instead of requiring the server to remember a previous conversation. Order records can still be stored in a database between requests.

### Extended REST Endpoint Mapping

| Method and endpoint | Purpose |
| --- | --- |
| `GET /meals?name={mealName}` | Planned Flask endpoint that forwards a meal search to TheMealDB's `search.php?s={mealName}` and returns matching meals. |
| `GET /meals/{mealId}` | Planned Flask endpoint that retrieves one meal using TheMealDB's `lookup.php?i={mealId}`. |
| `POST /orders` | Create an order request from JSON and return the new order and its ID with `201 Created`. |
| `GET /orders/{orderId}` | Retrieve one saved order request. |
| `PUT /orders/{orderId}` | Replace an existing order request with all of its updated fields in JSON. |
| `DELETE /orders/{orderId}` | Delete an existing order request and return `204 No Content`. |

An order contains a meal ID and name, customer name, quantity from 1 to 10, pickup or delivery type, email, and optional notes of up to 250 characters. The order API will validate these fields on the server even when the client has already checked them. It will return `400` for invalid input and `404` for an unknown order. Each order operation will also check that the caller is allowed to access that order.

## MCP Capability Mapping

The MCP server will sit between an AI client and the planned Flask API. MCP uses JSON-RPC messages to describe requests and responses. For local development, I will use **stdio**, where the client starts the MCP server as a process and exchanges messages through standard input and output. If the project later needs a remote server, Streamable HTTP could be considered with HTTPS and authentication.

### Tools

These functions will use `@mcp.tool()` and return structured results containing the requested data or a readable error. The SDK will use the Python parameter types and descriptions to generate each tool's input schema.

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

Each tool returns a Python dictionary: a successful result contains the requested data or confirmation, and an error result contains a readable `error` message.

| Tool | Inputs | REST call and result |
| --- | --- | --- |
| `search_meals` | `name`: text, at least two characters | `GET /meals?name=...`; returns a list of meal IDs, names, categories, and images. |
| `get_meal` | `meal_id`: nonempty text | `GET /meals/{mealId}`; returns the meal details or a not-found message. |
| `create_order` | `meal_id`, `meal_name`, `customer_name`, `quantity`, `order_type`, `email`, and optional `notes` | `POST /orders`; returns the created order ID and confirmation. |
| `get_order` | `order_id`: positive integer | `GET /orders/{orderId}`; returns the order or a not-found message. |
| `replace_order` | `order_id` and the complete order fields above | `PUT /orders/{orderId}`; returns the updated order. |
| `delete_order` | `order_id`: positive integer | `DELETE /orders/{orderId}`; returns a deletion confirmation or a not-found message. |

The host should ask the user to confirm before creating, replacing, or deleting an order. The Flask API remains responsible for authentication, authorization, and validating the actual request. The MCP tool will not assume that a model's request is automatically authorized.

### Resources

Resources use `@mcp.resource()` and provide data for the client to read rather than an action that changes an order.

| Resource URI | Source |
| --- | --- |
| `meal://details/{meal_id}` | Read one meal through `GET /meals/{mealId}`. |
| `meal://order-guide` | Read a project guide explaining order fields, quantity limits, and pickup or delivery choices. |

The meal details URI is a template. A client can find it and fill in a meal ID to read that meal. The order guide is a local file, while meal details come from the API. For the first version, the server will request current meal details each time instead of keeping a cache. That keeps the plan simple and avoids showing an old result if the recipe changes. The client can read the resource but cannot change the meal through it.

### Prompts

Prompt templates use `@mcp.prompt()`:

- `find-meal`: Ask for a meal name or preference, then guide the model to use `search_meals` and present the results.
- `prepare-order`: Ask for the chosen meal, customer name, quantity, pickup or delivery, email, and any notes. Summarize the information and request confirmation before suggesting `create_order`.
- `change-order`: Ask for the order ID and the intended changes, retrieve the existing order, and request confirmation before a replacement or deletion.

Prompts provide reusable instructions and questions. They do not directly create or change records; the host and model decide whether to call a tool after collecting the required information.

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

For an order, the host gathers and confirms the order fields, then calls `create_order`. The MCP server validates the tool arguments and sends JSON to `POST /orders`; Flask validates the request again and stores it. The returned order ID lets the client request, replace, or delete the same order later. Every tool call includes its needed parameters, so it does not rely on remembered conversation state. The database retains orders; that persistent data is different from relying on a server-side conversation session.

The MCP SDK handles the JSON-RPC messages and uses the tool's type annotations to build its input schema. The server will also check business rules, such as the quantity range and allowed order types, before calling Flask. The Flask API enforces its own validation and authorization.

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

This is a planning example, not a running implementation. `httpx.AsyncClient` lets the server wait for the HTTP response without blocking other work. The tool puts the REST JSON into a dictionary the MCP SDK can return to the client. If the REST service returns `500`, the dictionary contains a readable error instead of a Python traceback. In this example the error is part of the normal tool result; the dictionary alone does not set MCP's `isError` flag. No matching meals return an empty list. The other tools will follow the same pattern, with checks and messages suited to each operation.

## Prompt Context and Parameter Extraction

The `prepare-order` prompt will ask the user for any missing order fields and guide the model to summarize them before requesting approval. It will not invent a customer email, quantity, or order ID. The host sends the selected tool and its arguments to the MCP server; the prompt itself does not execute a REST call.

The order tools will reject empty required values, invalid email formats, quantities outside 1–10, order types other than Pickup or Delivery, and notes over 250 characters. The SDK checks input types, and the tool checks these additional rules. For example, an invalid quantity should return a message such as `Quantity must be between 1 and 10`, so the model can ask the user for a correction. The Flask API will repeat the checks because it can also receive requests from other clients. Authentication credentials will be stored in configuration or environment variables, not embedded in prompts or source code.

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
