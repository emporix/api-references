---
icon: graduation-cap
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
---

# AI Tutorials

With Emporix support for AI, you can enhance text for product descriptions and generate AI completions.

## Before you start

The tutorials on this page use two different kinds of tokens:

* **Emporix access token** – authorizes every request to the Emporix API.
* **OpenAI API token** – lets Emporix call OpenAI for text generation and AI completions. You do not need it for agents, because they use the model and token from their own configuration.

### Get an Emporix access token

In the Developer Portal, open **Manage API Keys** and check that your API key contains the scopes that your requests need. If a scope is missing, create a new **Custom API** key with only the scopes you need. The **Emporix API** key gives access to all services, which is more than most integrations need.

Copy the Client ID and Secret of the key. The API key is not an access token, so exchange it for a service access token first.

In `scope`, list the scopes that your requests need, separated by spaces. Each tutorial on this page names its scopes. If you leave out `scope`, the token gets all scopes assigned to the key. The following example requests a token only for communicating with an agent:

```bash
curl -X POST 'https://api.emporix.io/oauth/token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'client_id={{client_id}}' \
  -d 'client_secret={{client_secret}}' \
  -d 'grant_type=client_credentials' \
  -d 'scope=ai.agentexecution_manage'
```

Use the `access_token` value from the response in place of `{{OAUTH2_ACCESS_TOKEN}}` in the example requests. For a tutorial that needs other scopes, request a new token with those scopes. Otherwise, the request fails with a `403` error.

{% hint style="info" %}
To find your keys or create a custom one, see [Manage API Keys](https://app.gitbook.com/s/6GTRpjfleJymwcc6AX3v/getting-started/developer-portal/manage-apikeys#creating-custom-api-keys). For more about the token request, see [OAuth Service](../../authentication/oauth-service/oauth.md). For the token types and their scopes, see [Tokens and Scopes](../../quickstart/authentication-and-authorization/tokens-and-scopes.md).
{% endhint %}

### Configure an OpenAI API token

Complete this step only for text generation and AI completions. Use the [Configuration Service](../../configuration/configuration-service/api-reference/) to store your OpenAI API token under the `openAiApiToken` key.

Send the request to the [Creating Configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/tenant-configurations#post-configuration-tenant-configurations) endpoint. The access token must include the `configuration.configuration_manage` scope.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../configuration/configuration-service/api-reference/" %}
[api-reference](../../configuration/configuration-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/configuration/{tenant}/configurations' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "_id": "openAiApiToken",
      "value": "mc-ZtG7zOY9lywNv2539383fLeJr34444",
      "version": 1,
      "secured": false
    }
]'
```

## How to generate an AI supported text for a product

You can generate the text by sending a request based on a provided prompt. To send the request, use the [Text Generation](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/text-generation) endpoint. The access token must include the `ai.text_manage` scope.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/ai-service/{tenant}/texts' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "en",
    "prompt": "Generate a long description for product '\''pipe cutter'\'' in language EN ",
    "maxTokens": 2048
  }'
```

## How to generate an AI completion

Completion is generated based on chat history. It's a generated response or continuation of a conversation, crafted by the AI to address the given input in context. It can include answering questions, providing suggestions, or completing a sentence or thought. The currently supported AI engine for the completion is [OpenAI](https://platform.openai.com/). To generate the AI completion, send the request using the [AI Completions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/ai-completions) endpoint. The access token must include the `ai.completion_manage` scope.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/ai-service/{tenant}/completions' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "abc-123",
    "messages": [
      {
        "role": "SYSTEM",
        "content": "You are an assistant responsible for creating a configuration based on information provided by user."
      }
    ]
  }'
```

## How to create an AI agent using a template

Create an AI agent using one of the Emporix agent templates. The access token must include the `ai.agent_read` scope to read templates and the `ai.agent_manage` scope to create an agent.

#### Get the agent template ID

To create an agent, you'll need a template ID.

* Either, retrieve all the available agent templates by calling the [Listing available agent templates](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-template#get-ai-service-tenant-agentic-templates) endpoint.

```bash
curl -L \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/templates' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: */*'
```

* Use the [Searching agent templates](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-template#post-ai-service-tenant-agentic-templates-search) endpoint to find the specific agent template.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/templates/search' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "q": "name:~Complaint"
  }'
```

Copy and note down the template ID of your interest.

#### Create an agent

Call the [Creating agent instance based on the template](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-template#post-ai-service-tenant-agentic-templates-templateid-agents) endpoint to add an agent to your system. In the path parameter, provide the `templateID` you have copied.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/ai-service/mytenant/agentic/templates/123/agents' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": {
      "en": "Complaint Agent"
    },
    "description": {
      "de": "Agent which is responsible for reading emails and base on that resolve the customer'\''s complaints"
    },
    "id": "a81bc81b-dead-4e5d-abff-90865d1e13b1"
  }'
```

## How to search for AI agents

When you want to add a trigger for an enabled AI agent through API, for example as a part of a digital process or from an external system, you need to fetch the specific agent details. The access token must include the `ai.agent_read` scope.

* Use the [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search) endpoint to pass a query parameter against the agents in your system.

For example, to find agents of `Complaint` type:

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/ai-service/mytenant/agentic/agents/search' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "q": "name:~Complaint"
  }'
```

* If you know the agent's ID, you can use the [Retrieving the agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid) endpoint.

```bash
curl -L \
  --url 'https://api.emporix.io/ai-service/mytenant/agentic/agents/invoice-complaint' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: */*'
```

You can use the retrieved details to establish the required connections and triggers for the AI agent.

## How to create an MCP server and attach it to an agent

You can manage two types of tenant MCP servers through the API:

* **Custom** (`type: custom`) – points to your own MCP implementation with a URL and transport. Use this to connect agents to an external system, such as an ERP.
* **Dynamic** (`type: dynamic`) – defines `tools` inline. Each tool invokes an Emporix Cloud Function (`config.invocation.functionId`).

The workflow is the same for both types: create the server, attach it to an agent, then verify. The examples below show requests for custom and dynamic MCP management.

{% hint style="info" %}
Emporix also provides predefined domain MCP servers (`type: predefined`) that you can attach to an agent. These domain MCP servers cannot be created through the API.
{% endhint %}

{% hint style="danger" %}
**Dynamic MCP servers**
This functionality is in preview mode - some of the features may not be fully operational yet.

Hosting of Cloud Functions and the use of dynamic MCP servers are not included in standard billing plans and are billed separately on a pay-as-you-go basis. If you're interested in getting access to these features, contact the [Sales Team](mailto:support@emporix.com).

