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

# AI RAG Indexer Tutorial

You can use the AI RAG Indexer Service to keep your vector database in sync with Emporix data and to discover which attributes are available for Retrieval-Augmented Generation (RAG) and filtering. The service supports the built-in entity types **product**, **order**, **customer**, and **legal entity**, and **custom entity types** created in the [Schema Service](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/).

Follow this tutorial to learn how to create a RAG tool with indexable and filterable fields that you can use in an AI agent.

{% hint style="info" %}
To let an agent find customers or legal entities without configuring indexed and filterable fields, use the `search` native tool. See [How to create a search tool for customers and legal entities](../ai-service/ai-tutorial.md#how-to-create-a-search-tool-for-customers-and-legal-entities).
{% endhint %}

## Prerequisites

* The OAuth2 access token must include the `ai.agent_read` and `ai.agent_manage` scopes. To trigger a reindex job, the token must also include the `indexing.search_manage` scope.
* For built-in entity types, use `product`, `order`, `customer`, or `legal-entity` as the `{type}` path parameter.
* For custom entities, the custom type must exist in the Schema Service. The `{type}` in indexer URLs must match the `config.entityType`.

{% hint style="warning" %}
Note that removing a custom entity from the Emporix system results in automatic deletion of RAG tools that reference that entity.
{% endhint %}

## How to prepare RAG indexing

{% stepper %}
{% step %}
##### Discover indexable fields

Before creating a RAG tool, call the AI RAG Indexer metadata endpoints for your entity type.

Call the [Listing fields for RAG search](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/metadata#get-ai-rag-indexer-tenant-type-rag-metadata) endpoint to get the RAG fields. 

{% tabs %}
{% tab title="Product" %}

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-rag-indexer/{{tenant}}/product/rag-metadata' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Sample response:

```json
[
  "code",
  "name.en",
  "labels.description.de",
  "mixins.additionalattributes.temperature",
  "segmentIds"
]
```

{% endtab %}

{% tab title="Order" %}

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-rag-indexer/{{tenant}}/order/rag-metadata' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Sample response:

```json
[
  "id",
  "status",
  "customer.email",
  "customer.firstName",
  "customer.lastName",
  "customer.company",
  "siteCode",
  "currency",
  "entries",
  "shippingAddress.city",
  "billingAddress.city"
]
```

{% endtab %}

{% tab title="Custom Entity" %}

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-rag-indexer/{{tenant}}/car-parts/rag-metadata' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Sample response (field paths depend on your custom schema):

```json
[
  "code",
  "name.en",
  "description.en",
  "mixins.carparts.brand",
  "mixins.carparts.oemNumber",
  "mixins.carparts.vehicleCompatibility",
  "mixins.carparts.specifications"
]
```
{% endtab %}

{% tab title="Customer" %}

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-rag-indexer/{{tenant}}/customer/rag-metadata' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Sample response:

```json
[
  "customerNumber",
  "contactEmail",
  "company",
  "addresses.city"
]
```

{% endtab %}

{% tab title="Legal Entity" %}

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-rag-indexer/{{tenant}}/legal-entity/rag-metadata' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Sample response:

```json
[
  "name",
  "legalInfo.legalName",
  "legalInfo.taxRegistrationNumber"
]
```

{% endtab %}
{% endtabs %}

{% hint style="info" %}
Replace the sample paths with the values returned by `rag-metadata` for your tenant. Mixin keys must match your Schema Service attribute definitions.
{% endhint %}

Use the response paths in the `indexedFields[].key` when you 
create a RAG tool in the upcoming step.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

{% endstep %}

{% step %}
##### Discover filterable fields

Call the [Listing fields for vector search filtering](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/metadata#get-ai-rag-indexer-tenant-type-filter-metadata) endpoint to retrieve the field paths for filtering search.

{% tabs %}
{% tab title="Product" %}

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-rag-indexer/{{tenant}}/product/filter-metadata' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Sample response:

```json
[
  { "key": "code", "type": "string" },
  { "key": "id", "type": "string" },
  { "key": "published", "type": "boolean" },
  { "key": "segmentIds", "type": "list" }
]
```

{% endtab %}

{% tab title="Order" %}

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-rag-indexer/{{tenant}}/order/filter-metadata' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Sample response:

```json
[
  { "key": "id", "type": "string" },
  { "key": "status", "type": "string" },
  { "key": "customer.email", "type": "string" },
  { "key": "siteCode", "type": "string" },
  { "key": "currency", "type": "string" },
  { "key": "legalEntityId", "type": "string" }
]
```

{% endtab %}

{% tab title="Custom Entity" %}

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-rag-indexer/{{tenant}}/car-parts/filter-metadata' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Sample response (field paths depend on your custom schema):

```json
[
  { "key": "id", "type": "string" },
  { "key": "code", "type": "string" },
  { "key": "mixins.carparts.brand", "type": "string" },
  { "key": "mixins.carparts.category", "type": "string" },
  { "key": "mixins.carparts.vehicleMake", "type": "string" },
  { "key": "mixins.carparts.inStock", "type": "boolean" }
]
```

{% endtab %}

{% tab title="Customer" %}

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-rag-indexer/{{tenant}}/customer/filter-metadata' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Sample response:

```json
[
  { "key": "id", "type": "string" },
  { "key": "customerNumber", "type": "string" },
  { "key": "contactEmail", "type": "string" },
  { "key": "company", "type": "string" },
  { "key": "defaultAddress.city", "type": "string" }
]
```

{% endtab %}

{% tab title="Legal Entity" %}

```bash
curl -L \
  --request GET \
  --url 'https://api.emporix.io/ai-rag-indexer/{{tenant}}/legal-entity/filter-metadata' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

Sample response:

```json
[
  { "key": "id", "type": "string" },
  { "key": "name", "type": "string" },
  { "key": "legalInfo.legalName", "type": "string" },
  { "key": "legalInfo.taxRegistrationNumber", "type": "string" }
]
```

{% endtab %}
{% endtabs %}

Use the returned field paths in `filterFields[].key` when creating a tool in the upcoming step. 

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

{% endstep %}

{% step %}
##### Create an AI tool using RAG functionality

When you know which fields to index and filter, call the [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#put-ai-service-tenant-agentic-tools-toolid) endpoint to create or update a `rag_emporix` tool. 

Set the `toolId` in the URL path (for example, `rag-product`, `rag-order`, `rag-customer`, `rag-legal-entity`, or `rag-car-parts`). The `indexedFields` and `filterFields` are required for `rag_emporix` tools – specify the paths from the responses returned in previous steps:
* The `indexedFields` can use optional name aliases. 
* For the `filterFields`, add relevant descriptions so that the agent knows when to apply the filters.

{% tabs %}
{% tab title="Product" %}

```bash
curl --request PUT \
  'https://api.emporix.io/ai-service/{{tenant}}/agentic/tools/rag-product' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Product Search RAG Tool",
    "type": "rag_emporix",
    "enabled": true,
    "config": {
      "prompt": "Use this tool when the user asks to find, compare, or look up products in the catalog.",
      "entityType": "product",
      "embeddingConfig": {
        "provider": "emporix_openai"
      },
      "indexedFields": [
        { "key": "code", "name": "Product code" },
        { "key": "name.en", "name": "English name" },
        { "key": "description.en", "name": "English description" }
      ],
      "filterFields": [
        {
          "key": "code",
          "name": "Product code",
          "description": "Exact product SKU or catalog code. Use when the user provides a specific product code."
        },
        {
          "key": "published",
          "name": "Published",
          "description": "Set to true when the user should only see products visible in the catalog."
        },
        {
          "key": "segmentIds",
          "name": "Customer segments",
          "description": "List of segment IDs. Use when results must be limited to products available for specific customer segments."
        }
      ]
    }
  }'
```

{% endtab %}

{% tab title="Order" %}

```bash
curl --request PUT \
  'https://api.emporix.io/ai-service/{{tenant}}/agentic/tools/rag-order' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Order Search RAG Tool",
    "type": "rag_emporix",
    "enabled": true,
    "config": {
      "prompt": "Use this tool when the user asks to find, look up, or filter orders by customer, status, site, or other order details.",
      "entityType": "order",
      "embeddingConfig": {
        "provider": "emporix_openai"
      },
      "indexedFields": [
        { "key": "id", "name": "Order ID" },
        { "key": "status", "name": "Order status" },
        { "key": "customer.email", "name": "Customer email" },
        { "key": "customer.firstName", "name": "Customer first name" },
        { "key": "customer.lastName", "name": "Customer last name" },
        { "key": "customer.company", "name": "Customer company" },
        { "key": "siteCode", "name": "Site code" },
        { "key": "currency", "name": "Currency" }
      ],
      "filterFields": [
        {
          "key": "id",
          "name": "Order ID",
          "description": "Exact order identifier. Use when the user provides a specific order ID."
        },
        {
          "key": "status",
          "name": "Order status",
          "description": "Order status. Possible values: IN_CHECKOUT, CREATED, CONFIRMED, DECLINED, SHIPPED, COMPLETED."
        },
        {
          "key": "customer.email",
          "name": "Customer email",
          "description": "Customer email address. Use when the user asks for orders placed by a specific customer."
        },
        {
          "key": "siteCode",
          "name": "Site code",
          "description": "Site identifier. Use when results must be limited to orders from a specific shop or site."
        },
        {
          "key": "currency",
          "name": "Currency",
          "description": "Three-letter currency code (for example EUR or USD). Use when the user filters orders by currency."
        },
        {
          "key": "legalEntityId",
          "name": "Legal entity",
          "description": "Legal entity ID. Use when results must be limited to orders placed on behalf of a specific legal entity."
        }
      ]
    }
  }'
```

{% endtab %}

{% tab title="Custom Entity" %}

```bash
curl --request PUT \
  'https://api.emporix.io/ai-service/{{tenant}}/agentic/tools/rag-car-parts' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Car Parts Search",
    "type": "rag_emporix",
    "enabled": true,
    "config": {
      "prompt": "Use this tool when the user asks to find automotive parts by name, part number, OEM reference, or vehicle fitment (make, model, year).",
      "entityType": "car-parts",
      "embeddingConfig": {
        "provider": "emporix_openai"
      },
      "indexedFields": [
        { "key": "code", "name": "Part number" },
        { "key": "name.en", "name": "English part name" },
        { "key": "description.en", "name": "English description" },
        { "key": "mixins.carparts.brand", "name": "Brand" },
        { "key": "mixins.carparts.oemNumber", "name": "OEM number" },
        { "key": "mixins.carparts.vehicleCompatibility", "name": "Vehicle compatibility" },
        { "key": "mixins.carparts.specifications", "name": "Technical specifications" }
      ],
      "filterFields": [
        {
          "key": "code",
          "name": "Part number",
          "description": "SKU or catalog part number. Use when the user provides an exact part number."
        },
        {
          "key": "mixins.carparts.oemNumber",
          "name": "OEM number",
          "description": "Original equipment manufacturer part number. Use when the user searches by OEM reference."
        },
        {
          "key": "mixins.carparts.brand",
          "name": "Brand",
          "description": "Manufacturer or aftermarket brand (for example Bosch, Brembo, Mann)."
        },
        {
          "key": "mixins.carparts.category",
          "name": "Category",
          "description": "Part category such as brakes, filters, engine, suspension, or electrical."
        },
        {
          "key": "mixins.carparts.vehicleMake",
          "name": "Vehicle make",
          "description": "Vehicle manufacturer (for example Volkswagen, BMW, Ford). Use for fitment filtering."
        },
        {
          "key": "mixins.carparts.vehicleModel",
          "name": "Vehicle model",
          "description": "Vehicle model (for example Golf, 3 Series). Use together with make and year."
        },
        {
          "key": "mixins.carparts.vehicleYear",
          "name": "Model year",
          "description": "Production or model year (for example 2018). Use for fitment filtering."
        },
        {
          "key": "mixins.carparts.condition",
          "name": "Condition",
          "description": "Part condition. Possible values: NEW, REFURBISHED, USED."
        },
        {
          "key": "mixins.carparts.inStock",
          "name": "In stock",
          "description": "Set to true when the user asks for parts that can be ordered now."
        }
      ]
    }
  }'