For more details, see [Hosting](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/management-dashboard/administration/hosting) and [Extension and Cloud Function Hosting](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/extensibility-cases/extension-hosting).
{% endhint %}

To follow this workflow:

* The OAuth2 access token must include the `ai.agent_manage` scope to create and attach the server, and `ai.agent_read` to retrieve the results.
* For a custom MCP server, you need a reachable MCP endpoint. Use `streamable_http` as the transport type. If the server requires authorization, create an AI token first with the [Upserting token](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/token#put-ai-service-tenant-agentic-tokens-tokenid) endpoint and pass its ID as `config.authorizationHeaderToken.id`.
* For a dynamic MCP server, a Cloud Function must already exist on the tenant. See [Extension and Cloud Function Hosting](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/extensibility-cases/extension-hosting) and [Hosting](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/management-dashboard/administration/hosting) in the Management Dashboard. Use that function's ID as `functionId`. When the server is enabled, the API validates each `functionId`. The request returns `400` if a referenced function does not exist on the tenant.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

{% stepper %}
{% step %}
##### Create the MCP server

Call the [Upserting MCP server](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#put-ai-service-tenant-agentic-mcp-servers-mcpserverid) endpoint. The request replaces all existing data for that server ID. A successful create returns `201` with the server ID. A successful update returns `204`.

{% tabs %}
{% tab title="Custom" %}

Set the `type` to `custom` (if omitted, it defaults to `custom`). Provide the values for `name`, `transport`, and `config.url`. The `config.authorizationHeaderName` and `config.authorizationHeaderToken` fields are optional. The created MCP server stays disabled at first (`enabled` defaults to `false` if omitted). To enable it, set `enabled` to `true`.

```bash
curl -L \
  --request PUT \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/mcp-servers/mcp-custom' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Custom MCP Server",
    "type": "custom",
    "transport": "streamable_http",
    "enabled": true,
    "config": {
      "url": "https://example.com/mcp",
      "authorizationHeaderName": "Authorization",
      "authorizationHeaderToken": {
        "id": "token-id"
      }
    }
  }'
```

```
{
    "id": "mcp-custom"
}
```

{% endtab %}

{% tab title="Dynamic" %}

Set the `type` to `dynamic` and provide the inline `tools`. The created MCP server stays disabled at first (`enabled` defaults to `false` if omitted). To enable it, set `enabled` to `true`.

Each tool needs a unique `name` that contains only letters, numbers, and underscores, a `prompt` that tells the agent when to call it, and a `config` with:

* `inputSchema` – a JSON Schema document provided as a JSON string
* `invocation.functionId` and `invocation.method` – the Cloud Function to call and the HTTP method
* `invocation.argsLocation` – `query` or `body`; defaults to `body` when omitted
* `requiredScopes` – optional OAuth scopes required to invoke the tool (see [Cloud Function identity headers](#cloud-function-identity-headers))

Each tool also stays disabled at first (`enabled` defaults to `false` if omitted). To enable a tool so the agent can call it, set `enabled` to `true`.

```bash
curl -L \
  --request PUT \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/mcp-servers/mcp-dynamic' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Dynamic MCP Server",
    "type": "dynamic",
    "enabled": true,
    "tools": [
      {
        "name": "get_order",
        "description": "Retrieves an order by ID.",
        "prompt": "Use this tool when the user asks for order details.",
        "enabled": true,
        "config": {
          "requiredScopes": [
            "order.order_read"
          ],
          "inputSchema": "{\"type\":\"object\",\"properties\":{\"orderId\":{\"type\":\"string\"}},\"required\":[\"orderId\"]}",
          "invocation": {
            "functionId": "fn-get-order",
            "method": "GET",
            "argsLocation": "query"
          }
        }
      }
    ]
  }'
```

```
{
    "id": "mcp-dynamic"
}
```

{% endtab %}
{% endtabs %}

{% endstep %}

{% step %}
##### Attach the server to an agent

Call the [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) endpoint to add the MCP server to an existing agent, for example an agent you created from a template. A successful request returns `204`.

Use the same endpoint if you want to attach Emporix domain MCP servers (`type: predefined`) to an AI agent.

{% tabs %}
{% tab title="Custom" %}

Set `type` to `custom` and pass the managed server ID in `mcpServer.id`.

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/complaint-agent' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "ADD",
      "path": "/mcpServers",
      "value": {
        "type": "custom",
        "mcpServer": {
          "id": "mcp-custom"
        }
      }
    }
  ]'
```

{% endtab %}

{% tab title="Dynamic" %}

Set `type` to `dynamic` and pass the managed server ID in `mcpServer.id`. The `tools` array on the attachment is an optional allowlist of tool names from the dynamic MCP server. Omit `tools` to grant the agent all enabled tools on that server.

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/complaint-agent' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "ADD",
      "path": "/mcpServers",
      "value": {
        "type": "dynamic",
        "mcpServer": {
          "id": "mcp-dynamic"
        },
        "tools": [
          "get_order"
        ]
      }
    }
  ]'
```

{% endtab %}

{% tab title="Predefined" %}

Set the `type` to `predefined` and pass the Emporix domain. The `tools` array lists the tools from that domain MCP server that the agent uses.

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/complaint-agent' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "ADD",
      "path": "/mcpServers",
      "value": {
        "type": "predefined",
        "domain": "order",
        "tools": [
          "get-order",
          "get-orders"
        ]
      }
    }
  ]'
```

The available `domain` values are `customer`, `extensibility`, `order`, `product`, or `frontend`.

{% endtab %}
{% endtabs %}

If you replace the whole `mcpServers` array (`op: REPLACE` on `/mcpServers`), include any existing `predefined`, `custom`, or `dynamic` attachments you still need.

You can also attach servers with the [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) endpoint. That `PUT` replaces the whole agent document. The body must include all required agent fields, including `userPrompt`, `triggers`, `llmConfig`, and `mcpServers`.
{% endstep %}

{% step %}
##### Verify the attachment

Call the [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid) endpoint with `expand=mcpServers` to return the full `mcpServer` object for `custom` and `dynamic` attachments. Without `expand`, `mcpServer` typically contains only the `id`.

```bash
curl -L \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/complaint-agent?expand=mcpServers' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Listing and searching agents return the same `mcpServers` attachments, including `predefined`, and also support `expand=mcpServers`.

To inspect the server itself, call the [Retrieving MCP server by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#get-ai-service-tenant-agentic-mcp-servers-mcpserverid) endpoint:

{% tabs %}
{% tab title="Custom" %}

```bash
curl -L \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/mcp-servers/mcp-custom' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

{% endtab %}

{% tab title="Dynamic" %}

```bash
curl -L \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/mcp-servers/mcp-dynamic' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

The response includes the inline `tools`.

{% endtab %}
{% endtabs %}

{% endstep %}

{% step %}
##### Update the MCP server

Call the [Partially updating MCP server](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#patch-ai-service-tenant-agentic-mcp-servers-mcpserverid) endpoint. A successful request returns `204`.

{% tabs %}
{% tab title="Custom" %}

For example, replace the server name:

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/mcp-servers/mcp-custom' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "REPLACE",
      "path": "/name",
      "value": "New Custom MCP Server"
    }
  ]'
```

You can also replace `config.url` in the same way.

{% endtab %}

{% tab title="Dynamic" %}

For example, replace the tool list:

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/mcp-servers/mcp-dynamic' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "REPLACE",
      "path": "/tools",
      "value": [
        {
          "name": "get_order",
          "prompt": "Use this tool to retrieve an order by ID.",
          "enabled": true,
          "config": {
            "inputSchema": "{\"type\":\"object\",\"properties\":{\"orderId\":{\"type\":\"string\"}},\"required\":[\"orderId\"]}",
            "invocation": {
              "functionId": "fn-get-order",
              "method": "GET",
              "argsLocation": "query"
            }
          }
        }
      ]
    }
  ]'
```

{% endtab %}
{% endtabs %}

To set `enabled` to `false` when an enabled agent uses this MCP server, send `force=true` as a query parameter. The API then disables both the agent and the MCP server.

{% endstep %}
{% endstepper %}

### Cloud Function identity headers

When a tool on a dynamic MCP server runs, Emporix injects identity headers into the Cloud Function so the function can call Emporix APIs without embedding credentials.

Emporix sets these headers on the function request:

* `emporix-token` – Token used to call Emporix APIs. It is the HTTP caller's token, a token obtained from the commerce event trigger's `eventScopes`, or the token used by an external MCP client.
* `emporix-tenant` – Always set. Identifies the tenant that invoked the function.
* `emporix-scopes` – Scopes assigned to that token. Use it to see which resources the function can access.
* `emporix-user-id` – Set for employee tokens on HTTP agent calls and for customer tokens. Not set for service tokens, commerce events, or external MCP clients.
* `emporix-session-id` – Set when the tool runs inside an agent session.
* `emporix-legal-entity-id` – Set only for customer tokens when the customer is assigned to a legal entity. Not set for service tokens, commerce events, or external MCP clients.