```

{% endtab %}

{% tab title="Customer" %}

```bash
curl --request PUT \
  'https://api.emporix.io/ai-service/{{tenant}}/agentic/tools/rag-customer' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Customer Search RAG Tool",
    "type": "rag_emporix",
    "enabled": true,
    "config": {
      "prompt": "Use this tool when the user asks to find or look up customers by customer number, email, company, or city.",
      "entityType": "customer",
      "embeddingConfig": {
        "provider": "emporix_openai"
      },
      "indexedFields": [
        { "key": "customerNumber", "name": "Customer number" },
        { "key": "contactEmail", "name": "Contact email" },
        { "key": "company", "name": "Company" },
        { "key": "addresses.city", "name": "Address city" }
      ],
      "filterFields": [
        {
          "key": "customerNumber",
          "name": "Customer number",
          "description": "Exact customer number. Use when the user provides a specific customer number."
        },
        {
          "key": "contactEmail",
          "name": "Contact email",
          "description": "Customer email address. Use when the user asks for a customer with a specific email."
        },
        {
          "key": "company",
          "name": "Company",
          "description": "Company name. Use when results must be limited to customers of a specific company."
        }
      ]
    }
  }'
```

{% endtab %}

{% tab title="Legal Entity" %}

```bash
curl --request PUT \
  'https://api.emporix.io/ai-service/{{tenant}}/agentic/tools/rag-legal-entity' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Legal Entity Search RAG Tool",
    "type": "rag_emporix",
    "enabled": true,
    "config": {
      "prompt": "Use this tool when the user asks to find or look up legal entities by name, legal name, or tax registration number.",
      "entityType": "legal-entity",
      "embeddingConfig": {
        "provider": "emporix_openai"
      },
      "indexedFields": [
        { "key": "name", "name": "Name" },
        { "key": "legalInfo.legalName", "name": "Legal name" },
        { "key": "legalInfo.taxRegistrationNumber", "name": "Tax registration number" }
      ],
      "filterFields": [
        {
          "key": "id",
          "name": "Legal entity ID",
          "description": "Exact legal entity identifier. Use when the user provides a specific legal entity ID."
        },
        {
          "key": "legalInfo.taxRegistrationNumber",
          "name": "Tax registration number",
          "description": "Tax registration number. Use when the user searches for a legal entity by its tax number."
        }
      ]
    }
  }'