For the full header table, see [Invoking cloud functions](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/extensibility-cases/extension-hosting#invoking-cloud-functions). For how these headers are set in the Management Dashboard, see [Cloud Function context for dynamic MCP tools](https://app.gitbook.com/s/8GgoeZEZYjZrpjOU6w52/agentic-intelligence/configuration/custom-mcp#cloud-function-context-for-dynamic-mcp-tools).

## How to create a search tool for customers and legal entities

The `search` native tool lets an agent find customers or legal entities of your tenant. The agent sends a search query, and the tool returns the best matching documents. Unlike a RAG tool, the search tool doesn't use embeddings. It uses a search index managed by Emporix. You don't need to configure indexed or filterable fields for the tool.

To search customers or legal entities by fields you select, with vector search and filters, use a `rag_emporix` tool instead. See the [AI RAG Indexer Tutorial](../ai-rag-indexer/ai-rag-indexer-tutorial.md).

To follow this workflow, the OAuth2 access token must include the `ai.agent_manage` scope to create and attach the tool, and the `indexing.search_manage` scope to trigger a reindex job.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

{% stepper %}
{% step %}
##### Create the search tool

Call the [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#put-ai-service-tenant-agentic-tools-toolid) endpoint with `type` set to `search`. Set the `toolId` in the URL path, for example `search-customer` or `search-legal-entity`.

Configure the tool in `config`:

* `entityType` – Required. The type of documents the tool searches: `customer` or `legal-entity`.
* `prompt` – Optional. Instructions for the agent on when and why to call the tool. The prompt is added to the tool description.
* `maxResults` – Optional. The maximum number of documents the tool returns for one search, from `1` to `10`. The default value is `5`.

{% tabs %}
{% tab title="Customer" %}

```bash
curl -L \
  --request PUT \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/tools/search-customer' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Customer Search Tool",
    "type": "search",
    "enabled": true,
    "config": {
      "prompt": "Use this tool to find customers by name, email, or customer number.",
      "entityType": "customer",
      "maxResults": 5
    }
  }'
```

{% endtab %}

{% tab title="Legal Entity" %}

```bash
curl -L \
  --request PUT \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/tools/search-legal-entity' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Legal Entity Search Tool",
    "type": "search",
    "enabled": true,
    "config": {
      "prompt": "Use this tool to find legal entities by name, legal name, or tax registration number.",
      "entityType": "legal-entity",
      "maxResults": 3
    }
  }'
```

{% endtab %}
{% endtabs %}

A successful create returns `201` with the tool ID. A successful update returns `204`.

{% hint style="info" %}
When you save the tool, the service prepares the search index for the selected entity type. If the index can't be prepared, the tool isn't saved.
{% endhint %}

{% endstep %}

{% step %}
##### Trigger a reindex job

After you create the first search tool for an entity type, reindex that entity type. Until the reindex job finishes, the search index is empty and the tool returns no results. For more search tools of the same entity type, you don't need to reindex again.

Call the [Creating a reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) endpoint with `entityType` set to `CUSTOMER` or `LEGAL-ENTITY`. The token for this request must include the `indexing.search_manage` scope.

{% tabs %}
{% tab title="Customer" %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/indexing/{tenant}/reindex-jobs' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "entityType": "CUSTOMER"
  }'
```

{% endtab %}

{% tab title="Legal Entity" %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/indexing/{tenant}/reindex-jobs' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "entityType": "LEGAL-ENTITY"
  }'
```

Use `LEGAL-ENTITY` with a hyphen, not an underscore. The `entityType` value is case-insensitive.

{% endtab %}
{% endtabs %}

You receive a `201` or `200` response with a reindex job ID, which you can use to track the progress.

{% endstep %}

{% step %}
##### Attach the tool to an agent

Call the [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) endpoint to add the tool ID to the `nativeTools` of an existing agent, for example an agent you [created from a template](#how-to-create-an-ai-agent-using-a-template). A successful request returns `204`.

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/complaint-agent' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "ADD",
      "path": "/nativeTools",
      "value": {
        "id": "search-customer"
      }
    }
  ]'
```

You can also set `nativeTools` when you create or replace an agent with the [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) endpoint. The `PUT` request replaces the whole agent document, so include all required agent fields and any native tools the agent already uses.

{% endstep %}
{% endstepper %}

## How to set event scopes for a commerce event trigger

When a commerce event triggers an agent, for example `product.product-created`, there is no caller token to pass to a Cloud Function on a dynamic MCP server. Set `eventScopes` on the `commerce_events` trigger so AI Service can obtain an Emporix token with those IAM scopes and forward it as `emporix-token`.

* If you omit `eventScopes` or leave it empty, the Cloud Function receives no `emporix-token`. The built-in domain tools keep their default access.
* If you set `eventScopes`, the listed scopes replace the default access of the built-in domain tools. List every scope the tools need. For example, to update unpublished products, list both `product.product_read_unpublished` and `product.product_manage`.
* Each listed scope must be a scope the caller is allowed to grant.

{% hint style="warning" %}
For agents started by commerce events, leave the agent's `requiredScopes` empty. The event run is not linked to the user who made the change, so a restriction such as `employee` makes the run fail with the `User does not have required scopes to access this agent` error.
{% endhint %}

{% hint style="info" %}
The `eventScopes` field is not the same as `requiredScopes`. On the agent, `requiredScopes` controls who may trigger the agent. On a dynamic MCP tool, `requiredScopes` controls who may invoke the tool.
{% endhint %}

The OAuth2 access token must include the `ai.agent_manage` scope.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

Call the [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) endpoint to add a commerce event trigger with `eventScopes`. A successful request returns `204`.

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/complaint-agent' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "ADD",
      "path": "/triggers",
      "value": {
        "type": "commerce_events",
        "config": {
          "events": [
            "product.product-created"
          ],
          "eventScopes": [
            "product.product_read_unpublished",
            "product.product_manage"
          ]
        }
      }
    }
  ]'
```

If the agent already has a `commerce_events` trigger, replace the `triggers` array and keep any other trigger types you still need, for example `endpoint`. You can also set `eventScopes` when you create or replace the whole agent with the [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) endpoint. That `PUT` replaces the whole agent document.

## How to communicate with an agent

For some agents, it is convenient to trigger their actions by API calls. To allow communication with the selected agent, you can use the dedicated endpoints. If the agent has a custom, dynamic, or predefined MCP server attached, it can invoke those tools during the chat without extra fields in the request body.

To get an access token, see [Get an Emporix access token](#get-an-emporix-access-token). The token must include one of the following scopes:

* `ai.agentexecution_manage` – for employees and integrations, including calls with a service access token
* `ai.agentexecution_manage_own` – for customers

If the request is rejected, check the status code:

* `401` – The access token was not accepted, for example with the `Invalid access token` message. Check that you send the `access_token` value, not the Client ID or Secret, and that the token belongs to the tenant in the URL. If the token has expired, request a new one.
* `403` – The token is valid, but a scope is missing from your API key or token request, or the caller does not meet the agent's `requiredScopes`. A service access token meets the `integration` restriction, but not the `employee` restriction.

When the agent invokes a dynamic MCP tool during chat, Emporix forwards the caller's identity to the Cloud Function:

* `emporix-token` – Token used to call the chat endpoint. The function has the same access as the agent's caller.
* `emporix-scopes` – Always populated.
* `emporix-user-id` – Set for employee tokens and for customer tokens.
* `emporix-legal-entity-id` – Set for customer tokens when the customer is assigned to a legal entity.
* `emporix-session-id` – Set when the chat runs in a session.

See [Cloud Function identity headers](#cloud-function-identity-headers).

{% hint style="info" %}
Choose the chat endpoint based on how you want to receive the agent's response:

* [Starting agent chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat) – when you need a single complete JSON response right away.
* [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) – when you build interactive experiences, such as chat UIs, storefront assistants, or backoffice tools, that display the agent's reply as it is written and benefit from improved responsiveness.
* [Starting agent async chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-async) – when the agent may take longer to process data or wait for another task, and you want to poll the result using the `jobId`.
{% endhint %}

* When instant responses are required from the agent, send the request to the [Starting agent chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat)

  ```bash
  curl -L 'https://api.emporix.io/ai-service/{tenant}/agentic/chat' \
  -H 'tenant: {tenant}' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -d '{
      "agentId": "de-agent",
      "message": "{\"id\":\"delightCoffee\",\"name\":{\"en\":\"Delight Coffee\"},\"yrn\":\"urn:yaas:saasag:caasproduct:product:{tenant};delightCoffee\",\"code\":\"delightCoffee\",\"description\":{\"en\":\"Awaken your senses with our hand-selected Gourmet Coffee, crafted for true coffee lovers who crave depth, aroma, and sophistication in every sip. Sourced from the world’s finest high-altitude farms, each bean is carefully harvested at peak ripeness, then small-batch roasted to unlock its natural sweetness and complex flavor notes.\"},\"media\":[],\"productType\":\"BASIC\",\"template\":{},\"published\":false,\"metadata\":{\"version\":1,\"createdAt\":\"2025-09-25T04:42:42.607Z\",\"modifiedAt\":\"2025-09-25T04:42:42.607Z\"}}"
  }'
  ```

  Trigger the specific agent providing its `agentId`. In the `message`, type in your query or data you want the agent to process.

  When the agent generates an image or a file, the response includes `artifacts`. Download a ready file with `artifactId`.

  In the above example, the German Translation Agent is triggered. The agent acts according to its defined prompt - here, the agent is programmed to find the product `name` and `description` in the request message and translate the fields into German language. As a result, the agent gets back with the following response:

  ```
  {
      "agentId": "de-agent",
      "agentType": "generic",
      "message": "{
          "id":"delightCoffee",
          "name":{
              "en":"Delight Coffee",
              "de":"Delight Kaffee"
          },
          "yrn":"urn:yaas:saasag:caasproduct:product:mytenant;delightCoffee",
          "code":"delightCoffee",
          "description":{
              "en":"Awaken your senses with our hand-selected Gourmet Coffee, crafted for true coffee lovers who crave depth, aroma, and sophistication in every sip. Sourced from the world’s finest high-altitude farms, each bean is carefully harvested at peak ripeness, then small-batch roasted to unlock its natural sweetness and complex flavor notes.",
              "de":"Wecken Sie Ihre Sinne mit unserem handverlesenen Gourmetkaffee, kreiert für wahre Kaffeeliebhaber, die Tiefe, Aroma und Raffinesse in jedem Schluck suchen. Aus den besten Hochlandfarmen der Welt bezogen, wird jede Bohne sorgfältig zum Höhepunkt ihrer Reife geerntet und dann in kleinen Chargen geröstet, um ihre natürliche Süße und komplexen Geschmacksnoten freizusetzen."
          },
          "media":[],
          "productType":"BASIC",
          "template":{},
          "published":false,"metadata":{
              "version":1,
              "createdAt":"2025-09-25T04:42:42.607Z",
              "modifiedAt":"2025-09-25T04:42:42.607Z"
          }
      }",
      "sessionId": "33a550d0-d812-4fb2-bb0d-d50dbfe3627b",
      "mixins": {
          "provenance": {
              "entries": [
                  {
                      "origin": "ai_generated",
                      "contentVersion": 1,
                      "generationId": "req-1",
                      "generatedAt": "2026-11-12T09:00:00Z",
                      "generator": "de-agent",
                      "generatorVersion": 1,
                      "model": "gpt-4o-mini",
                      "reviewStatus": "not_reviewed"
                  }
              ]
          }
      },
      "metadata": {
          "mixins": {
              "provenance": "https://res.cloudinary.com/saas-ag/raw/upload/provenance_lswyqe.json"
          }
      }
  }
  ```

  Clients that show this reply to a person use `mixins.provenance.entries` to disclose that the content is AI-generated.

  Save `sessionId` and send it as the `session-id` header when you need conversational continuity. See [How to reuse session memory in agent chat](#how-to-reuse-session-memory-in-agent-chat).

* When you want progressive output as the agent's response is generated, stream the request to the [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) endpoint.

  ```bash
  curl -N -L 'https://api.emporix.io/ai-service/{tenant}/agentic/chat-stream' \
  -H 'Content-Type: application/json' \
  -H 'Accept: text/event-stream' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -d '{
      "agentId": "generic-agent",
      "message": "Summarize the delivery options available for order EON1243."
  }'
  ```

  The request body uses the same `agentId` and `message` fields as the synchronous chat request. The endpoint returns the response as a Server-Sent Events stream (`text/event-stream`). Each frame has an `event` name and a JSON object in `data`. Concatenate successive `token` `content` values to build the assistant reply. When present, save `session_id` from the `done` event and send it as the `session-id` header on later turns. See [How to reuse session memory in agent chat](#how-to-reuse-session-memory-in-agent-chat).

  {% hint style="danger" %}
  The `thinking`, `artifact`, and `error` events are in preview mode - some of the features may not be fully operational yet.
  {% endhint %}

  Example stream:

  ```
  event: thinking
  data: {"content":"Looking up delivery options for order EON1243."}

  event: tool_start
  data: {"tool_name":"get-quotes","tool_call_id":"call-1"}

  event: tool_result
  data: {"tool_name":"get-quotes","tool_call_id":"call-1","output":{"quotes":[{"id":"Q1"}]}}

  event: tool_end
  data: {"tool_name":"get-quotes","tool_call_id":"call-1"}

  event: token
  data: {"content":"Standard "}

  event: token
  data: {"content":"delivery is available for order EON1243."}

  event: done
  data: {"agent_id":"generic-agent","agent_type":"generic","session_id":"33a550d0-d812-4fb2-bb0d-d50dbfe3627b","mixins":{"provenance":{"entries":[{"origin":"ai_generated","contentVersion":1,"generationId":"req-1","generatedAt":"2026-11-12T09:00:00Z","generator":"generic-agent","generatorVersion":1,"model":"gpt-4o-mini","reviewStatus":"not_reviewed"}]}},"metadata":{"mixins":{"provenance":"https://res.cloudinary.com/saas-ag/raw/upload/provenance_lswyqe.json"}}}
  ```

  Clients that show this reply to a person use `mixins.provenance.entries` to disclose that the content is AI-generated.

  In this example, the user-facing reply is `Standard delivery is available for order EON1243.` The `thinking` event is optional reasoning and is not part of that reply unless the client displays it. If the agent has the built-in file generator and creates an image or a file, the stream also sends `artifact` events. See [How to let an agent create images and files](#how-to-let-an-agent-create-images-and-files). An in-stream failure arrives as `event: error` with `message` and/or `code` in `data`, for example `{"code":"AGENT_SETUP","message":"Agent setup failed"}`. HTTP `400`, `401`, `403`, and `500` remain JSON problem bodies when the request is rejected before the stream starts.

  Continue the same session on a later streaming turn:

  ```bash
  curl -N -L 'https://api.emporix.io/ai-service/{tenant}/agentic/chat-stream' \
  -H 'Content-Type: application/json' \
  -H 'Accept: text/event-stream' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'session-id: 33a550d0-d812-4fb2-bb0d-d50dbfe3627b' \
  -d '{
      "agentId": "generic-agent",
      "message": "What is the latest delivery date for that order?"
  }'
  ```

  For the full event list and JSON `data` schemas, see [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream).

* When it is more pragmatic to wait for the agent's response, for example, when the agent needs to process more data which takes more time, or the agent needs to wait for another task to be completed, use the asynchronous communication. Send the request to the agent using the [Starting agent async chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-async).

  ```bash
  curl -L 'https://api.emporix.io/ai-service/{tenant}/agentic/chat-async' \
  -H 'tenant: {tenant}' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -d '{
      "agentId": "complaint-agent",
      "message": "Find the details of the customer order \"EON1243\"."
  }'
  ```

  Similarly, provide the relevant `agentId` and pass your query in the `message`.

  In async requests, the response contains the `jobId` parameter, for example:

  ```
  {
      "jobId": "68e3a593b2cb061e36630849"
  }
  ```

  Use the `jobId` to check details of the job through the [Retrieving agent job by its ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/job#get-ai-service-tenant-jobs-jobid) endpoint. The access token must include the `ai.agent_read` scope. For example:

  ```bash
  curl -X 'GET' \
    'https://api.emporix.io/ai-service/{tenant}/jobs/68e3a593b2cb061e36630849' \
    -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
    -H 'accept: application/json'
  ```

  The job entity contains information about the request and response from the agent.

## How to expose an agent through the A2A protocol

Selected generic agents can also be exposed through an A2A-compatible API so external A2A clients can discover the agent contract and invoke it over JSON-RPC.

{% hint style="info" %}
This A2A support is a proof of concept. It is configured outside the public AI Service management API and is available only for agents explicitly enabled in the runtime configuration.
{% endhint %}

The inbound A2A API exposes two endpoints per enabled agent:

* `GET /{tenant}/a2a/{agent_id}/.well-known/agent-card.json` – returns the public A2A Agent Card
* `POST /{tenant}/a2a/{agent_id}` – accepts authenticated A2A JSON-RPC requests such as `SendMessage` and `GetTask`

The Agent Card endpoint is public.

The JSON-RPC endpoint requires the `Authorization: Bearer <token>` header. If the header is missing or invalid, the endpoint returns `401` and the `WWW-Authenticate: Bearer` response header.

The Agent Card endpoint returns `404` if the tenant and agent pair is not exposed for A2A, or if the target agent is disabled or no longer exists. The JSON-RPC endpoint returns `404` after successful authentication if the target agent is disabled or no longer exists.

The generated Agent Card advertises:

* JSON-RPC binding
* protocol version `1.0`
* bearer authentication
* `streaming: false`
* `push_notifications: false`

The card contains the agent name and description, but it does not expose internal prompt, tool, or memory configuration.

Example Agent Card request:

```bash
curl -L \
  --url 'https://api.emporix.io/{tenant}/a2a/{agent_id}/.well-known/agent-card.json' \
  --header 'Accept: application/json'
```

Example JSON-RPC request:

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/{tenant}/a2a/{agent_id}' \
  --header 'Authorization: Bearer {{A2A_BEARER_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --header 'A2A-Version: 1.0' \
  --data '{
    "jsonrpc": "2.0",
    "id": "1",
    "method": "SendMessage",
    "params": {
      "message": {
        "messageId": "m1",
        "role": "ROLE_USER",
        "parts": [
          {
            "text": "Translate to German: good morning"
          }
        ]
      }
    }
  }'
```

A successful `SendMessage` request returns `200` with a JSON-RPC response containing the A2A task state and the generated response artifact. Use the returned task ID with `GetTask` on the same endpoint when you need to retrieve the stored task state.

{% hint style="warning" %}
This PoC emits an A2A 1.x Agent Card. Older A2A 0.x clients may not interoperate with this schema.
{% endhint %}

## How to reuse session memory in agent chat

Session memory keeps conversational data across chat turns within one `session-id`. Memory is opt-in per agent. Reusing the `session-id` header without enabling memory continues the session identity but does not store chat memory.

The OAuth2 access token must include `ai.agent_manage` to set `enabledMemory` on the agent. Chat endpoints require `ai.agentexecution_manage_own` for customer callers, or `ai.agentexecution_manage` for employee and integration callers. Retrieving a session by ID requires `ai.agent_read`.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% stepper %}
{% step %}
##### Enable memory on the agent

Set `enabledMemory` to `true` on the agent. The default is `false`. You can set the flag when you create or replace the agent with the [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) endpoint, or update an existing agent with the [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) endpoint.

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/complaint-agent' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "REPLACE",
      "path": "/enabledMemory",
      "value": true
    }
  ]'
```

A successful request returns `204`. To keep conversational memory for collaborations, repeat this for every collaboration target.
{% endstep %}

{% step %}
##### Reuse the `session-id` header

Call a chat endpoint, for example [Starting agent chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat). Save `sessionId` from the JSON response. On [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream), save `session_id` from the SSE `done` event. On later turns, send that value as the `session-id` header.

The [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) and [Starting agent async chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-async) endpoints use the same header.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/chat' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --header 'session-id: 33a550d0-d812-4fb2-bb0d-d50dbfe3627b' \
  --data '{
    "agentId": "complaint-agent",
    "message": "Use the same customer as in my previous request."
  }'
```

If you omit `session-id` on a follow-up call, the API starts a new session.

The caller that first sends a `session-id` owns the session. Send the follow-up calls with a token of the same customer, the same employee, or the same anonymous storefront session. A customer who logs in with the anonymous token of that storefront session can continue the session started anonymously. Any API client token of the tenant can continue a session started with an API client token. Other callers get `403`. Sessions started by a commerce event cannot be continued. To chat as another user, omit `session-id` and start a new session.
{% endstep %}

{% step %}
##### Keep collaborations in the same session

If the agent lists `agentCollaborations`, those collaborations stay in the caller's session. To keep conversational memory across those agents, it is recommended to set the flag to `true` on the calling agent (the supervisor) and each collaboration target. Listing an agent in `agentCollaborations` does not enable memory for it.

When `enabledMemory` is `false`, the supervisor has no stored conversation history to pass to a hand-off agent. State in the supervisor `userPrompt` the exact information to forward, such as an order ID, customer number, or complaint details. Incomplete or ambiguous instructions result in extra collaboration cycles between the supervisor and the called agent until the required context is available.

To inspect which agents participated, call the [Retrieving agent session by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-sessions-sessionid) endpoint.

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/logs/sessions/33a550d0-d812-4fb2-bb0d-d50dbfe3627b' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

A successful response includes `agents`, the list of agent IDs that participated in the session. For the supervisor collaboration model, see [Agents collaboration](https://developer.emporix.io/agentic-commerce-intelligence/agentic-intelligence/best-practices#agents-collaboration).
{% endstep %}
{% endstepper %}

{% hint style="info" %}
This `session-id` is the AI Service conversation key. It is not the Session Context `session-id` or the cart `session-id`. The same value also scopes attachments and is forwarded as `emporix-session-id` when a tool runs inside an agent session. See [How to pass a media file for the agents to process](#how-to-pass-a-media-file-for-the-agents-to-process).
{% endhint %}

## How to set additional LLM parameters

An agent's `llmConfig` supports optional `additionalParams`, a JSON object of extra model parameters. Use it to pass provider-specific options that are not available as dedicated `llmConfig` fields, including reasoning settings when the selected model supports them.

Parameter names and supported values depend on the provider and model. Use only options documented by the provider for that model. Unsupported options or combinations may be rejected by the provider. Configure reasoning only when the selected model supports it. The same parameter name can have different supported values or behavior across providers and models.

The OAuth2 access token must include `ai.agent_manage` to create or update an agent.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% stepper %}
{% step %}
##### Set `additionalParams` when you create or replace an agent

Call the [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) endpoint. Include `additionalParams` inside `llmConfig`. The `PUT` replaces the whole agent document, so the body must include all required agent fields.

The following example sets OpenAI reasoning effort on create or replace. Adjust `provider`, `model`, and the rest of the agent body for your tenant.

```bash
curl -L \
  --request PUT \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/complaint-agent' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --header 'Content-Language: *' \
  --data '{
    "name": {
      "en": "Complaint Agent"
    },
    "description": {
      "en": "Complaint agent"
    },
    "type": "complaint",
    "enabled": true,
    "userPrompt": "Handle customer complaints and draft a clear response.",
    "llmConfig": {
      "provider": "openai",
      "model": "gpt-6.1-sol",
      "token": {
        "id": "openai-token"
      },
      "temperature": 0.2,
      "maxTokens": 1000,
      "additionalParams": {
        "top_p": 0.9,
        "reasoning_effort": "medium"
      }
    },
    "triggers": [
      {
        "type": "endpoint"
      }
    ],
    "maxRecursionLimit": 20,
    "mcpServers": []
  }'
```

A successful create returns `201`. A successful replace returns `204`. Read APIs return the persisted `llmConfig.additionalParams` on the agent.
{% endstep %}

{% step %}
##### Update `additionalParams` on an existing agent

Call the [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) endpoint. Replace `/llmConfig/additionalParams` with a JSON object.

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/complaint-agent' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "REPLACE",
      "path": "/llmConfig/additionalParams",
      "value": {
        "reasoning_effort": "none"
      }
    }
  ]'
```

A successful request returns `204`.
{% endstep %}
{% endstepper %}

### Additional parameters examples

Use a JSON object as the root value. Configure reasoning only when the selected model supports it. The same parameter name can have different supported values or behavior across providers and models.

{% tabs %}
{% tab title="General" %}
```json
{
  "top_p": 0.9
}
```
{% endtab %}

{% tab title="OpenAI" %}
```json
{
  "reasoning_effort": "medium"
}
```

Supported effort values depend on the model. For models that support disabling reasoning, use:

```json
{
  "reasoning_effort": "none"
}
```
{% endtab %}

{% tab title="Anthropic" %}
`budget_tokens` is the provider thinking budget. Thinking tokens count toward `maxTokens`, so set `maxTokens` higher than `budget_tokens` (for example, `maxTokens` `8000` with `budget_tokens` `4096`).

```json
{
  "thinking": {
    "type": "enabled",
    "budget_tokens": 4096
  }
}
```
{% endtab %}

{% tab title="Google" %}
```json
{
  "thinking_config": {
    "thinking_level": "high",
    "include_thoughts": true
  }
}
```
{% endtab %}
{% endtabs %}

For the schema definition, see [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid). In the Management Dashboard, the same options are entered in **Additional parameters** on the agent **Model** tab. See [AI Agents](https://app.gitbook.com/s/8GgoeZEZYjZrpjOU6w52/agentic/agents#configure-ai-model).

## How to pass a media file for the agents to process

Agents can retrieve data from media attachments and use that data to execute some steps or pass it over to other agents to process. You can attach media files and then use them in the agent chat.

The following MIME types are supported:
* image/jpeg
* image/png
* application/pdf
* text/csv
* text/plain
* application/json
* application/xml or text/xml
* text/html
* application/vnd.openxmlformats-officedocument.spreadsheetml.sheet

The file extension must match the MIME type, for example `.json` for `application/json` or `.xlsx` for the XLSX type. Legacy Excel files (`.xls`) are not supported.

Media file size can be up to 10 MB.

The agent reads the files as follows:

* JSON and XML – the agent receives the file content as text.
* HTML – the agent receives the visible text of the page. Scripts and styles are left out.
* XLSX – the agent receives each sheet with its name and its cell values row by row. Formula cells show their last calculated value, not the formula.

The agent refuses a file in the following cases:

* The XML declares a document type definition (DTD) or entities. This is blocked for security reasons and also applies to the XML parts inside an XLSX file.
* The content cannot be read as its file type, for example malformed JSON.
* The content is too large to process, for example a very large spreadsheet.

In these cases, the upload still succeeds with `201`, and the agent tells you in its chat reply that it cannot read the file. Correct or simplify the file, for example remove the DTD declaration, and upload it again.

The later chat request must send the same `sessionId` as the upload. The chat `agentId` must be an agent that already has the attachment assigned:

* `agentId` – The path parameter of [Uploading attachment](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-agentid-attachments) must match `agentId` in the chat request body. After reuse, match the target agent instead.
* `sessionId` – Send the upload response value as the `session-id` header on the chat request.

This pairing applies to [Starting agent chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat), [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream), and [Starting agent async chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-async). 

To use the file with a different agent, first assign the attachment to that agent. See [Reuse an attachment with another agent](#reuse-an-attachment-with-another-agent).

{% stepper %}
{% step %}
##### Upload a file to an agent

To upload a file to an agent, use the dedicated [Uploading attachment](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-agentid-attachments) endpoint. The `agentId` in the path assigns the file to that agent.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/{agentId}/attachments' \
  --header 'Content-Type: multipart/form-data' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --form 'attachment=@"order_request.pdf"'

```

The successful response returns an attachment `id` and a `sessionId` that scopes the upload to your chat session. Save both values. You need them when you call agent chat in the next step. Use the same `{agentId}` in the chat body. The same `session-id` is required for attachments and for session memory. See [How to reuse session memory in agent chat](#how-to-reuse-session-memory-in-agent-chat).

How the `sessionId` in the response is set:
* If you send a `session-id` header on the upload request (optional), the response returns the exact same value.
* If you omit the header, the API generates a new `sessionId` for you.

If the `session-id` header names a session that another caller started, the upload returns `403`.

Example response:

```
{
    "id": "6a1d5961a8c0af22364a2c54",
    "sessionId": "bdec151b-303f-4344-b41d-ccf307fb7907"
}
```

Attaching a media file of an unsupported type results in the `400` error, for example:

```
{
    "resourceId": null,
    "message": "The provided 'image/svg+xml' content type is not supported for agent chat. Supported file extensions: csv, htm, html, jpeg, jpg, json, pdf, png, text, txt, xlsx, xml",
    "code": 400,
    "status": "Bad Request",
    "details": []
}
```

{% endstep %}

{% step %}
##### Refer to the attachment in agent chat

The file is assigned to the agent. In the chat request, reference it and add any extra instructions. Call the agent, for example with the [Starting agent chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat) endpoint. Include the upload `id` as `attachments[].attachmentId` in the request body. Send the same `session-id` header and the same `agentId` as the upload path:

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/chat' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --header 'session-id: bdec151b-303f-4344-b41d-ccf307fb7907' \
  --data '{
    "agentId": "{agentId}",
    "message": "Find products or equivalents from the attached order request and create an order for the customer",
    "attachments": [
      {
        "attachmentId": "6a1d5961a8c0af22364a2c54",
        "caption": "Order Request",
        "purpose": "Serves as a basis to create an order with the data, customer, and products mentioned in the file."
      }
    ]
  }'
```

The agent can now process the data according to its rules and code of conduct.

If the chat `agentId` does not match the agent that received the upload, the request returns `400`:

```
{
    "resourceId": null,
    "message": "Agent chat attachment with id=6a1d5961a8c0af22364a2c54 cannot be used to chat with agentId=complaint-agent",
    "code": 400,
    "status": "Bad Request",
    "details": []
}
```
{% endstep %}

{% step %}
##### Reuse an attachment with another agent

To assign existing media to an agent, call [Uploading attachment](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-agentid-attachments) with `attachmentId` instead of a file. Put the target agent's `agentId` in the path. Send `attachmentId` in an `application/json` body. The `attachmentId` form field is also supported. The response is `200` with the attachment `id` and `sessionId`. If you omit the `session-id` header, save the `sessionId` from the response for later chat requests.

With the `ai.agentexecution_manage` scope, `attachmentId` can be any existing media asset. The asset does not have to belong to the session. With only the `ai.agentexecution_manage_own` scope, the attachment must already belong to the `session-id` session. With either scope, if another caller started the `session-id` session, the API returns `403`.

AI Service adds an `AGENT` reference on the media asset. After this call, chat with the new `agentId`, the returned `sessionId` as the `session-id` header, and the same `attachments[].attachmentId`.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/{agentId}/attachments' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'session-id: bdec151b-303f-4344-b41d-ccf307fb7907' \
  --data '{
    "attachmentId": "6a1d5961a8c0af22364a2c54"
  }'
```
{% endstep %}
{% endstepper %}

## How to let an agent create images and files

{% hint style="danger" %}
This functionality is in preview mode - some of the features may not be fully operational yet.
{% endhint %}

An agent can generate images and create downloadable files during a streaming chat, for example a product visual or a PDF summary of an order. The agent uses the built-in file generator, a native tool with the reserved ID `file_generator`. In the Management Dashboard, it is listed as **Built-in file generator** under the agent's native tools. It can create text, Markdown, source code, CSV, JSON, YAML, XML, and PDF files. Image generation depends on the agent's model. If the model cannot generate images, the stream sends an `artifact` event with the `failed` status and the `CAPABILITY_UNAVAILABLE` error code.

Generated images and files are stored as private Media Service assets. The chat stream sends only their metadata. A failed image or file does not fail the text answer.

The following scopes are required:

* `ai.agent_manage` – to add the built-in file generator to the agent.
* `ai.agentexecution_manage_own` for customer callers, or `ai.agentexecution_manage` for employee and integration callers – to chat with the agent.
* `media.asset_manage` – in the token you use for chat. Without it, the agent answers in text only.
* `media.asset_read` – in the token you use to download the images and files.

[Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) and [Starting agent chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat) return images and files. The stream can also send a `pending` image. [Starting agent async chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-async) does not.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% stepper %}
{% step %}
##### Add the built-in file generator to the agent

The built-in file generator is not a tool you create. Add its reserved ID, `file_generator`, to the agent's `nativeTools` with the [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) endpoint. A successful request returns `204`.

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/order-assistant' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "ADD",
      "path": "/nativeTools",
      "value": {
        "id": "file_generator"
      }
    }
  ]'
```

Creating a tool with the ID `file_generator` through [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#put-ai-service-tenant-agentic-tools-toolid) returns `400`. A tool with type `file` and any other ID does not enable images or files.

{% endstep %}

{% step %}
##### Ask for an image or a file in the chat stream

Call [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) and ask the agent for the result you need.

```bash
curl -N -L 'https://api.emporix.io/ai-service/{tenant}/agentic/chat-stream' \
-H 'Content-Type: application/json' \
-H 'Accept: text/event-stream' \
-H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
-d '{
    "agentId": "order-assistant",
    "message": "Create a PDF summary of order EON1243."
}'
```

Besides the `token` events with the text answer, the stream sends `artifact` events for each image or file. A file arrives as one event. An image can first arrive as `pending` and then as `ready` or `failed`:

```
event: token
data: {"content":"Here is the summary of order EON1243."}

event: artifact
data: {"artifactId":"6f1c0b2e1a2b4c3d9e8f1122","kind":"file","filename":"order-EON1243-summary.pdf","mimeType":"application/pdf","size":48213,"status":"ready"}

event: done
data: {"agent_id":"order-assistant","agent_type":"generic","session_id":"33a550d0-d812-4fb2-bb0d-d50dbfe3627b"}
```

Handle each `artifact` event by its `status`:

* `pending` – An image is still being generated. Show a placeholder. A later event with the same `generationId` replaces it.
* `ready` – The asset is stored. Use `artifactId` to download it.
* `failed` – This image or file could not be created. `errorCode` tells you why, for example `CAPABILITY_UNAVAILABLE` or `OVERSIZED`. Keep showing the text answer.

{% endstep %}

{% step %}
##### Download the image or file

Use the `artifactId` as the asset ID in [Retrieving a download URL](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#get-media-tenant-assets-assetid-download-url).

```bash
curl -i \
  'https://api.emporix.io/media/{tenant}/assets/6f1c0b2e1a2b4c3d9e8f1122/download-url?disposition=inline' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

Set `disposition=inline` to display an image in your UI. Omit it to download the file as an attachment. You can also stream the content through [Downloading an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#get-media-tenant-assets-assetid-download).

{% endstep %}
{% endstepper %}

## How to export and import AI agents

Exporting AI agents lets you migrate your agents configuration together with their dependent tools and MCP servers.

You can use the export and import to:

* Back up agents for disaster recovery
* Migrate agents from development to production
* Share agents across different tenants
* Clone agents for testing

{% stepper %}
{% step %}
##### Export agents

Collect the `agentIds` you want to export, then call the [Exporting agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/import-export#post-ai-service-tenant-agentic-agents-export) endpoint. Export requires the `ai.agent_read` scope.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/export' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "agentIds": [
      "complaint-agent-id"
    ]
  }'
```

The response contains:

* `data`: a Base64-encoded JSON payload with the exported agents, tools, and MCP servers.
* `checksum`: a hash of the decoded `data` string.
* `jobId`: the export job identifier (you can poll the [Retrieving agent job by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/job#get-ai-service-tenant-jobs-jobid) endpoint if you need job status updates).

Store both `data` and `checksum`. You will need them when importing.
{% endstep %}

{% step %}
##### Import agents

Use the payload obtained during export and call the [Importing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/import-export#post-ai-service-tenant-agentic-agents-import) endpoint. Import requires the `ai.agent_manage` scope.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/ai-service/{tenant}/agentic/agents/import' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "data": "<BASE64_PAYLOAD_FROM_EXPORT>",
    "checksum": "<CHECKSUM_FROM_EXPORT>"
  }'
```

The response summarizes what was imported and returns a `jobId`.

* The built-in file generator (`file_generator`) is part of the export but is not created as a tool. The import summary marks it with the `EXISTS` state, and imported agents keep it in `nativeTools`.
* If imported tools or MCP servers already exist in the target tenant, they're reused.
* If they don't exist, new instances are created. If a token is required, they get a **disabled state** for your review, if no token is required, they get **enabled** state.
* Imported agents are also disabled by default as a safety measure.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
After importing the agent, review the entities in the response summary and check if any required API tokens or credentials need to be configured before enabling the agent.
{% endhint %}
 