```

{% endtab %}
{% endtabs %}

{% hint style="info" %}
Align `indexedFields` and `filterFields` with the output of `rag-metadata` and `filter-metadata` for your tenant. 
{% endhint %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../ai-service/api-reference/" %}
[api-reference](../ai-service/api-reference/)
{% endcontent-ref %}
{% endstep %}

{% step %}
##### Trigger a reindex job

When the tool is configured, call the [Creating a reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) endpoint to regenerate embeddings for the selected entity type. The reindex endpoint currently performs a full rebuild.

{% tabs %}
{% tab title="Product" %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/indexing/{{tenant}}/reindex-jobs' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "entityType": "PRODUCT",
    "rag": true
  }'
```

For products, set `"rag": true` so the reindex job generates vector embeddings for your `rag_emporix` tool, using the `indexedFields` defined in the tool configuration. Without this flag, only the storefront search index is rebuilt; the vector database used for RAG retrieval is not updated.

{% endtab %}

{% tab title="Order" %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/indexing/{{tenant}}/reindex-jobs' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "entityType": "ORDER"
  }'
```

{% endtab %}

{% tab title="Custom Entity" %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/indexing/{{tenant}}/reindex-jobs' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "entityType": "CAR_PARTS"
  }'
```

{% endtab %}

{% tab title="Customer" %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/indexing/{{tenant}}/reindex-jobs' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "entityType": "CUSTOMER"
  }'
```

The `rag` flag applies only to products. Don't set it for customers.

{% endtab %}

{% tab title="Legal Entity" %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/indexing/{{tenant}}/reindex-jobs' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "entityType": "LEGAL-ENTITY"
  }'
```

Use `LEGAL-ENTITY` with a hyphen, not an underscore. The `entityType` value is case-insensitive. As for customers, don't set the `rag` flag.

{% endtab %}
{% endtabs %}

The service fetches every entity of the specified type (`product`, `order`, `customer`, `legal-entity`, or custom entity type). Embeddings are generated per entity and vector database records are updated. You receive a `201` or `200` response with a reindex job ID, which allows you to track the progress.

{% hint style="danger" %}
Reindexing is a computationally expensive and time-consuming operation, especially for large catalogs or high order volumes. It may significantly increase infrastructure costs, processing time, and overall system load. For this reason, perform reindexing only when truly necessary — for example, after major configuration changes, embedding model updates, or structural schema modifications. Avoid triggering it frequently or without clear intent.
{% endhint %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

{% endstep %}

{% step %}
##### Attach the tool to an agent

Assign the tool ID (for example, `rag-product`, `rag-order`, `rag-customer`, `rag-legal-entity`, or `rag-car-parts`) to an AI agent so it can be invoked during agentic chat. Use the [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) endpoint or configure the agent in Management Dashboard.

{% hint style="info" %}
For broader agent setup and chat flows, see the [AI Service Tutorial](../ai-service/ai-tutorial.md).
{% endhint %}

{% hint style="warning" %}
A user group can restrict the custom instances of a custom entity type in its `customInstanceRestrictions` field. When an agent answers a member of such a group, it cannot use `rag_emporix` tools for this type, not even for the custom instances that match the restriction. This applies regardless of the member's scopes. To learn how to set the field, see [Upserting a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#put-iam-tenant-groups-groupid).
{% endhint %}

{% endstep %}
{% endstepper %}
