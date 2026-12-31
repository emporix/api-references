---
description: Stay up to date with Emporix API and service changes.
icon: arrows-rotate-reverse
layout:
  width: default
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
  tags:
    visible: true
  actions:
    visible: true
---

# 2026

{% updates format="full" %}

{% update date="RELEASE_DATE" tags="major-change" %}

## Coupon Service - access control for referral coupons

##### Overview

The endpoints for retrieving and creating the referral coupon of a customer now check who calls them. A logged-in customer can retrieve and create only their own referral coupon, with the customer access token. No scope is needed. Other callers need a token with the required scope. Calls that do not meet these rules return `403`, even when the customer does not exist. This way, the response does not reveal whether a customer exists.

If your backend integration calls these endpoints, use a token with the `coupon.coupon_manage` scope. To only retrieve a referral coupon, the `coupon.coupon_read` scope is enough. If your storefront calls these endpoints, use the customer access token of the logged-in customer and that customer's number as `customerNumber`. Anonymous tokens no longer work. Redeeming a referral coupon is not affected.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving customer's referral coupon](https://developer.emporix.io/api-documentation/api-guides/rewards-and-promotions/coupon/api-reference/referral-coupon-management#get-coupon-tenant-referral-coupons-customernumber) | Requires the `coupon.coupon_manage` or `coupon.coupon_read` scope, or the access token of the customer who owns the referral coupon. Returns `403` for anonymous tokens and for the numbers of other customers. |
| [Creating a referral coupon code for a given customer](https://developer.emporix.io/api-documentation/api-guides/rewards-and-promotions/coupon/api-reference/referral-coupon-management#post-coupon-tenant-referral-coupons-customernumber) | Requires the `coupon.coupon_manage` scope, or the access token of the customer who owns the referral coupon. Returns `403` for anonymous tokens, for tokens with only the `coupon.coupon_read` scope, and for the numbers of other customers. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="RELEASE_DATE" tags="improvement" %}

## Cloud Functions - API address of the environment

##### Overview

Every cloud function hosted by Emporix now receives the `EMPORIX_BASE_URL` environment variable when it is deployed. The value is the Emporix API address of the environment that hosts the function: `https://api.emporix.io` on production and `https://api-preprod.emporix.io` on preprod. You no longer have to set the address yourself.

If a function has its own `EMPORIX_BASE_URL`, that value is used instead. An empty value, or a value with only spaces, counts as not set. The automatic value is not shown in the function's list of environment variables.

Functions that are already running receive the variable with their next deployment.

{% hint style="warning" %}
If the code of a function on preprod uses the production address only when `EMPORIX_BASE_URL` is not set, the function calls the preprod API after its next deployment. To keep calling production, add your own `EMPORIX_BASE_URL` with the production address before you deploy.
{% endhint %}

For the rules and an example, see [Emporix API address](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/extensibility-cases/extension-hosting#emporix-api-address).

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-30" tags="major-change" %}

## Customer Service - new status codes for login and password requests

##### Overview

Login, password reset, and password change requests now return different status codes in some cases:

* A valid password reset request always returns `204`. The email is sent only to active customers, so `204` does not confirm that an email was sent.
* Login and password change requests return `401` for a locked account and for an account without a password, the same as for a wrong password.

If your storefront handles the previous `400`, `403`, or `404` responses in these cases, update it.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Sending a request to reset a customer password](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/credentials#post-customer-tenant-password-reset) | Returns `204` for an email address without an account, instead of `404`, and for an inactive customer, instead of `403`. No email is sent in these cases. |
| [Logging in a customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-login) | Returns `401` for a locked account, instead of `403`, and for an account without a password, instead of `400`. A customer who is inactive or on hold and sends the correct password still receives `403`. |
| [Changing a customer password](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/credentials#post-customer-tenant-password-change) | Returns `401` for a locked account, instead of `403`, and for an account without a password, instead of `400`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-30" tags="new-feature" %}

## IAM, Schema, and Search Services - custom instance restrictions for user groups

##### Overview

You can now limit which custom instances the members of a user group can view and manage. For example, you can limit a group to the documents of selected companies.

To do so, set the new `customInstanceRestrictions` field on the group. For each custom entity type, define the attribute values that a custom instance must have. A value can be fixed, or it can refer to the current user or the group.

A restriction only limits access and does not grant it. The same group must also have an access control that contains a scope for reading or managing the custom instances. If a user belongs to several groups, the widest access applies, separately for viewing and managing. For the full rules and examples, see [How to control access to custom instances](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/utilities/schema/schema#how-to-control-access-to-custom-instances).

The restrictions do not limit requests with a service access token, the audit logs, or media assets. If the restrictions cannot be checked at the moment, the Schema Service and the Search Service return `503`. In this case, send the request again later.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#post-iam-tenant-groups) | Accepts `customInstanceRestrictions`. Rejects an invalid restriction with `400`. |
| [Upserting a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#put-iam-tenant-groups-groupid) | Accepts `customInstanceRestrictions`. Rejects an invalid restriction with `400`. If the request sets `customInstanceRestrictions` and another request changes the group at the same time, returns `409`, even without `metadata.version`. |
| • [Retrieving a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#get-iam-tenant-groups-groupid)<br>• [Retrieving all groups](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#get-iam-tenant-groups)<br>• [Retrieving all groups to which a user is assigned](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-groups)<br>• [Retrieving user group info](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-groups-groupid) | Returns `customInstanceRestrictions`. |
| • [Retrieving scopes of a specific user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-scopes)<br>• [Retrieving scopes of a requested user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-me-scopes) | If restrictions apply to the user, `scopes` also contains internal scopes for these restrictions. The internal scopes do not grant access. Do not use them in your integration. |
| • [Retrieving all custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances)<br>• [Searching for custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances-search) | Returns only the custom instances that the restrictions allow the user to view. |
| [Retrieving a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances-id) | Returns `404` for a custom instance that the restrictions do not allow the user to view. |
| • [Creating a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances)<br>• [Upserting a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#put-schema-tenant-custom-entities-type-instances-id)<br>• [Patching a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#patch-schema-tenant-custom-entities-type-instances-id)<br>• [Deleting a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#delete-schema-tenant-custom-entities-type-instances-id) | Returns `403` if the restrictions allow the user to view the custom instance but not to manage it. Returns `404` if they allow neither. |
| • [Creating custom instances in bulk](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances-bulk)<br>• [Upserting custom instances in bulk](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#put-schema-tenant-custom-entities-type-instances-bulk)<br>• [Patching custom instances in bulk](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#patch-schema-tenant-custom-entities-type-instances-bulk)<br>• [Deleting custom instances in bulk](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#delete-schema-tenant-custom-entities-type-instances-bulk) | Returns `207` with a separate code for each item. The code is `403` if the restrictions allow the user to view the custom instance but not to manage it, and `404` if they allow neither. The other items are still processed. With `validateReferences=true`, an item can also have the code `503` if the restrictions cannot be checked. Send these items again later. |
| [Searching documents](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search#post-search-tenant-search-type) | For a custom entity type, returns only the documents that the restrictions allow the user to view. If a restriction uses an attribute, filters and sorting on this attribute become case-insensitive for all users. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-30" tags="new-feature" %}

## Indexing Service - object positions in localized lists in BatteryIncluded

##### Overview

In BatteryIncluded product documents, the objects of a mixin list with localized fields are split into a non-localized part and one part per language. Each part now contains `_idx`, the position of the object in the product's list, starting at 0. A storefront can use `_idx` to combine the parts of an object, for example the `key` of a product specification with its localized label. Site-aware mixins under `_product_siteAware` get `_idx` in the same way.

Match the parts by `_idx` and not by their order, because an object without any localized value for a language is left out of that language. A localized value of `null` in such an object now always counts as a missing value.

The name `_idx` is reserved. If the objects in such a list have their own `_idx` field, the index contains the position instead, and the product data is not changed.

Existing documents get the field with their next product update. To add it to all products at once, run a product reindex.

For the rules and an example, see [Combining localized lists](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/system-management/search/batteryincluded/mixins#combining-localized-lists).

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-28" tags="improvement" %}

## Customer Service - support for `jwks_uri` in token exchange

##### Overview

Token exchange can now verify external access tokens with the current signing keys of your identity provider. The optional `jwks_uri` field in the `tokenExchange` configuration entry contains the HTTPS address where the identity provider publishes its keys. Emporix loads the keys from that address, so a key rotation does not require a configuration change. The keys are cached for about 5 minutes. A token signed with a new key can be rejected until the cache expires.

With `jwks_uri`, the `issuer` and `audience` fields are required. The `jwks_uri` field takes precedence over the static `jwks` object and the token introspection. Configuration entries without `jwks_uri` work as before.

To add `jwks_uri` to a configuration entry, contact [Emporix Support](mailto:support@emporix.com). For the configuration details and examples, see [SSO with Token Exchange](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/quickstart/authentication-and-authorization/customer-authentication/token-exchange#configuration).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Exchanging an external access token for an Emporix customer token](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-exchangeauthtoken) | Verifies the token with the keys from `jwks_uri` when the selected configuration entry contains the field. Returns `400` when `jwks_uri` is not an HTTPS address, or when `issuer` or `audience` is missing next to it. Returns the new `502` response with the `token_exchange_keys_unavailable` error code when the keys cannot be loaded. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-23" tags="new-feature" %}

## Schema Service - `minLength` and `maxLength` for `TEXT` attributes

##### Overview

You can now limit the number of characters in text values of mixin schemas. Set the optional `minLength` and `maxLength` properties on `TEXT` attributes, or in `arrayType` for a list of text, where they apply to each item. The limits are not available for localized attributes.

The limits are enforced for entities whose service validates mixin values against the schema. In those services, a value outside the limits is rejected with `400` when you create or update an entity. Stored values are not validated again when you update a schema.

For an example, see [How to limit the length of text values](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/schema#how-to-limit-the-length-of-text-values).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| • [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas)<br>• [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id) | Accepts `minLength` and `maxLength` on `TEXT` attributes and in `arrayType`. Rejects an invalid limit, or a limit on an attribute that does not support it, with `400`. |
| • [Retrieving a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas-id)<br>• [Retrieving all schemas](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas) | Returns `minLength` and `maxLength` on `TEXT` attributes and in `arrayType`. |
| • [Providing a file](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas-file) | Reads `minLength` and `maxLength` from the uploaded JSON Schema file and returns them in the response. Limits on localized fields are ignored. Rejects the whole file with `400` when a limit is negative, not an integer, or greater than `2147483647`. |
| • [Exporting Custom Entities](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/export-import#post-schema-tenant-custom-entities-export) | Returns `minLength` and `maxLength` in the exported schemas. |
| • [Importing Custom Entities](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/export-import#post-schema-tenant-custom-entities-import) | Accepts `minLength` and `maxLength` in the imported schemas. Rejects an invalid limit with `400`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-21" tags="new-feature" %}

## AI Service - built-in Emporix documentation tool

##### Overview

The new built-in Emporix documentation tool (native tool type `documentation`) lets an agent search and read the Emporix documentation when it answers. You do not create this tool, and it has no settings. Add its reserved ID `emporix_documentation` to the agent's `nativeTools`. Unlike the built-in file generator, the tool does not require any extra scope in the caller's token.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | Accepts the reserved `emporix_documentation` ID in `nativeTools`. |
| [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | Accepts the reserved `emporix_documentation` ID in `nativeTools`. |
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid) | With `expand=nativeTools`, returns the built-in Emporix documentation tool as a `documentation` native tool. |
| [Listing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents) | With `expand=nativeTools`, returns the built-in Emporix documentation tool as a `documentation` native tool. |
| [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search) | With `expand=nativeTools`, returns the built-in Emporix documentation tool as a `documentation` native tool. |
| [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#put-ai-service-tenant-agentic-tools-toolid) | Rejects the reserved `emporix_documentation` ID with `400`. |
| [Exporting agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/import-export#post-ai-service-tenant-agentic-agents-export) | Includes the built-in Emporix documentation tool when an exported agent uses it. |
| [Importing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/import-export#post-ai-service-tenant-agentic-agents-import) | Does not create a tool with the reserved `emporix_documentation` ID. Imported agents keep the ID in `nativeTools`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-21" tags="minor-change" %}

## AI, Product, and Quote Services - more precise types and values in API references

##### Overview

The API references describe some types, values, and paths more precisely. The services do not change. If you generate a client from the API references, regenerate it.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| • [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid)<br>• [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | `triggers[].config.events` is a list of at least one Commerce Event name from Listing commerce events, not a single string. `llmConfig.baseProvider` lists the values `openai`, `google`, and `anthropic`; any letter case is accepted. |
| • [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid)<br>• [Listing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents)<br>• [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search) | Returns `triggers[].config.events` as a list and `llmConfig.baseProvider` in lowercase. |
| • [Creating a new product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products)<br>• [Upserting a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#put-product-tenant-products-productid)<br>• [Partially updating a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#patch-product-tenant-products-productid)<br>• [Creating multiple products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products-bulk)<br>• [Upserting multiple products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#put-product-tenant-products-bulk)<br>• [Partially updating products in bulk](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#patch-product-tenant-products-bulk) | `bundledProducts[].amount` is a decimal number greater than `0`, not an integer. Fractional amounts, such as `1.5`, are allowed. |
| • [Retrieving a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products-productid)<br>• [Retrieving all products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products)<br>• [Searching for products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products-search) | Returns `bundledProducts[].amount` as a decimal number. |
| • [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) | `path` is a string that contains the real item ID and mixins path, for example `/items/2298854309b06d4c6d3cf1zfe/price`, not a fixed list of values. The quote-level metadata mixins form is `/metadata/mixins/{mixinsPath}`, not `/metadata/{mixinsPath}`. |
| • [Retrieving quote history](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-history#get-quote-tenant-quotes-quoteid-history) | Returns `path` as a string with the real item ID and mixins path, as sent in the update, for example `/items/2298854309b06d4c6d3cf1zfe/price`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-21" tags="new-feature, major-change" %}

## Quote Service - messages on quotes in progress

##### Overview

Customers and employees can now exchange messages on a quote in the `IN_PROGRESS` status. The new `ADD` operation on the `/message` path adds a message without changing the quote. The message is stored in the quote history, and the other party is notified by email.

Customers can no longer change the status of a quote in the `IN_PROGRESS` status. A customer `REPLACE` operation on the `/status` path for such a quote, also to the same `IN_PROGRESS` status, now fails with the `400` status code and the new `QUOTE_NOT_OPEN_FOR_CUSTOMER` error code. Previously, a request with the same `IN_PROGRESS` status succeeded and overwrote the status comment and the quote reason. To respond to the merchant, customers add a message with the `ADD` operation on the `/message` path.

If your tenant uses its own Mailjet account, set up the two new email templates or turn the emails off. See [Quote emails](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/integrations/communication-integration/mailjet#quote-emails).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) | Accepts the `ADD` operation on the new `/message` path for a quote in the `IN_PROGRESS` status. Returns `400` with the `QUOTE_NOT_OPEN_FOR_CUSTOMER` error code when a customer changes the status of a quote in the `IN_PROGRESS` status. |
| [Retrieving quote history](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-history#get-quote-tenant-quotes-quoteid-history) | Returns an entry with the `ADD` operation and the `/comment` path for each added message. The `userType` property shows whether a customer or an employee wrote it. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-18" tags="new-feature" %}

## AI Service - requests handed to another agent

##### Overview

An agent can hand a chat request on to another agent, which then answers it. The chat responses show which agent answered and which agent handed the request on, and the request and session logs record both agents. If no agent can be selected, the chat endpoint returns `502` and the chat stream sends the `ROUTING_FAILED` error code. Some agent templates are listed and can be cloned only by tenants with the matching feature enabled.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Starting agent chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat) | Returns the agent that answered in `agentId` and the new `routedBy` field when the request is handed to another agent. Returns `502` when no agent can be selected. |
| [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) | Sends the new `routing` event before the first `token` when the request is handed to another agent. The `done` event returns the agent that answered in `agent_id` and the new `routed_by` field. The `error` event returns the new code `ROUTING_FAILED` when no agent can be selected. |
| [Starting agent async chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-async) | Returns `400` and creates no job when the requested agent supports only the `chat` and `chat-stream` endpoints. |
| [Listing agent requests](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-requests) | Returns the new `routedBy` field. For a request handed to another agent, `triggerAgentId` is the agent that answered. |
| [Retrieving agent request by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-requests-requestid) | Returns the new `routedBy` field. For a request handed to another agent, `triggerAgentId` is the agent that answered. |
| [Searching agent requests](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#post-ai-service-tenant-agentic-logs-requests-search) | Returns the new `routedBy` field. For a request handed to another agent, `triggerAgentId` is the agent that answered. |
| [Listing agent sessions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-sessions) | Returns the new `routedBy` field. For a session with a request handed to another agent, `triggerAgentId` is the agent that handed the request on. |
| [Retrieving agent session by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-sessions-sessionid) | Returns the new `routedBy` field. For a session with a request handed to another agent, `triggerAgentId` is the agent that handed the request on. |
| [Searching agent sessions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#post-ai-service-tenant-agentic-logs-sessions-search) | Returns the new `routedBy` field. For a session with a request handed to another agent, `triggerAgentId` is the agent that handed the request on. |
| [Listing available agent templates](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-template#get-ai-service-tenant-agentic-templates) | Lists some templates only for tenants with the matching feature enabled. |
| [Searching agent templates](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-template#post-ai-service-tenant-agentic-templates-search) | Lists some templates only for tenants with the matching feature enabled. |
| [Creating agent instance based on a template](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-template#post-ai-service-tenant-agentic-templates-templateid-agents) | Returns `404` for a template that is available only with a feature the tenant has not enabled. For a template with a reserved agent ID, returns `400` when the request uses a different `id`, and `409` when the agent already exists. Also returns `400` when the reserved ID is used with another template. |
| [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | Returns `400` when the request creates an agent with an ID reserved by an agent template. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-17" tags="major-change" %}

## AI Service - agent sessions bound to their owner

##### Overview

An agent chat session now belongs to the caller who first sends its `session-id`. Later chat and attachment requests must come from the same customer, employee, or anonymous storefront session. A customer who logs in with the anonymous token of the storefront session can continue the session started anonymously, and any API client token of the tenant can continue a session started with an API client token. Other callers get `403` with the message `The session is not available for this caller.` Sessions started by a commerce event cannot be continued. If your integration shares one `session-id` between different users, start a separate session for each user.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Starting agent chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat) | Returns `403` when the session from the `session-id` header belongs to another caller. |
| [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) | Returns `403` when the session from the `session-id` header belongs to another caller. |
| [Starting agent async chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-async) | Returns `403` when the session from the `session-id` header belongs to another caller. |
| [Uploading attachment](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-agentid-attachments) | Returns `403` when the session from the `session-id` header belongs to another caller. |
| [Listing agent sessions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-sessions) | New property `owner` added to the response. |
| [Retrieving agent session by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-sessions-sessionid) | New property `owner` added to the response. |
| [Searching agent sessions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#post-ai-service-tenant-agentic-logs-sessions-search) | New property `owner` added to the response. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-15" tags="major-change" %}

## Price Service - restrictions visible only with a price scope

##### Overview

The `restrictions` object in price responses now contains the `principals` and `priceListId` fields only when the token has the `price.price_read` or `price.price_manage` scope. The `price.price_read_by_vendor` and `price.price_manage_by_vendor` scopes return these fields only when the request has a non-empty `vendor-id` header, with the vendor's ID as its value. For all other callers, including anonymous and customer tokens, the response contains only `siteCodes` and `validity`. A missing `principals` field does not mean that the price is valid for everyone. To keep receiving the fields, send a token with the `price.price_read` or `price.price_manage` scope.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving all prices](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices#get-price-tenant-prices) | Returns `restrictions.principals` and `restrictions.priceListId` only for tokens with a price scope. |
| [Retrieving a price](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices#get-price-tenant-prices-priceid) | Returns `restrictions.principals` and `restrictions.priceListId` only for tokens with a price scope. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-15" tags="improvement" %}

## Customer Service - read-only mixin properties

##### Overview

The Customer Service protects mixin properties that are marked as `readOnly` in the mixin schemas of customers and customer addresses. Customers cannot set or change such properties in their own profile or addresses, and B2B company admins without `customer.customer_manage` cannot set or change them for the customers they manage. A request can still contain a read-only property with its stored value, so a storefront can send back the whole profile or address as it retrieved it. Merchants and integrations with `customer.customer_manage` can set and change read-only properties. Other services do not check `readOnly`.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-signup) | Customers cannot set read-only mixin properties in `customerDetails.mixins` or `customerAddress.mixins`. |
| [Updating a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/account-and-profile#patch-customer-tenant-me) | Customers cannot set or change read-only mixin properties in their profile. |
| [Adding a customer address](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/addresses#post-customer-tenant-me-addresses) | Customers cannot set read-only mixin properties of a new address. |
| [Updating a customer address](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/addresses#patch-customer-tenant-me-addresses-addressid) | Customers cannot set or change read-only mixin properties of their address. |
| [Creating a customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#post-customer-tenant-customers) | Callers with `customer.customer_manage_own` but not `customer.customer_manage`, for example B2B company admins, cannot set read-only mixin properties. |
| [Upserting a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#put-customer-tenant-customers-customernumber) | Callers with `customer.customer_manage_own` but not `customer.customer_manage`, for example B2B company admins, cannot set or change read-only mixin properties. |
| [Updating a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#patch-customer-tenant-customers-customernumber) | Callers with `customer.customer_manage_own` but not `customer.customer_manage`, for example B2B company admins, cannot set or change read-only mixin properties. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-11" tags="new-feature, improvement" %}

## Import Service - JSON files and JSON in source fields

##### Overview

A file-based stream can now import JSON files, as one JSON document or as JSON Lines, also compressed as `.gz` or `.zip`. In the stream's `sourceDataset`, `recordsPath` points to the list of records, or `recordsAtRoot: true` reads the file itself as the records. Fields are named as in a JSON response from an HTTP source, for example `customer.address.city`.

A stream can also read JSON held as text in a source field, such as a CSV column or an XML element. The new `jsonColumns` property lists those fields, and their contents become fields of their own: an `attributes` column holding `{"color": "red"}` gives `attributes.color`.

A run now fails the stream with the error code `CONFIGURATION` when a file's content is in a format other than the one the connection reads, for example a JSON file queued for a CSV stream. A JSON record or a `jsonColumns` field that cannot be read fails alone with `REJECTED_BY_SOURCE`, and the rest of the file is imported.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Uploading a file for a stream to import](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#post-importtool-tenant-streams-streamid-files) | Accepts JSON and JSON Lines files. |
| [Retrieving all streams of a configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) | Returns `recordsPath` or `recordsAtRoot` in `sourceDataset`, and the new `jsonColumns` property. |
| [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) | Returns `recordsPath` or `recordsAtRoot` in `sourceDataset`, and the new `jsonColumns` property. |
| [Retrieving a stream's files](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#get-importtool-tenant-streams-streamid-files) | Returns the status `FAILED` for a file in a format other than the one the connection reads. |
| [Retrieving run errors](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-errors) | Returns `CONFIGURATION` for a file in the wrong format or a JSON file the stream cannot read, and `REJECTED_BY_SOURCE` for a JSON record or `jsonColumns` field that cannot be read. |

##### Known problems

There are no known problems.

{% endupdate %}
{% update date="2026-12-11" tags="improvement" %}

## Import Service - monthly import limit and switched-off tenants

##### Overview

The import limits now include the monthly import limit and say whether the Import Service is switched on for the tenant. `maxEntitiesPerMonth` limits how many records real runs create or update in Emporix per calendar month (UTC), and `monthlyUsage` shows this month's usage and when the limit starts again. When the limit is used up, the service rejects a real run or a retry with `429 Too Many Requests`. A dry run and a run that deletes records are still accepted. When `enabled` is `false`, the Import Service is switched off for the tenant and every other endpoint returns `403 Forbidden`.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving import limits](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/license#get-importtool-tenant-license) | Response includes `maxEntitiesPerMonth`, `monthlyUsage`, and `enabled`. |
| [Triggering an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-configs-configid-runs) | Returns `429 Too Many Requests` when the monthly import limit is used up. |
| [Retrying the failed records of a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-retry) | Returns `429 Too Many Requests` when the monthly import limit is used up. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-11" tags="new-feature" %}

## Import Service - customer and client management targets

##### Overview

A stream can now import customers and their addresses, and B2B master data such as legal entities, their locations, and their contacts. The following new `targetWriter` values are available:

* `emporix.customer` – customers
* `emporix.customerAddress` – addresses in a customer's address book
* `emporix.legalEntity` – legal entities, that is, companies and their subsidiaries
* `emporix.location` – locations of legal entities
* `emporix.contactAssignment` – assignments of customers as contacts of legal entities

A stream that uses one of these writers must be a `STANDALONE` or a `FAN_OUT` stream. Product and category streams can now also be `FAN_OUT` streams. For example, two `FAN_OUT` streams of a customer stream can write the addresses and the contact assignments of its customers.
The following new `targetOptions` settings control how the records are written:

* `matchField` – for `emporix.customer`, whether existing customers are found by email (`EMAIL`, the default) or by customer number (`ID`)
* `sendPasswordReset` – for `emporix.customer`, whether a new customer that is created without a password hash is sent a link to set a password
* `whenParentMissing` – for `emporix.legalEntity`, whether a subsidiary whose parent does not exist yet waits for its parent (`HOLD`, the default) or is created as a company and linked to its parent later (`CREATE_THEN_LINK`)

Each new writer supports one `writeStrategy`: `PATCH` for customers and addresses, `MERGE_PUT` for legal entities, and `REPLACE_PUT` for locations and contact assignments. With `MERGE_PUT`, a legal entity keeps the data that the stream does not map, such as its customer groups.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving all streams of a configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) | Returns the new `targetWriter` values and the `matchField`, `sendPasswordReset`, and `whenParentMissing` settings in `targetOptions`. |
| [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) | Returns the new `targetWriter` values and the `matchField`, `sendPasswordReset`, and `whenParentMissing` settings in `targetOptions`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-11" tags="improvement" %}

## Import Service - records that wait for their references

##### Overview

A category, legal entity, or contact assignment that references a record that does not exist in Emporix yet now waits instead of failing. For example, a subsidiary can come before its parent legal entity in the feed, and a category before its parent category. At the end of the run, the waiting records are tried again in passes, until a pass writes nothing more. A record that is still waiting after the last pass fails with the new error code `MISSING_REFERENCE`, whose message names the missing record, and its stream finishes `PARTIAL`. A link between records that cannot be applied, for example a location that cannot be added to its legal entity, fails with the new error code `LINK`. Nothing waits beyond the run.

The new `waiting` counter is part of the run counter reconciliation: `recordsRead` equals `created + updated + skipped + unresolvedParents + deleted + failed + collapsed + embedded + waiting`. `waiting` is `0` on a run that finishes `SUCCEEDED` or `PARTIAL`. Each stream also reports `waitingPasses`, the number of passes the run made over its waiting records. The run diagnostics list a `MISSING_REFERENCE` row for each record that failed this way, with the missing records in `waitingFor`.

To learn how to reconcile the counters and resolve missing references, see the [Import Service Tutorial](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/utilities/import-service/import-service).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) | Returns `waiting` on the run and on each stream, and `waitingPasses` on each stream. |
| [Retrieving run history](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-configs-configid-runs) | Returns `waiting` on each run. |
| [Streaming run progress](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-events) | Includes `waiting` in the `stream` and `run` events. |
| [Retrieving run errors](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-errors) | Returns the `MISSING_REFERENCE` error code for a record whose referenced record does not exist and was not written by the run, and the `LINK` error code for a link between records that could not be applied. |
| [Retrieving run diagnostics](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-diagnostics) | Accepts `MISSING_REFERENCE` as `kind` and returns `MISSING_REFERENCE` rows with the new `waitingFor` field. |
| [Downloading run diagnostics as CSV](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-diagnostics-csv) | Accepts `MISSING_REFERENCE` as `kind`. The `waitingFor` column names the missing records of a `MISSING_REFERENCE` row. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-09" tags="improvement" %}

## Order Service - status transitions of confirmed orders

##### Overview

A `CONFIRMED` order now offers the `SHIPPED`, `COMPLETED`, and `DECLINED` transitions whether or not it has shipment data. Previously, `SHIPPED` was available only for orders with shipments, and `COMPLETED` only for orders without them. Shipment details stay optional, and you can add them before or after you change the status. Transitions available to customers are unchanged. For details, see [Add shipment data to an order](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/orders/order/order#add-shipment-data-to-an-order).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving status transitions for an order](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#get-order-v2-tenant-salesorders-orderid-transitions) | Returns `SHIPPED`, `COMPLETED`, and `DECLINED` for every `CONFIRMED` order. |
| [Updating order status](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#post-order-v2-tenant-salesorders-orderid-transitions) | Accepts `SHIPPED` and `COMPLETED` for a `CONFIRMED` order regardless of its shipments. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-12-08" tags="new-feature" %}

## Customer Service - site-scoped customer accounts

##### Overview

The new tenant configuration key `customerAccountScope` decides how customer accounts are identified. Every tenant has the key, set to `TENANT` unless changed. The key takes one of the following values:

* `TENANT` – one email address identifies one customer account in the whole tenant.
* `SITE` – one email address can have a separate customer account on each site. Each new customer gets an assigned site, `siteCode`, which cannot be changed. Signup, login, password reset, account activation link resend, and customer creation requests must include the site. Social login and token exchange requests take the site from the `site_code` of the selected configuration entry, or from the `siteCode` query parameter.

When `customerAccountScope` holds a value other than `TENANT` or `SITE`, signup, login, password reset, social login, token exchange, account activation link resend, and customer creation requests return `400`. When the configuration cannot be read, signup, login, password reset, account activation link resend, and customer creation requests return `503`. A changed value takes effect within one hour.

{% hint style="danger" %}
Switch the scope only on a tenant without live customers, for example a test or development tenant. On a tenant that already has customers, the switch can stop them from logging in. After a switch to `SITE`, customers without an assigned site can no longer log in. After a switch back to `TENANT`, customers with an assigned site can no longer log in. Before you switch to `SITE`, make sure that every storefront and integration that signs up or logs in customers sends the site in its requests.
{% endhint %}

The `customer.created`, `customer.updated`, and `customer.sign-up` events contain `siteCode`. In every tenant, the `customer.sign-up` event sent when a customer confirms the account through double opt-in includes `email` and `siteCode`, and has `createdBySeller` set to `false`.

Customer emails can use site-specific link and storefront values. To set one, create a configuration key named `{key}.{siteCode}`, for example `customer.passwordreset.redirecturl.main`. If the `emailCustomerLanguageSupport` configuration is enabled, customer emails use the preferred language of the customer found within the scope.

For the signup, login, and password reset flow in `SITE` scope, see [How to manage site-scoped customer accounts](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/companies-and-customers/customer-management/customer-management-tutorial#how-to-manage-site-scoped-customer-accounts). To change the scope, see [Customer account scope](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/configuration/configuration-service/configuration-service-tutorial#customer-account-scope).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-signup) | Accepts the top-level `siteCode`. In `SITE` scope, `siteCode` is required, must be an existing site, and becomes the assigned site. The request returns `409` only for an email address that already has an account on that site. In `TENANT` scope, a request with `siteCode` returns `400`. In every tenant, a request with `siteCode` inside `customerDetails` returns `400`. |
| [Logging in a customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-login) | Accepts `siteCode`. In `SITE` scope, `siteCode` is required and selects the account on that site, and the customer access token carries that site. A missing `siteCode`, or a site where the email address has no account, returns `401`. In `TENANT` scope, a request with `siteCode` returns `401`. |
| [Validating a token](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#get-customer-tenant-validateauthtoken) | Returns `siteCode`, the site of the customer's access token. For a token without a site, the value is an empty string. |
| [Exchanging an external access token for an Emporix customer token](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-exchangeauthtoken) | In `SITE` scope, finds or creates the customer account on the site set in the `site_code` field of the selected `tokenExchange` configuration entry. When one entry serves several sites, the new `siteCode` query parameter provides the site and takes precedence over `site_code`. The customer access token carries that site. When no site is provided or the site does not exist, the request returns `400`. In `TENANT` scope, a request with `siteCode` returns `400`. |
| [Logging in a customer with social login](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-sociallogin) | In `SITE` scope, finds or creates the customer account on the site set in the `site_code` field of the selected `socialLogin` configuration entry. When one entry serves several sites, the new `siteCode` query parameter provides the site and takes precedence over `site_code`. The customer access token carries that site. When no site is provided or the site does not exist, the request returns `400`. In `TENANT` scope, a request with `siteCode` returns `400`. |
| [Updating a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/account-and-profile#patch-customer-tenant-me) (customer-managed) | Keeps the assigned site unchanged. In every tenant, a different `siteCode`, or `null` while a site is stored, returns `400`. For a customer with an assigned site, a `preferredSite` that differs from `siteCode`, or `null`, returns `400`. |
| [Retrieving a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/account-and-profile#get-customer-tenant-me) | Returns `siteCode` for a customer with an assigned site. |
| [Sending a request to reset a customer password](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/credentials#post-customer-tenant-password-reset) | In `SITE` scope, `site` is required and selects the account of the email address on that site. A missing `site` returns `401`, and an email address without an account on that site returns `404`. The reset link uses the `customer.passwordreset.redirecturl.{site}` configuration when it exists. |
| [Creating a customer account with double opt-in](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/double-opt-in#get-customer-tenant-signup-optin-token) | With automatic login, the customer access token of a customer with an assigned site carries the assigned site. |
| [Resending an account activation link to a customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/double-opt-in#post-customer-tenant-signup-optin-refresh_token) | Accepts `siteCode`. In `SITE` scope, `siteCode` is required and selects the customer on that site. The activation link uses the `redirectUrl` of the `customerOptIn.{siteCode}` configuration when it exists. In `TENANT` scope, a request with `siteCode` returns `400`. |
| [Retrieving a list of customers](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#get-customer-tenant-customers) | Returns `siteCode` for each customer with an assigned site. To find customers by assigned site, use `q=siteCode:{siteCode}`. To find customers without an assigned site, use `q=siteCode:null`. |
| [Creating a customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#post-customer-tenant-customers) | Accepts `siteCode`. In `SITE` scope, `siteCode` is required, must be an existing site, and becomes the assigned site. The request returns `409` only for an email address that already has an account on that site. An omitted `preferredSite` is set to the assigned site, and a different value returns `400`. In `TENANT` scope, a request with `siteCode` returns `400`. |
| [Searching for customers](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#post-customer-tenant-customers-search) | Returns `siteCode` for each customer with an assigned site. To find customers by assigned site, use `siteCode:{siteCode}` in `q`. To find customers without an assigned site, use `siteCode:null`. |
| [Upserting a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#put-customer-tenant-customers-customernumber) | Applies the `siteCode` and `preferredSite` rules of customer creation when it creates a customer. When it updates a customer, a different `siteCode`, or `null` while a site is stored, returns `400` in every tenant. For a customer with an assigned site, a `preferredSite` that differs from `siteCode`, or `null`, returns `400`. |
| [Updating a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#patch-customer-tenant-customers-customernumber) (tenant-managed) | Keeps the assigned site unchanged. In every tenant, a different `siteCode`, or `null` while a site is stored, returns `400`. For a customer with an assigned site, a `preferredSite` that differs from `siteCode`, or `null`, returns `400`. |
| [Importing customers in bulk](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/import-and-migration#post-customer-tenant-customers-import) | Applies the `siteCode` and `preferredSite` rules of customer creation to each item. In `SITE` scope, every item needs a `siteCode`. An item that breaks these rules gets the `400` status at its position in the response. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-08" tags="improvement" %}

## Cart Service - support for site-scoped customer accounts

##### Overview

Carts now stay on the assigned site of their customer. A customer has an assigned site when the customer's `siteCode` is set. Customers created while the tenant's `customerAccountScope` is set to `SITE` have an assigned site. Carts of customers without an assigned site get the tenant's default site when `siteCode` is omitted.

Endpoints that work on a single cart return `403` when the cart is on a site other than the site of the customer's access token. This check does not apply to callers with the `cart.cart_manage` scope.

For how a customer gets an assigned site, see [How to manage site-scoped customer accounts](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/companies-and-customers/customer-management/customer-management-tutorial#how-to-manage-site-scoped-customer-accounts).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts) | Sets an omitted or empty `siteCode` to the customer's assigned site, and rejects any other `siteCode` with `400`. If there is no customer, or the customer has no assigned site, sets an omitted `siteCode` to the tenant's default site. |
| [Retrieving cart details by criteria](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#get-cart-tenant-carts) | The `siteCode` query parameter is now optional. An omitted `siteCode` is set to the customer's assigned site or, if there is none, to the tenant's default site. If the customer has an assigned site and `create` is `true`, creates a cart only on that site and returns `404` for another `siteCode`. Returns `403` when the matching cart is on a site other than the site of the customer's access token. |
| [Retrieving cart details by ID](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#get-cart-tenant-carts-cartid) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Updating a cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#put-cart-tenant-carts-cartid) | Ignores `siteCode` in the request body. If the cart's customer has an assigned site, returns `400` when the cart is on another site, or when a caller with the `cart.cart_manage` scope changes `customerId` to a customer whose assigned site differs from the site of the cart. Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Deleting a cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#delete-cart-tenant-carts-cartid) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Changing a cart site](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts-cartid-changesite) | If the cart's customer has an assigned site, rejects a `siteCode` that differs from that site with `400`, and the site of the cart does not change. Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Changing a cart currency](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts-cartid-changecurrency) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Merging carts](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts-cartid-merge) | Returns `403` when the cart in the path or any cart in the request body is on a site other than the site of the customer's access token. After the merge, the cart in the path keeps its site. |
| [Retrieving all products added to a cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#get-cart-tenant-carts-cartid-items) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Adding a product to cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#post-cart-tenant-carts-cartid-items) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Deleting all products added to a cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#delete-cart-tenant-carts-cartid-items) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Retrieving a cart item](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#get-cart-tenant-carts-cartid-items-itemid) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Updating a cart item](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#put-cart-tenant-carts-cartid-items-itemid) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Removing an item from cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#delete-cart-tenant-carts-cartid-items-itemid) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Applying a discount to cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/discounts#post-cart-tenant-carts-cartid-discounts) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Removing all discounts from cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/discounts#delete-cart-tenant-carts-cartid-discounts) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Returning all discounts from the cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/discounts#get-cart-tenant-carts-cartid-discounts) | Returns `403` when the cart is on a site other than the site of the customer's access token. |
| [Removing a discount from cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/discounts#delete-cart-tenant-carts-cartid-discounts-discountindex) | Returns `403` when the cart is on a site other than the site of the customer's access token. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-08" tags="improvement, minor-change" %}

## Order Service - support for site-scoped customer accounts

##### Overview

Orders now stay on the assigned site of their customer, and customers see only orders on the site of their access token. A customer has an assigned site when the customer's `siteCode` is set. Customers created while the tenant's `customerAccountScope` is set to `SITE` have an assigned site.

The release brings the following changes:

* Orders of a customer with an assigned site get that site when the request names no site. A request that names another site returns `400`.
* The customer-managed endpoints check the site of the customer's access token. An order on another site, or without a site, returns `403`.
* In every tenant, an order update that changes `siteCode` or sets it to `null` now goes through the same restriction and site checks as an update that changes `restriction`. When the `enableSyncBetweenRestrictionsAndSiteCodes` tenant configuration is `true`, a `siteCode` outside the caller's restrictions, or a `siteCode` that is not defined in the system, returns `400`.

For how a customer gets an assigned site, see [How to manage site-scoped customer accounts](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/companies-and-customers/customer-management/customer-management-tutorial#how-to-manage-site-scoped-customer-accounts).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new order](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#post-order-v2-tenant-salesorders) | If the order's customer has an assigned site, sets `siteCode` to that site when the request names no site. Returns `400` when the request names another site. |
| [Updating an order](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#put-order-v2-tenant-salesorders-orderid) | If the order's customer has an assigned site, returns `400` when the request changes `siteCode` to another site or sets it to `null` or an empty value. Returns `400` when the request changes `customer.id` to a customer whose assigned site differs from the order's `siteCode`. In every tenant, applies the restriction and site checks to a changed `siteCode`. |
| [Partially updating an order](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#patch-order-v2-tenant-salesorders-orderid) | If the order's customer has an assigned site, returns `400` when the request changes `siteCode` to another site or sets it to `null` or an empty value. Returns `400` when the request changes `customer.id` to a customer whose assigned site differs from the order's `siteCode`. In every tenant, applies the restriction and site checks to a changed `siteCode`. |
| [Retrieving a list of orders](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-customer-managed#get-order-v2-tenant-orders) | If the customer's access token has a site, returns only orders on that site. |
| [Retrieving order details](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-customer-managed#get-order-v2-tenant-orders-orderid) | Returns `403` when the customer's access token has a site and the order is on another site or has no site. |
| [Retrieving status transitions for a specific order](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-customer-managed#get-order-v2-tenant-orders-orderid-transitions) | Returns `403` when the customer's access token has a site and the order is on another site or has no site. |
| [Updating order status](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-customer-managed#post-order-v2-tenant-orders-orderid-transitions) | Returns `403` when the customer's access token has a site and the order is on another site or has no site. The order status does not change. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-08" tags="improvement" %}

## Checkout Service - support for site-scoped customer accounts

##### Overview

The checkout now checks the site of the customer's access token, and the guest email check follows the tenant's `customerAccountScope` configuration. A customer has an assigned site when the customer's `siteCode` is set. Customers created while the tenant's `customerAccountScope` is set to `SITE` have an assigned site.

For how a customer gets an assigned site, see [How to manage site-scoped customer accounts](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/companies-and-customers/customer-management/customer-management-tutorial#how-to-manage-site-scoped-customer-accounts).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Triggering a checkout](https://developer.emporix.io/api-documentation/api-guides/checkout/checkout/api-reference/checkouts#post-checkout-tenant-checkouts-order) | Returns `403` when the customer's access token has a site and the cart or quote is on another site. For a cart checkout, the customer or approval checks can return `401` instead. When `allowAnonymousCheckoutWithExistingCustomerEmail` is `false`, a guest checkout returns `400` if the guest's email address belongs to a customer without an assigned site in `TENANT` scope, or to a customer whose assigned site is the site of the cart in `SITE` scope. If `customerAccountScope` has a value other than `TENANT` or `SITE`, such a guest checkout returns `400`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-08" tags="improvement" %}

## Quote Service - support for site-scoped customer accounts

##### Overview

Quotes now respect the assigned site of their customer, and the customer lookup by email address follows the tenant's `customerAccountScope` configuration. A customer has an assigned site when the customer's `siteCode` is set. Customers created while the tenant's `customerAccountScope` is set to `SITE` have an assigned site. A customer with an assigned site can be the customer of a quote only for that site. A customer without an assigned site can be the customer of a quote for any site.

For how a customer gets an assigned site, see [How to manage site-scoped customer accounts](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/companies-and-customers/customer-management/customer-management-tutorial#how-to-manage-site-scoped-customer-accounts).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes) | Finds the customer for `customerEmail` within the scope. In `TENANT` scope, it is the customer with that email address and without an assigned site. In `SITE` scope, it is the customer with that email address whose assigned site is the `siteCode` of the quote. Returns `400` when no customer matches, or when `customerAccountScope` has a value other than `TENANT` or `SITE`. Returns `400` when the customer, identified by `customerId`, `customerEmail`, or the cart, has an assigned site that differs from the `siteCode` of the quote. |
| [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) | Returns `400` when a patch operation on the `/customerId` path sets a customer whose assigned site differs from the `siteCode` of the quote. The quote keeps its customer. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-08" tags="improvement" %}

## Session Context Service - support for site-scoped customer accounts

##### Overview

Session contexts of a customer with an assigned site now stay on that site. A customer has an assigned site when the customer's `siteCode` is set. Customers created while the tenant's `customerAccountScope` is set to `SITE` have an assigned site. Anonymous sessions and sessions of customers without an assigned site are not affected.

For how a customer gets an assigned site, see [How to manage site-scoped customer accounts](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/companies-and-customers/customer-management/customer-management-tutorial#how-to-manage-site-scoped-customer-accounts).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Updating a session context](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/session-context/api-reference/session-management#put-session-context-tenant-context-sessionid) | If `customerId` identifies a customer with an assigned site, stores the assigned site when `siteCode` is missing or blank. With `upsert=true`, a missing `currency` or `targetLocation` is then taken from the settings of the assigned site. Returns `400` when `siteCode` differs from the assigned site, and the session context is neither created nor updated. |
| [Partially updating own session context](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/session-context/api-reference/own-session-management#patch-session-context-tenant-me-context) | Returns `400` when the request body contains a `siteCode` that differs from the assigned site of the session customer. The session context is not updated. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-08" tags="improvement" %}

## Customer Segment Service - support for site-scoped customer accounts

##### Overview

Customer segments now accept only customers that belong to the segment's site. A customer has an assigned site when the customer's `siteCode` is set. Customers created while the tenant's `customerAccountScope` is set to `SITE` have an assigned site. Customers without an assigned site, and segments without a site, are not restricted.

For how a customer gets an assigned site, see [How to manage site-scoped customer accounts](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/companies-and-customers/customer-management/customer-management-tutorial#how-to-manage-site-scoped-customer-accounts).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Upserting a customer segment](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/segments#put-customer-segment-tenant-segments-segmentid) | Returns `400` when the request changes the `siteCode` of an existing segment and an assigned customer has an assigned site other than the new site, or the assigned customers cannot be retrieved from the Customer Service. |
| [Patching a customer segment](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/segments#patch-customer-segment-tenant-segments-segmentid) | Returns `400` when the request changes the `siteCode` of the segment and an assigned customer has an assigned site other than the new site, or the assigned customers cannot be retrieved from the Customer Service. |
| [Upserting customer segments in bulk](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/segments#put-customer-segment-tenant-segments-bulk) | Returns `400` in the multi-status response for an item that changes the `siteCode` of an existing segment when an assigned customer has an assigned site other than the new site. The other items are processed. |
| [[B2C] Updating a customer assignment for a customer segment](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/customers-assignments#put-customer-segment-tenant-segments-segmentid-customers-customerid) | Returns `400` when the segment has a `siteCode` and the customer has an assigned site that differs from it. |
| [[B2B] Updating a customer assignment for a customer segment](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/customers-assignments#put-customer-segment-tenant-segments-segmentid-customers-customerid-legalentityid) | Returns `400` when the segment has a `siteCode` and the customer has an assigned site that differs from it. |
| [Updating customer assignments for a customer segment in bulk](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/customers-assignments#put-customer-segment-tenant-segments-segmentid-customers-bulk) | Returns `400` in the multi-status response for a customer whose assigned site differs from the `siteCode` of the segment. The other items are processed. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-07" tags="new-feature" %}

## Customer Segment Service - product exclusion from a segment

##### Overview

Item assignments now store `mode` as `INCLUDE` or `EXCLUDE`. A product assigned with `EXCLUDE` does not match that segment, even when a category of the same segment contains the product. Omitting `mode` stores `INCLUDE`. The `customer-segment.item-assignment-created` and `customer-segment.item-assignment-updated` webhook events include `mode`.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Updating an item assignment](https://developer.emporix.io/api-references/api-guides/companies-and-customers/customer-segments/api-reference/items-assignments#put-customer-segment-tenant-segments-segmentid-items-type-itemid) | Accepts an optional `mode`. Stores `INCLUDE` when `mode` or the request body is omitted. Stores `EXCLUDE` for products only. Rejects a category assignment with `EXCLUDE`, and rejects an unsupported `mode` value. |
| [Updating item assignments to a customer segment in bulk](https://developer.emporix.io/api-references/api-guides/companies-and-customers/customer-segments/api-reference/items-assignments#put-customer-segment-tenant-segments-segmentid-items-type-bulk) | Accepts `mode` on each item with the same rules as a single update. Returns HTTP 207 with a per-item 400 status for a category item with `EXCLUDE`, and still processes the other items. Rejects the whole request when `mode` is unsupported. |
| [Retrieving all item assignments for a customer segment](https://developer.emporix.io/api-references/api-guides/companies-and-customers/customer-segments/api-reference/items-assignments#get-customer-segment-tenant-segments-segmentid-items) | Returns `mode` on each assignment. Filters stored values with `q`, for example `q=mode:EXCLUDE`. |
| [Retrieving all item assignments for a customer segment](https://developer.emporix.io/api-references/api-guides/companies-and-customers/customer-segments/api-reference/items-assignments#post-customer-segment-tenant-segments-segmentid-items-search) | Returns `mode` on each assignment. Filters stored values with `q` in the request body, for example `{"q":"mode:EXCLUDE"}`. |
| [Retrieving an item assignment](https://developer.emporix.io/api-references/api-guides/companies-and-customers/customer-segments/api-reference/items-assignments#get-customer-segment-tenant-segments-segmentid-items-type-itemid) | Returns `mode` on the assignment. |
| [Retrieving all item assignments for all customer segments](https://developer.emporix.io/api-references/api-guides/companies-and-customers/customer-segments/api-reference/items-assignments#get-customer-segment-tenant-segments-items) | Returns `mode` on each assignment. Filters stored values with `q`, for example `q=mode:EXCLUDE`. |
| [Checking which items belong to a segment](https://developer.emporix.io/api-references/api-guides/companies-and-customers/customer-segments/api-reference/segments#post-customer-segment-tenant-segments-match) | Omits a product that a segment excludes, including when a category of that segment contains the product. Still returns the product when another requested segment includes it. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-04" tags="improvement" %}

## Indexing Service - choice of products kept in search indexes

##### Overview

The new `indexing_indexedProducts` tenant configuration decides on which sites the Indexing Service checks a product before indexing it. On a checked site, a product that is unpublished, has no price, or is unavailable is left out. The configuration applies to every index provider, to webhooks, and to RAG indexing for AI agents. The value is a plain string:

* `ALL` – no site is checked.
* `DEFAULT_SITE` – every site except the tenant's default site is checked. The default site is the site marked as default in the site settings, or `main` when no site is marked.
* `VISIBLE` – every site is checked.

When the configuration is not set, BatteryIncluded uses `ALL`, and Algolia and RAG indexing use `DEFAULT_SITE`. Webhooks follow the default of your index provider, or use `DEFAULT_SITE` when your tenant has no index provider.

This changes indexing for existing tenants in the following ways:

* BatteryIncluded no longer leaves out any site for an unpublished, unpriced, or unavailable product. To leave such sites out, set `DEFAULT_SITE` or `VISIBLE`.
* For Algolia, RAG indexing, and webhooks without BatteryIncluded, the default site is now the site that isn't checked. Before this change, it was the site with the `main` code. If your default site is `main`, nothing changes. Otherwise:
  * The default site now keeps unpublished, unpriced, and unavailable products. For an unpublished product, webhooks send `index-item.updated` with `published` set to `false` for that site, instead of `index-item.deleted`.
  * The `main` site is now checked and keeps only the products that pass. Webhooks send `index-item.deleted` for it.
  * To check the default site again, set `VISIBLE`. No value restores the previous behavior.

A new value takes effect within about 10 minutes and applies to each product on its next update or reindex. You can also change it in Management Dashboard, in **Settings** -> **System Preferences** -> **Products kept in search indexes**. For how to set it with the API, see [How to choose which products are indexed on each site](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/configuration/indexing-service/indexing#how-to-choose-which-products-are-indexed-on-each-site).

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-12-04" tags="new-feature" %}

## Quote Service - quotes without prices and addresses, and negotiation by employees

##### Overview

An employee can now start a quote before all of its prices and addresses are known, and complete the quote step by step.

A quote item can be created without a price. It has the `MISSING` price status in the response, and the quote has `incompletePricing` set to `true`. The totals of the quote then include only the items with a price. When `legalEntityId` is set, a quote can also be created without `billingAddressId` and `shippingAddressId`. Send both or neither. A quote without addresses is calculated as net only, without tax and gross values.

A quote cannot be set to `OPEN` or `ACCEPTED` while it is incomplete. The request fails with the `400` status code and a new `errorCode` field in the response body: `QUOTE_ITEMS_WITHOUT_PRICE`, `QUOTE_ADDRESS_MISSING`, or `QUOTE_ITEMS_WITHOUT_TAX_CLASS`. To share an incomplete quote with the customer, an employee can move it to `IN_PROGRESS` and send it with the new [Sending a quote to the customer](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes-quoteid-send) endpoint.

An employee can now change the status from `CREATING` or `OPEN` to `IN_PROGRESS` to start a negotiation round. The quote reason is optional for this change.

The new `quote.quote_manage_external_prices` scope allows managing prices of the `EXTERNAL` type on quotes. The existing `cart.cart_manage_external_prices` scope still works.

The changes are backward compatible. Quotes and API clients that always send prices and addresses are not affected.

For details, see [Items without a price](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/quotes/quote/quote#items-without-a-price).

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Sending a quote to the customer](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes-quoteid-send) | Sends a quote in the `IN_PROGRESS` status to the customer in the notification email, with the quote PDF attached. The quote does not change and can be incomplete. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes) | Accepts items without a price, and accepts a quote with `legalEntityId` but without `billingAddressId` and `shippingAddressId`. A price without `priceId` must have the `EXTERNAL` type and `totalNetValue`. Its `tax` object is optional. Prices of the `EXTERNAL` type require the `quote.quote_manage_external_prices` or the `cart.cart_manage_external_prices` scope. |
| [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) | Lets an employee change the status from `CREATING` or `OPEN` to `IN_PROGRESS` with an optional reason. Rejects changing an incomplete quote to `OPEN` or `ACCEPTED` and returns an `errorCode`. Use the `replace` operation on `/items/{itemId}` to add the first price to an item. The `/items/{itemId}/price` path changes only `totalNetValue` of an existing price. Linking a legal entity without locations clears the addresses of the quote. |
| [Retrieving quotes](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#get-quote-tenant-quotes) | Returns `incompletePricing` for the quote and `priceStatus` for each item. The `price` of an item and the `billingAddress` and `shippingAddress` of the quote are absent when they are not set. |
| [Retrieving a single quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#get-quote-tenant-quotes-quoteid) | Returns `incompletePricing` for the quote and `priceStatus` for each item. The `price` of an item and the `billingAddress` and `shippingAddress` of the quote are absent when they are not set. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-03" tags="improvement" %}

## Import Service - chosen records path for HTTP and XML streams

##### Overview

The Import Tool reads records from the path you choose for each stream. An HTTP stream's `sourceDataset` holds either `recordsPath`, the dotted path to the list whose entries are the records, or `recordsAtRoot: true` when the response itself is the list. An XML file stream holds its `recordsPath`. An enabled stream created or edited in the Import Tool always has this choice. An HTTP stream with neither property splits a response that is a list into one record per entry and reads any other response as one record, and an XML stream without a path detects the element from each file.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving all streams of a configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) | Returns `recordsAtRoot` in the `sourceDataset` of an HTTP stream whose records are the response itself. |
| [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) | Returns `recordsAtRoot` in the `sourceDataset` of an HTTP stream whose records are the response itself. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-12-03" tags="new-feature" %}

## Catalog, Brand, Label, and Schema Services - mixin support for catalogs, brands, and labels

##### Overview

Catalogs, brands, and labels now support mixins, consistent with other Emporix entities. You provide the custom attribute values in `mixins` and the links to their mixin schemas in `metadata.mixins`. The Schema Service supports the new `CATALOG`, `BRAND`, and `LABEL` schema types, and the `catalog.created` and `catalog.updated` webhook events include the catalog mixins.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a catalog](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/catalog/api-reference/catalog-management#post-catalog-tenant-catalogs) | Request accepts `mixins` and `metadata.mixins`. |
| [Upserting a catalog](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/catalog/api-reference/catalog-management#put-catalog-tenant-catalogs-catalogid) | Request accepts `mixins` and `metadata.mixins`. |
| [Partially updating a catalog](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/catalog/api-reference/catalog-management#patch-catalog-tenant-catalogs-catalogid) | Request accepts `mixins` and `metadata.mixins`. |
| [Retrieving the filtered and sorted list of catalogs](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/catalog/api-reference/catalog-management#get-catalog-tenant-catalogs) | Response includes `mixins` and `metadata.mixins`. |
| [Retrieving all catalogs for category](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/catalog/api-reference/catalog-management#get-catalog-tenant-catalogs-categories-categoryid) | Response includes `mixins` and `metadata.mixins`. |
| [Retrieving a catalog by id](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/catalog/api-reference/catalog-management#get-catalog-tenant-catalogs-catalogid) | Response includes `mixins` and `metadata.mixins`. |
| [Adding a new brand](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/brand-service/api-reference/brands#post-brand-brands) | Request accepts `mixins` and `metadata.mixins`. |
| [Updating a brand](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/brand-service/api-reference/brands#put-brand-brands-brandid) | Request accepts `mixins` and `metadata.mixins`. |
| [Partially updating a brand](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/brand-service/api-reference/brands#patch-brand-brands-brandid) | Request accepts `mixins` and `metadata.mixins`. |
| [Retrieving all brands](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/brand-service/api-reference/brands#get-brand-brands) | Response includes `mixins` and `metadata.mixins`. |
| [Retrieving a brand](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/brand-service/api-reference/brands#get-brand-brands-brandid) | Response includes `mixins` and `metadata.mixins`. |
| [Creating a label](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/label-service/api-reference/label#post-labels) | Request accepts `mixins` and `metadata.mixins`. |
| [Updating a label](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/label-service/api-reference/label#put-labels-labelid) | Request accepts `mixins` and `metadata.mixins`. |
| [Partially updating a label](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/label-service/api-reference/label#patch-labels-labelid) | Request accepts `mixins` and `metadata.mixins`. |
| [Retrieving labels](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/label-service/api-reference/label#get-labels) | Response includes `mixins` and `metadata.mixins`. |
| [Retrieving a label](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/label-service/api-reference/label#get-labels-labelid) | Response includes `mixins` and `metadata.mixins`. |
| [Retrieving all schemas](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas) | `CATALOG`, `BRAND`, and `LABEL` added to schema types. |
| [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) | `CATALOG`, `BRAND`, and `LABEL` added to schema types. |
| [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id) | `CATALOG`, `BRAND`, and `LABEL` added to schema types. |
| [Updating types of a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/type#put-schema-tenant-schemas-id-types) | `CATALOG`, `BRAND`, and `LABEL` added to schema types. |
| [Creating a custom schema type](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-schema-type#post-schema-tenant-custom-entities) | `CATALOG`, `BRAND`, and `LABEL` reserved as type IDs. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-02" tags="deprecated" %}

## Approval Service - removal of deprecated fields

##### Overview

All previously deprecated price and item fields are now removed from the approval response (see [Approval Service - deprecated fields](https://developer.emporix.io/changelog/2026/readme#approval-service-deprecated-fields)). Read the prices from `netValue`, `grossValue`, and `taxValue`, and identify an item by `itemId`. Requests are not affected.

##### Removed fields

| Endpoint | Description |
| --- | --- |
| [Retrieving a list of approvals](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#get-approval-tenant-approvals) | The `resource.totalPrice.amount` and `resource.subTotalPrice.amount` fields are removed. Use `netValue`, `grossValue`, and `taxValue` instead. The `resource.items[].itemYrn` field is removed. Use `itemId` instead. The `resource.items[].itemPrice.amount` field is removed. Use `calculatedPrice` and `unitPrice` instead. |
| [Retrieving a single approval](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#get-approval-tenant-approvals-approvalid) | The `resource.totalPrice.amount` and `resource.subTotalPrice.amount` fields are removed. Use `netValue`, `grossValue`, and `taxValue` instead. The `resource.items[].itemYrn` field is removed. Use `itemId` instead. The `resource.items[].itemPrice.amount` field is removed. Use `calculatedPrice` and `unitPrice` instead. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-02" tags="deprecated" %}

## Indexing Service and AI RAG Indexer Service - removal of deprecated endpoints and fields

##### Overview

The reindexing endpoints of the Indexing Service and the AI RAG Indexer Service, and the `name` and `description` fields of the AI RAG Indexer filter metadata, are now removed. They were deprecated with the announced removal date **2026-12-01** (see [Indexing Service - deprecated endpoint](https://developer.emporix.io/changelog/2026/readme#indexing-service-deprecated-endpoint), [AI Rag Indexer Service - deprecated endpoint](https://developer.emporix.io/changelog/2026/readme#ai-rag-indexer-service-deprecated-endpoint), and [AI Rag Indexer - `name` and `description` fields from `/filter-metadata` endpoint deprecated](https://developer.emporix.io/changelog/2026/readme#ai-rag-indexer-name-and-description-fields-from-filter-metadata-endpoint-deprecated)).

To reindex products, customers, legal entities, or any other entity type, including for RAG, use the [Creating a reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) endpoint. For products that you want to reindex for RAG, set `rag` to `true` in the request body.

##### Removed endpoints & fields

| Endpoint | Description |
| --- | --- |
| Reindexing (Indexing Service) | Endpoint removed. The `POST /indexing/{tenant}/reindex` operation is no longer available. Use [Creating a reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) instead. |
| Reindexing the entities of given type (AI RAG Indexer Service) | Endpoint removed. The `POST /ai-rag-indexer/{tenant}/{type}/reindex` operation is no longer available. Use [Creating a reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) instead. |
| [Listing fields for vector search filtering](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/metadata#get-ai-rag-indexer-tenant-type-filter-metadata) | The `name` and `description` fields are removed from the response. Each field is now described by `key`, `type`, and, for fields inside a list of objects, `parent`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-12-01" tags="deprecated" %}

## Availability Service - removal of deprecated endpoints

##### Overview

The previously deprecated endpoints for managing locations are now removed (see [Availability Service - deprecated endpoints](https://developer.emporix.io/changelog/2026/readme#availability-service-deprecated-endpoints)). No substitute endpoints exist because the related functionality was sunset. The other [Availability Service](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/orders/availability) endpoints, including the deprecated endpoints that accept `site` as a query parameter, are not affected.

##### Removed endpoints

| Endpoint | Description |
| --- | --- |
| Retrieving all locations for a site | Endpoint removed. The `GET /availability/{tenant}/locations/{site}` operation is no longer available. |
| Adding a new location to a site | Endpoint removed. The `POST /availability/{tenant}/locations/{site}` operation is no longer available. |
| Updating locations | Endpoint removed. The `PUT /availability/{tenant}/locations/{site}` operation is no longer available. |
| Deleting a location | Endpoint removed. The `DELETE /availability/{tenant}/locations/{location}` operation is no longer available. |
| Retrieving product locations | Endpoint removed. The `POST /availability/{tenant}/search/locations` operation is no longer available. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-30" tags="improvement" %}

## Cloud Functions - form posts, redirects, and page policy

##### Overview

The endpoints that invoke hosted cloud functions now pass form posts, redirects, and the function's own page policy between the caller and the function. The request and response formats of these endpoints have not changed.

A call forwards any request body to the function byte for byte, with its original `Content-Type`. This includes `application/x-www-form-urlencoded` and `multipart/form-data` with its boundary, so a browser or an external system that you cannot change can post an HTML form to a function.

A redirect from the function (`301`, `302`, `303`, `307`, or `308`) reaches the caller with its `Location` header, cookies, and body.

By default, every response still carries `X-Frame-Options: SAMEORIGIN` and a `Content-Security-Policy` that limits framing and form targets. A function can replace these defaults. When it sends its own `Content-Security-Policy`, `X-Frame-Options`, or both, the caller receives only the headers that the function sent, and both defaults are removed. This applies to the function's redirects and error responses too. The function's `Content-Security-Policy` replaces the whole default policy, so it must include every directive that the page needs. If the policy allows it, a page that the function returns can be shown in a frame on another site or post a form to an `http` address.

The platform also returns its own errors when a request does not reach the function: `404` when the function does not exist or was never deployed, `413` when the request body is larger than 10 MB, `502` when the function cannot be reached, and `504` when it does not respond within 300 seconds.

For the request and response rules and examples, see [Invoking cloud functions](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/extensibility-cases/extension-hosting#invoking-cloud-functions). For the page policy, see [Framing and form targets](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/extensibility-cases/extension-hosting#framing-and-form-targets). For the platform's own errors, see [Errors](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/extensibility-cases/extension-hosting#errors).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Invoking a private cloud function](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/extensibility-cases/extension-hosting#private-path) | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` `/cloud-functions/{tenant}/functions/{functionId}` and `/cloud-functions/{tenant}/functions/{functionId}/{path}`. Invokes a private cloud function with an Emporix token. Forwards any request body unchanged, returns the function's redirects without following them, and returns the function's own `Content-Security-Policy` and `X-Frame-Options` instead of the defaults. |
| [Invoking a public cloud function](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/extensibility-cases/extension-hosting#public-path) | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` `/public-cloud-functions/{tenant}/functions/{functionId}` and `/public-cloud-functions/{tenant}/functions/{functionId}/{path}`. Invokes a publicly available cloud function without an Emporix token. Same changes as the private path. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-26" tags="new-feature" %}

## Indexing Service - variant group ID for dynamic variants in BatteryIncluded

##### Overview

BatteryIncluded product documents of `DYNAMIC_VARIANT` products now contain `_product.variantGroupId`, the ID of the family root. A root product gets its own ID, and each variant gets the last ID of its `parentVariantPath`, which is the root. A storefront can group search hits by `_product.variantGroupId` to show one hit per dynamic variant family, with the root in the same group as its variants. A variant without a `parentVariantPath` gets no `variantGroupId` until its variant tree is recalculated in the Product Service. Other product types are not changed, and `_product.parentVariantId` still holds the immediate parent.

Existing documents get the field with their next product update. To add it to all products at once, run a product reindex.

For the rules and an example, see [Dynamic variant families](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/system-management/search/batteryincluded/indexed-document#dynamic-variant-families).

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-24" tags="new-feature" %}

## Import Service - XML files in the File source

##### Overview

A file-based stream can now import XML files as well as CSV files. The format comes from the stream's File connection. An XML stream cuts each file into records by the element in `sourceDataset.recordsPath`, either a dotted path below the root element (for example `CD` or `channel.item`) or an absolute path that starts with `/` (for example `/Document` for one record per document). When a stream is created in the Import Tool, the records path detected from the connection's sample file is stored on the stream. `sourceDataset.repeatingElements` lists elements that are always read as a list, named with `[]`, even in a record that contains only one of them.

Each record's fields follow the XML convention of the HTTP source: attributes and child elements become fields, an element's text next to attributes is named `_text`, and repeated elements are named `name[]`. A records path that matches nothing in a file where another element repeats, or a file that is not well-formed, fails the stream with the error code `CONFIGURATION`. A record without a key value fails with `NO_KEY`, and a record with more elements and attributes than `maxColumns` allows fails alone with `REJECTED_BY_SOURCE`.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Uploading a file for a stream to import](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#post-importtool-tenant-streams-streamid-files) | Accepts an XML file, also compressed as `.gz` or `.zip`, for a stream whose connection reads XML. |
| [Retrieving all streams of a configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) | Returns `recordsPath` and `repeatingElements` in the `sourceDataset` of an XML file stream. |
| [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) | Returns `recordsPath` and `repeatingElements` in the `sourceDataset` of an XML file stream. |
| [Retrieving run errors](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-errors) | Returns `CONFIGURATION` for an XML file that is not well-formed or a records path that matches nothing, and `REJECTED_BY_SOURCE` for an XML record with too many elements and attributes. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-24" tags="major-change" %}

## Audit Logs (Changelog) Service - cursor pagination and 7-day default window

##### Overview

The Audit Logs (Changelog) Service now supports cursor pagination for retrieving logs. Use cursor mode to page through many entries without counting them, for example in a nightly sync or for the audit logs of a large tenant. Offset pagination with `page` and `size` stays the default mode and returns the same body as before. The default time window is now 7 days in both modes.

The following rules apply in cursor mode:

* The `pagination=cursor` query parameter turns on cursor mode.
* The response body contains only `items`, with no totals.
* Entries are ordered newest first.
* When an older or a newer page exists, the response contains its opaque cursor in the `x-next-cursor` or the `x-prev-cursor` header. To retrieve that page, send the cursor unchanged in the `next` or the `prev` query parameter, respectively.
* Every request with a cursor must have the same `q` and `size` as the first request. Otherwise, the request fails with `400`.
* A cursor pages inside the time window fixed by the first page. If `q` has no `occurredAt` upper bound, entries that occurred after the first request do not appear on later pages. To include them, request a new first page.

{% hint style="warning" %}
When `q` has no `occurredAt` lower bound outside an `OR` condition, the API now applies a default window of the last 7 days instead of 30 days. This change affects offset mode and cursor mode, so such requests return only the entries of the last 7 days. An `occurredAt` lower bound that appears only inside an `OR` condition does not stop the default window. To keep a longer window, add an explicit `occurredAt` range to `q` outside an `OR` condition.
{% endhint %}

{% hint style="info" %}
For the steps and examples, see [How to page with cursors](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/utilities/audit-logs-changelog/audit-logs-changelog#how-to-page-with-cursors).
{% endhint %}

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving logs](https://developer.emporix.io/api-documentation/api-guides/utilities/audit-logs-changelog/api-reference/changelogs#get-changelog-tenant-changelogs) | Accepts the new `pagination`, `next`, and `prev` query parameters. In cursor mode, returns only `items` in the body and the cursors in the `x-next-cursor` and `x-prev-cursor` response headers. Applies a default window of the last 7 days instead of 30 days when `q` has no `occurredAt` lower bound outside an `OR` condition. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-23" tags="new-feature" %}

## Media Service - bulk asset changes

##### Overview

The Media Service can now create, partially update, and delete up to 200 assets in one call. For a valid request, the call returns one result for each item.

{% hint style="info" %}
For the details, see [How to create, update, and delete assets in bulk](https://developer.emporix.io/api-documentation/api-guides/media/media/media#how-to-create-update-and-delete-assets-in-bulk).
{% endhint %}

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Creating assets in bulk](https://developer.emporix.io/api-references/api-guides/media/media/api-reference/assets#post-media-tenant-assets-bulk) | Creates up to 200 assets in one call and returns one result for each item. |
| [Partially updating assets in bulk](https://developer.emporix.io/api-references/api-guides/media/media/api-reference/assets#patch-media-tenant-assets-bulk) | Updates up to 200 stored assets in one call and returns one result for each item. |
| [Deleting assets in bulk](https://developer.emporix.io/api-references/api-guides/media/media/api-reference/assets#delete-media-tenant-assets-bulk) | Deletes up to 200 assets in one call and returns one result for each item. An asset that is already absent returns `204`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-23" tags="new-feature" %}

## Availability Service - bulk availability updates

##### Overview

Availability Service can now update only the fields you send on one stored availability, or on up to 200 stored availabilities in one call. The call does not create an availability that is missing.

{% hint style="info" %}
For the details, see [How to partially update product availabilities](https://developer.emporix.io/api-documentation/api-guides/orders/availability/availability#partially-update-product-availabilities).
{% endhint %}

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Partially updating availability information of a product](https://developer.emporix.io/api-references/api-guides/orders/availability/api-reference/availabilities#patch-availability-tenant-availability-productid-site) | Updates the named fields on one stored availability and returns `204`. A missing availability returns `404` and is not created. |
| [Partially updating multiple availabilities](https://developer.emporix.io/api-references/api-guides/orders/availability/api-reference/availabilities#patch-availability-tenant-availability-bulk) | Updates up to 200 stored availabilities in one call and returns one result for each item. A missing availability returns `404` and is not created. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-23" tags="new-feature" %}

## Category Service - bulk category and assignment changes

##### Overview

Category Service can now create categories, partially update categories, and delete category assignments by reference in batches of up to 200. Each call returns one result for each item.

{% hint style="info" %}
For the details, see [How to create, update, and delete categories in bulk](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/category#how-to-create-update-and-delete-categories-in-bulk).
{% endhint %}

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Creating categories in bulk](https://developer.emporix.io/api-references/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#post-category-tenant-categories-bulk) | Creates up to 200 categories in one call and returns one result for each item. |
| [Partially updating categories in bulk](https://developer.emporix.io/api-references/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#patch-category-tenant-categories-bulk) | Updates only the sent fields on each existing category and does not create a category that is missing. |
| [Deleting category assignments by reference in bulk](https://developer.emporix.io/api-references/api-guides/catalogs-and-categories/category-tree/api-reference/category-assignment-resources#delete-category-tenant-categories-categoryid-assignments-references-bulk) | Deletes up to 200 assignments of one category by reference id and leaves the same reference on another category in place. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-23" tags="new-feature" %}

## Product Service - bulk product updates

##### Overview

Product Service can now partially update up to 200 existing products in one request. The call changes only the fields you send and does not create a product that is missing.

{% hint style="info" %}
For the details, see [How to partially update multiple products in one operation](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/product#how-to-partially-update-multiple-products-in-one-operation).
{% endhint %}

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Partially updating products in bulk](https://developer.emporix.io/api-references/api-guides/products-labels-and-brands/product-service/api-reference/products#patch-product-tenant-products-bulk) | Updates only the sent fields on each existing product and does not create a product that is missing. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-20" tags="improvement" %}

## AI Service - new attachment types for agent chat

##### Overview

Agents can now process JSON, XML, HTML, and XLSX attachments, in addition to JPG, PNG, PDF, CSV, and TXT files. For security reasons, the agent refuses XML that declares a document type definition (DTD) or entities, also inside XLSX files. Legacy Excel files (`.xls`) stay unsupported.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Uploading attachment](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-agentid-attachments) | Accepts JSON, XML, HTML, and XLSX files. Ignores content type parameters, such as `charset=utf-8`. Lists the supported file extensions in the `400` error message. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-20" tags="new-feature" %}

## Webhook Service - failing targets, failed messages, and restart jobs

##### Overview

The Webhook Service now switches off a delivery target that keeps failing and stores its events instead of retrying them indefinitely. The following behavior applies:

* The service marks a target as `FAILING` while its deliveries fail, and keeps sending events to it. By default, when a target fails 100 times in a row, the service stops calling it and switches off its owner: the `eventsConfiguration` entry for an entry target, or the whole configuration for the global HTTP target or a Svix target. The owner returns `active: false` and a `suspendedAt` date. To use a different limit, set the `webhookFailureThreshold` key in the Configuration Service to an integer from 10 to 1000.
* Events for a switched-off target are stored as failed messages for 14 days on production and 1 day on preprod. You can list them, resend a single message, restart a selection of messages, and delete them through the new failed messages endpoints. A restart runs as a job that you can follow through the new jobs endpoints.
* To switch a target back on, set the `active` field of its configuration or entry to `true`. This removes `suspendedAt` and resets the target's delivery status.
* When a target is switched off, the tenant receives an email with a link to the failed messages in the Management Dashboard. The email goes to the addresses in the `webhookNotificationEmails` Configuration Service key, or to the tenant's default contact when the key is empty. The service sends at most one email per target every 24 hours.

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving failed messages](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/failed-messages#get-webhook-tenant-failed-messages) | Lists the stored failed messages, with filters, search, sorting, field selection, and paging by page number (`pageNumber`, `pageSize`) or by cursor (`next`, `prev`). |
| [Retrieving a failed message](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/failed-messages#get-webhook-tenant-failed-messages-failedmessageid) | Returns a single failed message, including its payload. |
| [Resending a failed message](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/failed-messages#post-webhook-tenant-failed-messages-failedmessageid-resend) | Queues a single failed message for delivery again and removes it from the stored messages. |
| [Restarting failed messages](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/failed-messages#post-webhook-tenant-failed-messages-restart) | Starts a job that queues the selected failed messages for delivery again. |
| [Deleting a failed message](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/failed-messages#delete-webhook-tenant-failed-messages-failedmessageid) | Deletes a single failed message. |
| [Deleting failed messages](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/failed-messages#post-webhook-tenant-failed-messages-delete) | Deletes all failed messages that match the selection. |
| [Retrieving jobs](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/jobs#get-webhook-tenant-jobs) | Lists the tenant's jobs, newest first. |
| [Retrieving a job](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/jobs#get-webhook-tenant-jobs-jobid) | Returns a single job and its progress. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving a list of webhook configs](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/config#get-webhook-tenant-config) | Returns `suspendedAt` for a switched-off configuration or entry. With `expand=deliveryStatus`, also returns the `deliveryStatus` of every target. |
| [Retrieving a webhook config](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/config#get-webhook-tenant-config-code) | Returns `suspendedAt` for a switched-off configuration or entry. With `expand=deliveryStatus`, also returns the `deliveryStatus` of every target. |
| [Updating a single webhook config](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/config#put-webhook-tenant-config-code) | Setting `active` to `true` on a switched-off configuration or entry switches it back on and resets the delivery status of its targets. |
| [Partially updating a webhook config](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/config#patch-webhook-tenant-config-code) | Setting `active` to `true` on a switched-off configuration or entry switches it back on and resets the delivery status of its targets. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-18" tags="new-feature" %}

## AI Service - mixins on agents and MCP servers

##### Overview

Agents and MCP servers now support mixins, consistent with other Emporix entities. Mixin values are provided through `mixins` and the JSON Schema URLs through `metadata.mixins`. Schemas are hosted and referenced manually.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving agent by ID](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid) | Response includes `mixins` and `metadata.mixins`. |
| [Upserting agent](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | Request accepts and persists `mixins` and `metadata.mixins`; retrieve the agent to read them. |
| [Partially updating agent](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | Request accepts `mixins` and `metadata.mixins`. |
| [Retrieving MCP server by ID](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#get-ai-service-tenant-agentic-mcp-servers-mcpserverid) | Response includes `mixins` and `metadata.mixins`. |
| [Upserting MCP server](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#put-ai-service-tenant-agentic-mcp-servers-mcpserverid) | Request and response include `mixins` and `metadata.mixins`. |
| [Partially updating MCP server](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#patch-ai-service-tenant-agentic-mcp-servers-mcpserverid) | Request accepts `mixins` and `metadata.mixins`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-16" tags="improvement" %}

## AI Service - generated files on agent chat

##### Overview

Starting agent chat can return a generated image or file in `artifacts` property.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Starting agent chat](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat) | Returns `artifacts` for a generated image or file with status `ready` or `failed`. |
| [Starting agent chat stream](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) | Documents the `artifact` event. `pending` applies to an image that is still generating. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-16" tags="new-feature, major-change" %}

## Indexing and Schema Services - site-aware mixin strategy for BatteryIncluded

##### Overview

You can now choose where BatteryIncluded product indexing writes site-aware mixins. The `BATTERY_INCLUDED` configuration accepts an optional `siteAwareMixinsStrategy` field with the values `FAN_OUT` and `INHERITANCE`:

* `FAN_OUT` (default) – every site that contributes to the merged document, and every other site with an `_product_siteAware` entry, receives the mixin in `_product_siteAware.<site>`. A site with an overlay receives the base value merged with its overlay, and a site without one receives the base value. Site-aware mixins do not appear in `_product.mixins` or `_product_i18n.<language>.mixins`.
* `INHERITANCE` – the base mixin stays in `_product.mixins` and `_product_i18n.<language>.mixins`. Only sites with a `{mixin}__{site}` overlay receive the merged mixin under `_product_siteAware.<site>`.

A mixin is now site-aware when the product has an overlay for it, or when the schema version that the product references in `metadata.mixins` has `siteAware: true`. Schema Service writes the root `siteAware` value into the schema file it generates for each new schema version. Schema files generated before this change do not contain it, so those schema versions count as not site-aware. To apply the flag of an existing schema, update the schema to generate a new version, and point the products' `metadata.mixins` entry to the URL of that version.

{% hint style="warning" %}
Tenants whose `BATTERY_INCLUDED` configuration has no `siteAwareMixinsStrategy` use `FAN_OUT`. Under `FAN_OUT`, site-aware mixins are written only under `_product_siteAware`. Every site that contributes to the merged document receives the merged value, and so does every other site with an `_product_siteAware` entry. A site without an overlay receives the base value. Site-aware mixins do not appear in `_product.mixins` or `_product_i18n.<language>.mixins`.

Search integrations that read these mixins from `_product` must read them from `_product_siteAware`, or switch the tenant to `INHERITANCE`, which keeps base values in `_product`.
{% endhint %}

{% hint style="info" %}
For the strategies and the steps, see [Site-aware mixins](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/system-management/search/batteryincluded/mixins#site-aware-mixins).
{% endhint %}

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#post-indexing-tenant-configurations) | Accepts the optional `siteAwareMixinsStrategy` field for `BATTERY_INCLUDED`. |
| [Updating configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#put-indexing-tenant-configurations-provider) | Accepts the optional `siteAwareMixinsStrategy` field for `BATTERY_INCLUDED`. A request without the field moves the tenant back to `FAN_OUT`. |
| [Getting all configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#get-indexing-tenant-configurations) | Returns `siteAwareMixinsStrategy` when it is set. A configuration without the field uses `FAN_OUT`. |
| [Getting configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#get-indexing-tenant-configurations-provider) | Returns `siteAwareMixinsStrategy` when it is set. A configuration without the field uses `FAN_OUT`. |
| [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) | Writes the schema's `siteAware` value at the root of the generated schema file. The request and response bodies do not change. |
| [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id) | Writes the `siteAware` value of the new version at the root of the generated schema file. The request and response bodies do not change. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-16" tags="new-feature" %}

## AI Service - agent chat artifacts and built-in file generator

##### Overview

Streaming agent chat can publish an image or a file the agent decided to include. The `artifact` event carries metadata only. The client downloads the private asset with the existing authenticated Media Service endpoint, which requires the `media.asset_read` scope. A failed artifact does not fail the text answer. The `artifact` event is in preview mode - some of the features may not be fully operational yet.

The new built-in file generator (native tool type `file`) lets an agent create downloadable text, Markdown, source code, CSV, JSON, YAML, XML, and PDF files, and generate images when the agent's model supports it. You do not create this tool. Add its reserved ID `file_generator` to the agent's `nativeTools`. The agent creates images and files only when the caller's token includes the `media.asset_manage` scope.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) | Sends the preview `artifact` event with `kind`, `filename`, `mime_type`, `size`, `status` (`pending`, `ready`, or `failed`), and optional `artifact_id`, `generation_id`, and `error_code`. |
| [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | Accepts the reserved `file_generator` ID in `nativeTools`. |
| [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | Accepts the reserved `file_generator` ID in `nativeTools`. |
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid) | With `expand=nativeTools`, returns the built-in file generator as a `file` native tool. |
| [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#put-ai-service-tenant-agentic-tools-toolid) | Rejects the reserved `file_generator` ID with `400`. |
| [Exporting agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/import-export#post-ai-service-tenant-agentic-agents-export) | Includes the built-in file generator when an exported agent uses it. |
| [Importing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/import-export#post-ai-service-tenant-agentic-agents-import) | Does not create the built-in file generator as a tool. Imported agents keep `file_generator` in `nativeTools`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-13" tags="improvement" %}

## AI Service - provenance on generative responses

##### Overview

Generative AI responses now include a provenance mixin. Integrations that display generated content to a person must use this mixin to disclose that the content is AI-generated.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Starting agent chat](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat) | Returns provenance details with a generated reply. |
| [Starting agent chat stream](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) | Returns provenance details in the `done` event after generated output. |
| [Retrieving available job](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/job#get-ai-service-tenant-jobs-jobid) | Returns stored provenance details for a successful agent-chat job. |
| [Listing available jobs](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/job#get-ai-service-tenant-jobs) | Returns stored provenance details for agent-chat jobs. |
| [Searching jobs](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/job#post-ai-service-tenant-jobs-search) | Returns stored provenance details for matching agent-chat jobs. |
| [Generating text for an object description](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/text-generation#post-ai-service-tenant-texts) | Returns provenance details with generated text. |
| [Generating AI Completions](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/ai-completions#post-ai-service-tenant-completions) | Returns provenance details with generated completions. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-12" tags="new-feature" %}

## Indexing Service - data dependencies of BatteryIncluded indexing

##### Overview

You can now choose which Emporix services BatteryIncluded product indexing calls for optional data. The `BATTERY_INCLUDED` configuration accepts an optional `enrichments` list with the values `AVAILABILITY`, `PRICE`, `CUSTOMER_SEGMENT`, and `FEE`. When the list is not set, the service uses `AVAILABILITY`, `PRICE`, and `CUSTOMER_SEGMENT`, so the Fee Service is no longer called by default and the BatteryIncluded document does not change. A missing price or missing availability no longer removes a site when `PRICE` or `AVAILABILITY` is not listed. The data of a value that is not listed is missing from the document and from `index-item.updated` webhook events.

For the values and the steps, see [Choosing the indexed data](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/system-management/search/batteryincluded/set-up-indexing#choosing-the-indexed-data).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#post-indexing-tenant-configurations) | Accepts the optional `enrichments` list for `BATTERY_INCLUDED`. |
| [Updating configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#put-indexing-tenant-configurations-provider) | Accepts the optional `enrichments` list for `BATTERY_INCLUDED`. A request without `enrichments` moves the tenant back to the default list. |
| [Getting all configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#get-indexing-tenant-configurations) | Returns the stored `enrichments` list. |
| [Getting configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#get-indexing-tenant-configurations-provider) | Returns the stored `enrichments` list. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-12" tags="new-feature" %}

## Import Service - product variants

##### Overview

A product stream can now import parent products and their variants. Two new settings in a product stream's `targetOptions` describe what the stream imports:

* `variantRole` – `NONE` (the default) for products without variants, `PARENT` for parent products, or `VARIANT` for variants of a parent
* `variantModel` – `DYNAMIC` (the default) for dynamic variants, which take no `templateId`, or `TEMPLATE` for variants of the product template in `templateId`

A `VARIANT` stream maps each record's parent to `parentCode` or `parentId`, and its variant attribute values to `variantAttributes.<attribute>`. When a stream of the same configuration imports the parents, the `VARIANT` stream lists it in `dependsOn`, so the parents are written first. With dynamic variants, a `VARIANT` stream can also take its parents from another `VARIANT` stream, which adds a level to the product hierarchy, up to four levels. `FAN_OUT` streams of the `VARIANT` stream write the variants' prices, stock, and images.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving all streams of a configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) | Returns `variantRole` and `variantModel` in a product stream's `targetOptions`. |
| [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) | Returns `variantRole` and `variantModel` in a product stream's `targetOptions`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-10" tags="major-change" %}

## Price Service - price list ranking in price matching

##### Overview

Price matching now gives the same rank to all price lists that match the customer: price lists for at least one of the customer's groups and price lists for the customer's legal entity or one of its parent legal entities. The number of matched customer groups no longer changes the rank. When these price lists are also assigned to the same countries and regions, the lowest of their prices is returned. Before, a customer group price list always won over a legal entity price list, and a price list that matched more of the customer's groups won over a price list that matched fewer, regardless of the price.

Legal entity price lists now also rank above price lists without customer groups or a legal entity, the same way customer group price lists already did. Before, a cheaper price list without customer groups or a legal entity could win over a legal entity price list. Check your legal entity price lists: customers who buy for these legal entities can now get a different price.

The ranking is described in [Influence of price lists on price matching](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/prices-and-taxes/price-service/price#influence-of-price-lists-on-price-matching).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Matching prices for specific attributes](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-matching#post-price-tenant-match-prices) | Gives customer group and legal entity price lists the same rank, regardless of how many customer groups they match. Returns the lowest price from the first rank that contains a price for the item. |
| [Matching prices for session context](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-matching#post-price-tenant-match-prices-by-context) | Ranks price lists the same way as the [Matching prices for specific attributes](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-matching#post-price-tenant-match-prices) endpoint. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-10" tags="minor-change" %}

## Import Service - reference corrections for running imports

##### Overview

The Import Service reference for running and monitoring imports now matches the service:

* A manual run is also refused with HTTP 400 when every stream it starts from reads uploaded files and none of them has a file to read. A stream with incremental files has nothing to read once every file in its queue has been imported. A snapshot stream with an imported file can still run with an empty queue, because it reads its latest file again. Streams whose mappings have never been published are not checked, and a configuration with a run in progress returns HTTP 409 instead.
* Error responses are documented with the body the service returns: `message`, `code`, `status`, `resourceId`, and `details` entries with `message` and `field`.
* A stream's `targetWriter` lists every writer, including products, categories, prices, availability, media, and category assignments, with the settings and write strategies each one supports. The `FAN_OUT` mode and its fields are documented.
* Run progress events, run and stream status values, error codes, the imported-data search, and the statistics filters are corrected.
* A `size` below 1 or a negative `page` returns HTTP 400 on the paged endpoints. A missing scope returns HTTP 403 with an error body that names the required scope. A configuration or run that does not exist returns HTTP 404 with the same error body, which names the identifier.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Triggering an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-configs-configid-runs) | Documents the "nothing to import" rule, the error body, and HTTP 409 while a data purge is in progress. |
| [Retrieving run history](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-configs-configid-runs) | Documents HTTP 400 for an out-of-range `page` or `size`. |
| [Retrieving a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) | Documents `RETRY` in `trigger`, `streamIds`, and the `CANCELLED` stream status. |
| [Retrieving run errors](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-errors) | Documents `payload`, the `stage` values, the `FAN_OUT_REMOVE` error code, and HTTP 400 for an out-of-range `page` or `size`. |
| [Streaming run progress](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-events) | Documents the fields of each event. A `run` event names the run in `runId` and is also sent before the run finishes. |
| [Cancelling a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-cancel) | An HTTP 409 response returns the cancellation result with `accepted` set to `false`. |
| [Retrying the failed records of a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-retry) | Lists the conditions that return HTTP 409. |
| [Retrieving all streams of a configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) | Streams are listed by `seq`. Documents the same stream fields as retrieving a stream. |
| [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) | Documents every `targetWriter`, the `FAN_OUT` mode, `fanOutPath`, `fanOutKey`, `targetOptions`, `seq`, and the `writeStrategy` values each writer can use. |
| [Retrieving the stream run order](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-stream-order) | A `FAN_OUT` stream runs after the parent whose records it reads. The streams' `seq` values break ties. |
| [Searching imported records](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/data#get-importtool-tenant-data-records) | `search` matches the start of the natural key or Emporix identifier, case-sensitively. `outcome` no longer lists `DELETED_TARGET`. Documents HTTP 400 for an out-of-range `page` or `size`. |
| [Searching a stream's imported records](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/data#get-importtool-tenant-data-streams-streamid-records) | Documents HTTP 400 for an out-of-range `page` or `size`. |
| [Retrieving import statistics](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/analytics#get-importtool-tenant-stats) | Documents the 366-day window limit, HTTP 404 for an unknown stream, and `summary.aborted`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-10" tags="major-change" %}

## Indexing Service - site-aware BatteryIncluded mixin paths

##### Overview

BatteryIncluded product documents now deep-merge site-aware mixin overlays for each site. Non-localized values use `_product_siteAware.<site>.mixins.<mixin>`, and localized values use `_product_siteAware.<site>.localeAware.<language>.mixins.<mixin>`.

The site-aware base and `{mixin}__{site}` overlay roots are no longer present under `_product.mixins` or `_product_i18n.<language>.mixins`. Consumers that read site-aware mixins from the old roots must switch to the new `_product_siteAware` paths. Commercial site fields, raw source mixin filtering, and non-site-aware mixin paths keep their existing behavior.

For details, see [Site-aware mixins](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/system-management/search/batteryincluded/mixins#site-aware-mixins). For migration guidance, see [Migrating from the legacy layout](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/system-management/search/batteryincluded/mixins#migrating-from-the-legacy-layout).

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-09" tags="new-feature" %}

## Indexing Service - BatteryIncluded API URL per tenant

##### Overview

You can now set the BatteryIncluded host for a tenant. The `BATTERY_INCLUDED` configuration accepts an optional `apiUrl` field. When it is set, the Indexing Service sends all of the tenant's BatteryIncluded requests to that host, including product updates, deletions, and reindex uploads. When it is not set, the service uses the default BatteryIncluded host. The service accepts only the `https` address of an allowed BatteryIncluded host and returns `400` for any other value, or for `apiUrl` in an `ALGOLIA` configuration. Change `apiUrl` when no product reindex is running.

For the steps, see [Using a different BatteryIncluded host](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/system-management/search/batteryincluded/set-up-indexing#using-a-different-batteryincluded-host).

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#post-indexing-tenant-configurations) | Accepts the optional `apiUrl` field for `BATTERY_INCLUDED` and validates the write key against that host. |
| [Updating configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#put-indexing-tenant-configurations-provider) | Accepts the optional `apiUrl` field for `BATTERY_INCLUDED`. A request without `apiUrl` moves the tenant back to the default BatteryIncluded host. |
| [Getting all configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#get-indexing-tenant-configurations) | Returns the stored `apiUrl` value. |
| [Getting configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#get-indexing-tenant-configurations-provider) | Returns the stored `apiUrl` value. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-09" tags="new-feature" %}

## Schema and Product Services - localized `OBJECT` mixins

##### Overview

Tenants with `languageSchemaVersion` set to `v2` can define localized `OBJECT` mixin attributes as language-keyed maps of nested objects. Array-of-localized `TEXT` and `OBJECT` fields now emit v2 language maps on mixin create and update instead of nested v1 arrays. A nullable localized `OBJECT` attribute allows both an outer `null` value and per-language `null` values.

On product and custom-instance reads, `Accept-Language` filters localized `OBJECT` maps and arrays of language maps to a single preferred language key, matching existing v2 `TEXT` map behavior.

Nested localization under a localized `OBJECT` remains forbidden. Nested localized `TEXT` or `OBJECT` under a plain `OBJECT` remains allowed. v1 tenants and v1 `[{language,value}]` arrays stay unchanged and are not filtered by `Accept-Language`.

{% hint style="warning" %}
When a v2 tenant updates a mixin that still uses nested v1 arrays for array-of-localized fields, Schema Service regenerates those fields as v2 maps. Stored nested v1 values then fail validation until you migrate them to language maps.
{% endhint %}

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) | Accepts localized `OBJECT` attributes when `languageSchemaVersion` is `v2`, and emits v2 language maps for array-of-localized `TEXT` and `OBJECT`. |
| [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id) | Applies the same localized `OBJECT` and v2 array-of-localized generation rules used when creating a schema. |
| [Providing a file](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas-file) | Round-trips localized `OBJECT` maps and array-item v2 `TEXT` `$ref`s on schema file import. |
| [Retrieving all custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances) | Filters localized `OBJECT` maps and arrays of language maps with `Accept-Language`. |
| [Retrieving a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances-id) | Filters localized `OBJECT` maps and arrays of language maps with `Accept-Language`. |
| [Searching for custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances-search) | Filters localized `OBJECT` maps and arrays of language maps with `Accept-Language`. |
| [Retrieving all products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products) | Filters localized `OBJECT` maps and arrays of language maps with `Accept-Language`. |
| [Retrieving a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products-productid) | Filters localized `OBJECT` maps and arrays of language maps with `Accept-Language`. |
| [Searching for products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products-search) | Filters localized `OBJECT` maps and arrays of language maps with `Accept-Language`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-09" tags="improvement" %}

## Product, Brand, Label, and Site Settings Services - custom language codes

##### Overview

The Product Service (including variants and product templates), Brand Service, Label Service, and Site Settings Service now accept custom language codes, such as `en-NL` or `en-SG`, not only codes from the former fixed list. A valid code is a two- or three-letter language code, optionally followed by hyphen-separated subtags of two to eight letters or digits (`^[A-Za-z]{2,3}(-[A-Za-z0-9]{2,8})*$`). All previously accepted codes remain valid.

The services compare language codes ignoring letter case, for example in `Content-Language` and `Accept-Language` headers and between a site's `defaultLanguage` and `languages`. Stored keys keep their original letter case. For example, sending `de-de` updates the stored `de-DE` value, and the key stays `de-DE`. With `Content-Language: *`, the keys of localized maps must still match the configured letter case exactly.

{% hint style="warning" %}
One validation rule is stricter. A localized map that contains the same language twice in different letter case, for example `de-DE` and `de-de`, is now rejected with the `400` status and the message `Language … is provided more than once with different letter case.` A code that does not match the format is rejected with the `400` status and the message `Language … has an invalid format.` In both messages, `…` is the submitted code.
{% endhint %}

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products) | Accepts custom language codes in localized fields and matches `Content-Language` ignoring letter case. |
| [Upserting a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#put-product-tenant-products-productid) | Accepts custom language codes in localized fields and keeps the letter case of stored keys. |
| [Partially updating a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#patch-product-tenant-products-productid) | Accepts custom language codes in localized fields and keeps the letter case of stored keys. |
| [Adding a new brand](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/brand-service/api-reference/brands#post-brand-brands) | Accepts custom language codes in localized fields and matches `Content-Language` ignoring letter case. |
| [Creating a label](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/label-service/api-reference/label#post-labels) | Accepts custom language codes in localized fields. |
| [Creating a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#post-site-tenant-sites) | Accepts custom language codes in `languages` and `defaultLanguage`, and compares them ignoring letter case. |
| [Fully updating a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#put-site-tenant-sites-sitecode) | Accepts custom language codes in `languages` and `defaultLanguage`, and compares them ignoring letter case. |
| [Partially updating a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#patch-site-tenant-sites-sitecode) | Accepts custom language codes in `languages` and `defaultLanguage`, and compares them ignoring letter case. |

##### Known problems

There are no known problems.

##### Links

* [Translations](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/standard-practices/translations)
* [Language Tutorials](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/configuration/configuration-service/language)

{% endupdate %}

{% update date="2026-11-09" tags="improvement" %}

## Returns Service - site on a return

##### Overview

Returns now store the `siteCode` and `restriction` of the referenced orders. You can omit both fields when you create a return. A value that does not match the orders, or orders that disagree with each other, is rejected. The list can be filtered by your site code with `q=siteCode:{siteCode}` — for example, `q=siteCode:DE`. An employee scope with a site suffix, such as `returns.returns_read--DE` or `returns.returns_manage--DE`, can access only returns for that site. An employee scope without a suffix can still access every return.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a single return](https://developer.emporix.io/api-documentation/api-guides/orders/returns/api-reference/returns#post-return-tenant-returns) | The service copies `siteCode` and `restriction` from the orders. A mismatch returns `400` with `site does not match order`. Mixed orders return `400` with `orders belong to different sites`. Creating a return outside a site-limited employee's site returns `403` with `Creating a return for this site is not allowed.` |
| [Retrieving a list of returns](https://developer.emporix.io/api-documentation/api-guides/orders/returns/api-reference/returns#get-return-tenant-returns) | The list supports filtering by site code with `q=siteCode:{siteCode}` — for example, `q=siteCode:DE`. A site-limited employee receives only returns whose `restriction` is in that scope. `X-Total-Count` uses the same filter. |
| [Retrieving a single return](https://developer.emporix.io/api-documentation/api-guides/orders/returns/api-reference/returns#get-return-tenant-returns-returnid) | The response includes `siteCode` and `restriction`. A return outside the employee's site, including a return with no `restriction`, returns `404`. |
| [Updating a single return](https://developer.emporix.io/api-documentation/api-guides/orders/returns/api-reference/returns#put-return-tenant-returns-returnid) | The body does not accept `siteCode` or `restriction`. A mismatched new order returns `400`. A hidden return returns `404`. |
| [Partially updating a single return](https://developer.emporix.io/api-documentation/api-guides/orders/returns/api-reference/returns#patch-return-tenant-returns-returnid) | The body does not accept `siteCode` or `restriction`. A hidden return returns `404` before the patch is applied. |
| [Deleting a single return](https://developer.emporix.io/api-documentation/api-guides/orders/returns/api-reference/returns#delete-return-tenant-returns-returnid) | A hidden return returns `404`. |

##### Known problems

Returns that already exist are not given a site by this change.

{% endupdate %}

{% update date="2026-11-06" tags="new-feature" %}

## Import Service - requeue of failed files

##### Overview

You can now put a file whose import failed back in a file-based stream's queue, without uploading it again. The next run reads the content the service already holds for the file, so you can fix the cause, such as a mapping, and import the same file. Only a file with the `FAILED` status can be queued again. An imported file is never queued again, because an older snapshot would overwrite newer data. To reprocess the records that failed in an imported file, retry the run instead.

When a run finds no file waiting for a file-based stream, the stream's progress `message` now says that nothing was imported and names the latest file if its import failed.

For the workflow, see the [Import Service Tutorial](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/utilities/import-service/import-service).

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Queuing a failed file again](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#post-importtool-tenant-streams-streamid-files-fileid-requeue) | Puts a failed file back at the end of the stream's queue, using the content the service already holds. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) | A file-based stream's `message` states when no file was waiting and names the latest file if its import failed. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-06" tags="minor-change" %}

## Import Service - run responses and the last imported file

##### Overview

Triggering a run for an import job that does not exist, or retrying a run that does not exist, returns HTTP 404. Both returned HTTP 500 before. A manual run with nothing to import returns HTTP 400: every stream the run starts from reads uploaded files and none has ever had a file. Upload a file to the stream's queue first; a dry run is not refused for this. The file queue now names the newest file the stream imported, whatever the history page holds.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Triggering an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-configs-configid-runs) | Returns HTTP 404 for an import job that does not exist, and HTTP 400 when no stream the run starts from has ever had a file. |
| [Retrying the failed records of a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-retry) | Returns HTTP 404 for a run that does not exist, as documented. |
| [Retrieving a stream's files](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#get-importtool-tenant-streams-streamid-files) | The response adds `lastProcessed`, the newest file the stream imported. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-05" tags="minor-change" %}

## IAM Service - non-deletable system groups

##### Overview

Deleting a group whose `code` is `CUSTOMER`, `BO_USER`, `BO_MANAGER`, `BO_ADMIN`, or `SUPPORT_USER`, in any letter case, returns HTTP 400. The group and its assignments stay. Setting `forceDelete` to `true` does not remove these groups. A group with no `code`, a blank `code`, or any other `code` still follows the existing delete rules.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Deleting a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#delete-iam-tenant-groups-groupid) | The endpoint returns HTTP 400 with the detail `System group cannot be deleted.` when the group's `code` is one of the system codes above, including when `forceDelete` is `true`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-11-03" tags="deprecated" %}

## IAM Service - removal of deprecated endpoints and fields

##### Overview

All previously deprecated endpoints, response fields, and query parameters are now removed (see [IAM Service - deprecations](https://developer.emporix.io/changelog/2026/readme#iam-service-access-control-restrictions-predefined-scopes-and-deprecations)).

##### Removed endpoints & fields

| Endpoint | Description |
| --- | --- |
| Retrieving all permissions | Endpoint removed. The `GET /iam/{tenant}/permissions` operation is no longer available. |
| Retrieving a permission | Endpoint removed. The `GET /iam/{tenant}/permissions/{permissionId}` operation is no longer available. |
| Retrieving all resources | Endpoint removed. The `GET /iam/{tenant}/resources` operation is no longer available. |
| Retrieving a resource | Endpoint removed. The `GET /iam/{tenant}/resources/{resourceId}` operation is no longer available. |
| Retrieving a list of roles | Endpoint removed. The `GET /iam/{tenant}/roles` operation is no longer available. |
| Retrieving a role | Endpoint removed. The `GET /iam/{tenant}/roles/{roleId}` operation is no longer available. |
| Retrieving user access controls for a resource | Endpoint removed. The `GET /iam/{tenant}/users/{userId}/access-controls/{resourceId}` operation is no longer available. Use [Retrieving all access controls assigned to a user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-access-controls) instead. |
| Retrieving user permissions for a resource | Endpoint removed. The `GET /iam/{tenant}/users/{userId}/permissions/{resourceId}` operation is no longer available. Use [Retrieving scopes of a specific user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-scopes) instead. |
| [Retrieving all access controls](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#get-iam-tenant-access-controls) | The `roleId`, `resourceId`, `role`, and `resource` fields are removed from the response. The `roleId`, `resourceId`, and `expand` query parameters are removed. |
| [Retrieving an access control](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#get-iam-tenant-access-controls-accesscontrolid) | The `roleId`, `resourceId`, `role`, and `resource` fields are removed from the response. The `expand` query parameter is removed. |
| [Retrieving all access controls assigned to a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#get-iam-tenant-groups-groupid-access-controls) | The `roleId`, `resourceId`, `role`, and `resource` fields are removed from the response. The `expand` query parameter is removed. |
| [Retrieving all access controls assigned to a user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-access-controls) | The `roleId`, `resourceId`, `role`, and `resource` fields are removed from the response. The `expand` query parameter is removed. |
| [Retrieving all access controls assigned to a requested user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-me-access-controls) | The `roleId`, `resourceId`, `role`, and `resource` fields are removed from the response. The `expand` query parameter is removed. |
| [Retrieving all access control templates](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-control-templates#get-iam-tenant-templates) | Expanded access controls no longer include `roleId`, `resourceId`, `role`, or `resource`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-29" tags="improvement" %}

## Webhook Events - `restriction` on `customer.created` and `customer.updated`

##### Overview

The `customer.created` and `customer.updated` webhook event payloads were extended with `restriction`.

##### Updated events

| Event              | Description                                        |
|--------------------|----------------------------------------------------|
| `customer.created` | Event schema extended with `restriction` property. |
| `customer.updated` | Event schema extended with `restriction` property. |

##### Known problems

There are no known problems.

##### Links

* [Events - Customer](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-events/events-customer)

{% endupdate %}

{% update date="2026-10-29" tags="new-feature" %}

## Indexing Service - customer and legal-entity reindex

##### Overview

You can now reindex all customers or all legal entities of a tenant. Set `entityType` to `CUSTOMER` or `LEGAL-ENTITY` when you create a reindex job. AI RAG tools and Search Service searches for these types use the reindexed documents.

##### Updated endpoints

| Endpoint | Description                                                                          |
| --- |--------------------------------------------------------------------------------------|
| [Creating a reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) | Accepts `CUSTOMER` and `LEGAL-ENTITY` as `entityType`. Values are case-insensitive.  |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-29" tags="new-feature" %}

## AI Service - `search` native tool and new entity types for RAG tools

##### Overview

The new `search` native tool lets an agent search customers or legal entities. Set `config.entityType` to `customer` or `legal-entity`, add an optional `prompt`, and limit results per search with `maxResults` (1 to 10, default 5). When you save a `search` tool, the service creates or updates the search index for that entity type. If the index cannot be prepared, the tool is not saved.

`rag_emporix` tools now also accept `customer` and `legal-entity` as `config.entityType`.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#put-ai-service-tenant-agentic-tools-toolid) | Accepts the `search` tool type and creates or updates the search index for `config.entityType` before saving. If the index cannot be prepared, the tool is not saved. For `rag_emporix` tools, accepts `customer` and `legal-entity` as `config.entityType`. |
| [Retrieving tool by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#get-ai-service-tenant-agentic-tools-toolid) | Can return a `search` tool. |
| [Listing tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#get-ai-service-tenant-agentic-tools) | Can return `search` tools. |
| [Searching tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#post-ai-service-tenant-agentic-tools-search) | Can return `search` tools. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-29" tags="new-feature" %}

## AI RAG Indexer Service - customer and legal-entity types, filter metadata for lists and references

##### Overview

The metadata endpoints now accept `customer` and `legal-entity` as the entity type, in addition to `product`, `order`, and custom entity types. Filter metadata marks fields inside a list of objects with `parent` and returns the `id` of a Schema Service `REFERENCE` attribute as a filterable field.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Listing fields for RAG search](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/metadata#get-ai-rag-indexer-tenant-type-rag-metadata) | Accepts `customer` and `legal-entity` as `type`. |
| [Listing fields for vector search filtering](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/metadata#get-ai-rag-indexer-tenant-type-filter-metadata) | Accepts `customer` and `legal-entity` as `type`. A field inside a list of objects, such as `addresses.city`, includes `parent` with the list path. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-29" tags="new-feature" %}

## Search Service - customer and legal-entity search

##### Overview

Search indexes, saved searches, and searches now support the `customer` and `legal-entity` types, in addition to custom schema types. A search on these types needs the matching customer or legal-entity read scope. A restricted read scope or an own-read scope limits which documents are returned.

##### Updated endpoints

| Endpoint | Description |
|----------|-------------|
| [Searching documents](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search#post-search-tenant-search-type) | Accepts `customer` and `legal-entity` as `type`. Requires `customer.customer_read` or `customer.customer_read_own` for customers, and `customermanagement.legalentity_read` or `customermanagement.legalentity_read_own` for legal entities. A restricted scope returns only documents with the listed `restriction` or `restrictions` values. An own-read scope returns only the caller's own customer or legal entity. |
| [Upserting a search index](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search-indexes#put-search-tenant-search-type-indexes-id) | Creates and updates indexes for `customer` and `legal-entity`. |
| [Upserting a saved search](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/saved-searches#put-search-tenant-search-type-queries-id) | Saves searches for `customer` and `legal-entity`. |
| [Importing search indexes](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/export-import#post-search-tenant-search-indexes-import) | Imports indexes for `customer` and `legal-entity`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-29" tags="new-feature" %}

## Search Service - analyzers and list fields on an index

##### Overview

A search index can now define `analyzers` that control how text is compared, and can index a list of objects through `itemFields` so that a search can require every condition to match the same item. A `TEXT` or `PHRASE` query can select one of those analyzers.

##### Updated endpoints

| Endpoint | Description |
|----------|-------------|
| [Upserting a search index](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search-indexes#put-search-tenant-search-type-indexes-id) | Accepts optional `analyzers`, and `analyzer`, `additionalAnalyzers`, and `itemFields` on a field. |
| [Retrieving a search index](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search-indexes#get-search-tenant-search-type-indexes-id) | Returns stored `analyzers`, and `analyzer`, `additionalAnalyzers`, and `itemFields` on a field. |
| [Exporting search indexes](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/export-import#post-search-tenant-search-indexes-export) | Includes `analyzers`, and `analyzer`, `additionalAnalyzers`, and `itemFields` on a field, in the package. |
| [Importing search indexes](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/export-import#post-search-tenant-search-indexes-import) | Imports `analyzers`, and `analyzer`, `additionalAnalyzers`, and `itemFields` on a field. |
| [Searching documents](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search#post-search-tenant-search-type) | Accepts an optional `analyzer` on a `TEXT` or `PHRASE` query. The name must be the field's analyzer or one of its additional analyzers. Searches fields inside `itemFields` by full path, such as `addresses.city`. Conditions on one list joined by `and` must match the same item. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-28" tags="new-feature" %}

## Import Service - file imports and run counter reconciliation

##### Overview

Import runs can now read delimited files (CSV and its variants). You manage a stream's file queue — upload a file, list what is waiting, change the load order, or remove one — with the `importtool.import_trigger` scope, because a file is a stream's data feed rather than its configuration.

Run and stream counters now reconcile in full. On both the run and each of its streams, `recordsRead` equals `created + updated + skipped + unresolvedParents + deleted + failed + collapsed + embedded`. The new `collapsed` and `embedded` counters cover repeated keys within a batch and child records written inside an `EMBED` parent. A file-based stream also reports which files it read (`filesRead` and `fileNames`), so a retry re-reads the same bytes.

Streams expose `sourceDataset` and `fileMode`, so you can see how a stream addresses its source and whether each file is a whole snapshot or a change set. Error records now include the `CONFIGURATION`, `EXTERNAL_SYSTEM`, and `REJECTED_BY_SOURCE` codes.

For the file-upload workflow, how the counters reconcile, and how to read these fields, see the [Import Service Tutorial](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/utilities/import-service/import-service).

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving a stream's files](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#get-importtool-tenant-streams-streamid-files) | Returns what a file-based stream still has to import and what it has already dealt with. Accepts `historyLimit`. |
| [Uploading a file for a stream to import](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#post-importtool-tenant-streams-streamid-files) | Queues a delimited file for the stream's next run. The same content is never imported twice. |
| [Retrieving the file upload limits](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#get-importtool-tenant-streams-streamid-files-limits) | Returns the largest file this environment accepts and whether uploading is available. |
| [Setting the order in which files are imported](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#put-importtool-tenant-streams-streamid-files-order) | Sets the load order of waiting files for an incremental feed. |
| [Removing a file from the queue](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/files#delete-importtool-tenant-streams-streamid-files-fileid) | Removes a waiting file and deletes the stored bytes with it. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) | The run and its streams report `collapsed` and `embedded`, and `recordsRead` states the full reconciliation. |
| [Retrieving import runs](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-configs-configid-runs) | As above, for each run in the page. |
| [Streaming run progress](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-events) | Per-stream events carry the new counters and the file provenance. |
| [Retrieving run errors](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-errors) | Documents the `errorCode` values the service emits, including `CONFIGURATION`, `EXTERNAL_SYSTEM`, and `REJECTED_BY_SOURCE`. |
| [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) | The stream reports `sourceDataset`, `fileMode`, and related source properties. |
| [Retrieving configuration streams](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) | As above, for each stream of the configuration. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-26" tags="new-feature" %}

## Category Service - category tree type filtering

##### Overview

The Category Service now supports filtering category trees by category type. Use the optional `type` query parameter to retrieve only `STANDARD` or `CLASSIFICATION` trees. If you omit the parameter, the endpoint returns trees of all types.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving the category trees](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-tree-resources#get-category-tenant-category-trees) | Accepts the optional `type` query parameter. You can combine it with `categoryIds` to return matching trees of the selected type. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-23" tags="minor-change" %}

## Media Service - content MD5 on asset details

##### Overview

Asset details now include `details.md5`, the lowercase hexadecimal MD5 of the uploaded file when a content digest is available. The field is empty when the store does not return a content digest. Identical file bytes produce the same digest when one is available.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#get-media-tenant-assets-assetid) | The response `details.md5` is the content MD5 when the store returned one. |
| [Retrieving all assets](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#get-media-tenant-assets) | Each asset includes `details.md5` when the store returned one. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-21" tags="minor-change" %}
<!-- emporix-ai-buddy:changelog:COP-6835 -->

## AI Experience - AI-generated content notices

##### Overview

Management Dashboard AI screens now show visible notices when content is generated by AI or when an admin invokes AI-assisted generation. This improves user clarity on Agentic AI and Hosting screens by reminding users to review generated output before using it in critical, legal, or professional contexts.

##### Affected endpoints

| Endpoint | Description |
|----------|-------------|
| N/A | This change affects Management Dashboard user interfaces and documentation only. No REST endpoints, request or response schemas, or API contracts changed. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-21" tags="new-feature" %}

## Product Service - site-aware mixins

##### Overview

Products now support site-aware mixins. They store per-site mixin overlays under keys in the form `{mixinName}__{siteCode}` and declare only the base mixin name in `metadata.mixins`. When the `emporix-site` header is set on read operations, the service deep-merges the matching overlay into the base mixin and returns only the merged base keys. Without the header, base and overlay keys are returned unmerged. `Accept-Language` is applied after the site merge when `emporix-site` is present. Overlay values are validated against the base mixin JSON Schema URL. Unlike Schema Service custom instances, Product Service does not enforce the Schema Service `siteAware` flag on write.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving all products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products) | Accepts the `emporix-site` header to deep-merge site-aware mixin overlays into the base keys. |
| [Retrieving a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products-productid) | Accepts the `emporix-site` header to deep-merge site-aware mixin overlays into the base keys. |
| [Searching for products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products-search) | Accepts the `emporix-site` header to deep-merge site-aware mixin overlays into the base keys. |
| [Creating a new product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products) | Accepts site overlay keys in the form `{mixinName}__{siteCode}` when the base mixin schema URL is present in `metadata.mixins`. |
| [Upserting a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#put-product-tenant-products-productid) | Accepts site overlay keys in the form `{mixinName}__{siteCode}` when the base mixin schema URL is present in `metadata.mixins`. |
| [Partially updating a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#patch-product-tenant-products-productid) | Accepts site overlay keys in the form `{mixinName}__{siteCode}` when the base mixin schema URL is present in `metadata.mixins`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-21" tags="new-feature" %}

## Schema Service - site-aware mixins

##### Overview

Site-aware mixins currently work for custom instances and products. Mixin schemas can be marked as site-aware with `siteAware: true`. Custom instances then store per-site overlays under keys in the form `{mixinName}__{siteCode}` and declare only the base mixin name in `metadata.mixins`. When the `emporix-site` header is set on read operations, the service deep-merges the matching overlay into the base mixin and returns only the merged base keys. Without the header, base and overlay keys are returned unmerged. `Accept-Language` is applied after the site merge when `emporix-site` is present. Overlay keys are rejected when the mixin schema is not site-aware. Product overlay write and read behavior is documented in the Product Service changelog entry.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) | Accepts the optional `siteAware` field so a mixin schema can allow per-site overlays. |
| [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id) | Accepts the optional `siteAware` field. The flag is versioned with the schema attributes snapshot. |
| [Retrieving a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas-id) | Returns the `siteAware` flag when it is set on the schema. |
| [Retrieving all schemas](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas) | Returns the `siteAware` flag for each schema when it is set. |
| [Creating a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances) | Accepts site overlay keys in the form `{mixinName}__{siteCode}` for site-aware mixins. |
| [Upserting a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#put-schema-tenant-custom-entities-type-instances-id) | Accepts site overlay keys in the form `{mixinName}__{siteCode}` for site-aware mixins. |
| [Retrieving all custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances) | Accepts the `emporix-site` header to deep-merge site-aware mixin overlays into the base keys. |
| [Retrieving a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances-id) | Accepts the `emporix-site` header to deep-merge site-aware mixin overlays into the base keys. |
| [Searching for custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances-search) | Accepts the `emporix-site` header to deep-merge site-aware mixin overlays into the base keys. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-19" tags="new-feature" %}

## Availability Service - optional removal of availabilities on site deletion

##### Overview

Deleting a site can remove that site's product availabilities. To turn this on, open **Settings** → **System Preferences** and turn on the **Delete availabilities when a site is deleted** (`deleteAvailabilitiesOnSiteDeletion`) switch. The switch is off by default. For existing tenants, behavior stays unchanged until you turn the switch on.

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-19" tags="improvement" %}

## AI Service - New field `additionalParams` on agents

##### Overview

Agent `llmConfig` supports optional `additionalParams`, a JSON object of extra model parameters. Use it to pass provider-specific options, including reasoning settings, which enables reasoning support for providers that offer it. Values are stored on the agent and returned by agent read APIs.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Upserting agent](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | Accepts optional `llmConfig.additionalParams` on create and update. |
| [Retrieving agent by ID](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid) | Returns persisted `llmConfig.additionalParams`. |
| [Listing agents](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents) | Returns persisted `llmConfig.additionalParams` for each agent. |
| [Searching agents](https://developer.emporix.io/api-references/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search) | Returns persisted `llmConfig.additionalParams` for each matching agent. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-14" tags="new-feature" %}

## Coupon, Cart, and Order Services - vendor-restricted coupons

##### Overview

A coupon can apply only to products from selected vendors. Set `vendorRestricted` to `true` and list the vendor identifiers in `restrictions.vendors`. A vendor restriction can be combined with other restriction types.

The cart stores that restriction on the applied discount. The discount applies to line items from those vendors. When the coupon has a minimum order value, that value is checked against the total of those vendor lines. The created order keeps `vendorRestricted` and `restrictions.vendors` on the discount.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new coupon](https://developer.emporix.io/api-references/api-guides/rewards-and-promotions/coupon/api-reference/coupon-management#post-coupon-tenant-coupons) | Accepts `vendorRestricted` and `restrictions.vendors` so a coupon can apply only to selected vendors. |
| [Retrieving list of coupons by criteria](https://developer.emporix.io/api-references/api-guides/rewards-and-promotions/coupon/api-reference/coupon-management#get-coupon-tenant-coupons) | Returns `vendorRestricted` and `restrictions.vendors`. |
| [Retrieving information about particular coupon by code](https://developer.emporix.io/api-references/api-guides/rewards-and-promotions/coupon/api-reference/coupon-management#get-coupon-tenant-coupons-code) | Returns `vendorRestricted` and `restrictions.vendors`. |
| [Updating the coupon by code](https://developer.emporix.io/api-references/api-guides/rewards-and-promotions/coupon/api-reference/coupon-management#put-coupon-tenant-coupons-code) | Accepts `vendorRestricted` and `restrictions.vendors`. |
| [Partially updating the coupon by code](https://developer.emporix.io/api-references/api-guides/rewards-and-promotions/coupon/api-reference/coupon-management#patch-coupon-tenant-coupons-code) | Accepts `vendorRestricted` and `restrictions.vendors`. |
| [Applying a discount to cart](https://developer.emporix.io/api-references/api-guides/checkout/cart/api-reference/discounts#post-cart-tenant-carts-cartid-discounts) | Stores the coupon vendor restriction on the applied discount. |
| [Returning all discounts from the cart](https://developer.emporix.io/api-references/api-guides/checkout/cart/api-reference/discounts#get-cart-tenant-carts-cartid-discounts) | Returns `vendorRestricted` and `restrictions.vendors` for each discount. |
| [Retrieving cart details by criteria](https://developer.emporix.io/api-references/api-guides/checkout/cart/api-reference/carts#get-cart-tenant-carts) | Returns `vendorRestricted` and `restrictions.vendors` on each applied discount. |
| [Retrieving cart details by ID](https://developer.emporix.io/api-references/api-guides/checkout/cart/api-reference/carts#get-cart-tenant-carts-cartid) | Returns `vendorRestricted` and `restrictions.vendors` on each applied discount. |
| [Creating a new order](https://developer.emporix.io/api-references/api-guides/orders/order/api-reference/orders-tenant-managed#post-order-v2-tenant-salesorders) | Stores `vendorRestricted` and `restrictions.vendors` on the order discount. |
| [Retrieving orders](https://developer.emporix.io/api-references/api-guides/orders/order/api-reference/orders-tenant-managed#get-order-v2-tenant-salesorders) | Returns `vendorRestricted` and `restrictions.vendors` on each discount. |
| [Searching for orders](https://developer.emporix.io/api-references/api-guides/orders/order/api-reference/orders-tenant-managed#post-order-v2-tenant-salesorders-search) | Returns `vendorRestricted` and `restrictions.vendors` on each discount. |
| [Retrieving a specific order by ID](https://developer.emporix.io/api-references/api-guides/orders/order/api-reference/orders-tenant-managed#get-order-v2-tenant-salesorders-orderid) | Returns `vendorRestricted` and `restrictions.vendors` on each discount. |
| [Updating an order](https://developer.emporix.io/api-references/api-guides/orders/order/api-reference/orders-tenant-managed#put-order-v2-tenant-salesorders-orderid) | Accepts `vendorRestricted` and `restrictions.vendors` on the order discount. |
| [Partially updating an order](https://developer.emporix.io/api-references/api-guides/orders/order/api-reference/orders-tenant-managed#patch-order-v2-tenant-salesorders-orderid) | Accepts `vendorRestricted` and `restrictions.vendors` on the order discount. |
| [Retrieving a list of orders](https://developer.emporix.io/api-references/api-guides/orders/order/api-reference/orders-customer-managed#get-order-v2-tenant-orders) | Returns `vendorRestricted` and `restrictions.vendors` on each discount. |
| [Retrieving order details](https://developer.emporix.io/api-references/api-guides/orders/order/api-reference/orders-customer-managed#get-order-v2-tenant-orders-orderid) | Returns `vendorRestricted` and `restrictions.vendors` on each discount. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-14" tags="improvement, major-change" %}

## Import Service - queued import runs

##### Overview

Import runs now wait in a queue that all workers of the Import Service share, so a run starts as soon as any worker is free. Triggering or retrying a run returns the run in the `QUEUED` status instead of `RUNNING`. A configuration has at most one run executing and at most one run queued.

The `maxConcurrentImports` limit now applies to runs that are executing. A run requested beyond the limit is no longer rejected with a `429 Too Many Requests` response. It waits in the queue until one of the tenant's runs finishes.

A scheduled run is no longer skipped when its configuration is busy. It waits behind the configuration's current run. If the schedule requests another run while a real run of the whole configuration is still queued, the service adds the request to that run and counts it in `supersededRequests`.

Runs report the new `RESUMABLE` status, for a run that resumes automatically after an interruption such as a service restart. The new `executionStartedAt` field shows when a run began executing, and `startedAt` shows when the run was requested. For a queued run, `queueWaitingFor` and `queuePosition` show what the run waits for and its place in the queue.

{% hint style="warning" %}
If your integration expects a triggered or retried run to have the `RUNNING` status, update it to accept the `QUEUED` status. The trigger endpoint no longer returns `429`: a run beyond `maxConcurrentImports` is queued instead, with `queueWaitingFor` set to `TENANT_LIMIT`.
{% endhint %}

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Triggering an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-configs-configid-runs) | Returns the run in the `QUEUED` status. Returns `409` while the configuration has a run in the `QUEUED`, `RUNNING`, or `RESUMABLE` status, and no longer returns `429`. The response no longer includes `mappingVersions`, because the versions are fixed when the run starts executing. Retrieve the run to read them. |
| [Retrying the failed records of a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-retry) | Returns the new run in the `QUEUED` status. |
| [Retrieving a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) | The run includes the `RESUMABLE` status and the new `executionStartedAt`, `queuePosition`, `queueWaitingFor`, `supersededRequests`, and `lastRequestedAt` fields. |
| [Retrieving run history](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-configs-configid-runs) | Run entries include the `RESUMABLE` status and the new `executionStartedAt`, `queuePosition`, `queueWaitingFor`, `supersededRequests`, and `lastRequestedAt` fields. |
| [Cancelling a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-cancel) | A queued run is cancelled immediately. A run in the `RESUMABLE` status can be stopped only with `force=true`. |
| [Retrieving import limits](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/license#get-importtool-tenant-license) | The `maxConcurrentImports` limit applies to runs that are executing. Runs beyond it wait in the queue. |
| [Retrieving import statistics](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/analytics#get-importtool-tenant-stats) | The `activeRuns` count includes runs in the `QUEUED`, `RUNNING`, and `RESUMABLE` status. `avgRunDurationSec` excludes the time a run spent in the queue. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-12" tags="improvement" %}
<!-- emporix-ai-buddy:changelog:COP-6667 -->

## Schema Service - `!=` operator in the `q` parameter

##### Overview

The Schema Service `q` parameter now supports the `!=` operator for excluding entities by field value, for example `q=id:!=64d35aa7fa54121ca47db657`. The operator is documented in the descriptions of the endpoints listed below and on the shared Standard Practices page for the `q` parameter.

##### Updated endpoints

| Endpoint | Description |
|----------|-------------|
| [Retrieving all schemas](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas) | The `q` parameter description now includes the `!=` operator. |
| [Retrieving all references](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/reference#get-schema-tenant-references) | The `q` parameter description now includes the `!=` operator. |
| [Retrieving all custom schema types](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-schema-type#get-schema-tenant-custom-entities) | The `q` parameter description now includes the `!=` operator. |
| [Retrieving all custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances) | The `q` parameter description now includes the `!=` operator. |

##### Updated documentation

| Page | Description |
|------|-------------|
| [Standard Practices - Query parameter](https://developer.emporix.io/api-documentation/standard-practices/q-param) | Adds the `!=` operator with an example that excludes a schema by `id`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-09" tags="improvement" %}

## Import Service - embedded child records in dry-run samples

##### Overview

A dry run's `dryRunSample` now shows embedded child records inside their parent records, as a real import writes them. A parent stream's sampled records include the records of its composite child streams that have `childStrategy` set to `EMBED` or `PATCH`. Those child records appear in the parent attribute named by the child stream's `embedAttribute`. Previously, this attribute was empty in the sample.

Each stream is sampled separately, up to the `sampleSize` set in the run request. A sampled parent record shows only the child records that are also in the child stream's sample, so it can show fewer child records than the source contains for that parent, or none.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) | The `dryRunSample` of a dry run includes child records inside their parent records. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-09" tags="deprecated" %}

## Quote Service - deprecated company fields

##### Overview

The `company` object and the create field `companyName` are deprecated. Use `legalEntityId` to identify the company linked to a quote. Responses now include `legalEntityId` when a quote is linked to a legal entity, and `company.name` remains in responses. The deprecated fields stay available for backward compatibility.

##### Deprecated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes) | `companyName` is deprecated. Send `legalEntityId` instead. |
| [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) | `/companyName` is deprecated. Use `/legalEntityId` instead. |
| [Retrieving quotes](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#get-quote-tenant-quotes) | The `company` object is deprecated. Use `legalEntityId`. |
| [Retrieving a single quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#get-quote-tenant-quotes-quoteid) | The `company` object is deprecated. Use `legalEntityId`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-09" tags="improvement" %}

## Quote Service - legal entity link on quotes

##### Overview

Quotes now store `legalEntityId` at the root of the quote. This identifier is the source of truth for the company linked to a quote. The existing `company` object and the create field `companyName` stay available. `company.name` is still returned. It is the company name stored on the quote and can differ from the current legal-entity name.

A quote created from a cart copies `cart.legalEntityId`. A quote created from a request accepts an optional `legalEntityId`. When that identifier is sent, it must exist and be assigned to the request billing address, and it is used instead of `companyName`. The company name is filled in from the legal entity. When only `companyName` is sent, the previous exact name check remains. If exactly one legal entity assigned to the billing address has that name, the quote is linked to it. If several legal entities share the name, the quote stores the name only.

`PATCH` accepts `/legalEntityId`. The identifier must be assigned to the quote billing address. Replacing `/billingAddressId` on a quote that already has `legalEntityId` succeeds only when the new address is assigned to that legal entity. The `/companyName` path still replaces the company name. A unique assigned name also sets `legalEntityId`. A name that matches no assigned legal entity, or more than one, stays name-only and clears a previously stored `legalEntityId`. Removing `/companyName` or `/legalEntityId` clears both the company and `legalEntityId` and changes the quote to B2C. The billing address check is skipped when the same request also replaces `/legalEntityId` or `/companyName`.

Checkout copies the quote `legalEntityId` onto the order created from that quote. `quote.created` and `quote.updated` event payloads include `legalEntityId`.

Quote operations and approval checks also use the legal entity from the `legal-entity-id` request header, which is injected for B2B customer tokens. For details, see [B2B token and legal entity](https://developer.emporix.io/api-documentation/api-guides/quickstart/authentication-and-authorization/tokens-and-scopes#b2b-token). When the header is sent, the service handles only quotes that are linked to that legal entity. A quote linked to another legal entity is not returned in lists and is treated as not found by the other operations. When the approval process is enabled, a customer who does not own a quote can read or update it only when the approval service permits it for that legal entity. Accepting a quote requires the same approval check.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes) | Requests can provide `legalEntityId`, and quotes created from carts copy the cart's `legalEntityId`. |
| [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) | The `/legalEntityId` path changes the legal entity linked to a quote and fills the company name. With the `legal-entity-id` header, a quote linked to another legal entity returns `404`. Approval checks use the legal entity from the header. |
| [Retrieving quotes](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#get-quote-tenant-quotes) | Responses include `legalEntityId`. With the `legal-entity-id` header, the list contains only quotes linked to that legal entity. Quotes in the `CREATING` status are no longer returned to customers who have only the `quote.quote_read_own` scope, and pagination of customer quotes is fixed. |
| [Retrieving a single quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#get-quote-tenant-quotes-quoteid) | Responses include `legalEntityId`. With the `legal-entity-id` header, a quote linked to another legal entity returns `404`. |
| [Deleting a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#delete-quote-tenant-quotes-quoteid) | With the `legal-entity-id` header, a quote linked to another legal entity is not deleted. |
| [Retrieving quote history](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-history#get-quote-tenant-quotes-quoteid-history) | With the `legal-entity-id` header, a quote linked to another legal entity returns `404`. |
| [Creating a quote PDF](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-pdf#post-quote-tenant-quotes-quoteid-pdf) | With the `legal-entity-id` header, a quote linked to another legal entity returns `404`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-09" tags="new-feature, improvement" %}

## Search Service - index configuration export and import

##### Overview

{% hint style="danger" %}
The service and this functionality are in preview mode - some of the features may not be fully operational yet.
{% endhint %}

The Search Service copies search index configuration from one tenant to another. Export returns one package for the selected indexes. The package carries the index configuration as base64 JSON and the time of the export. Import creates an index that does not exist yet and updates an index that already exists.

##### New endpoints

| Endpoint                                                                                                                                                                            | Description                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| [Exporting search indexes](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/export-import#post-search-tenant-search-indexes-export) | Returns one package for the selected indexes. |
| [Importing search indexes](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/export-import#post-search-tenant-search-indexes-import) | Creates or updates each index in the package. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Upserting a search index](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search-indexes#put-search-tenant-search-type-indexes-id) | An update can omit `metadata.version`. A version sent in the request is the optimistic lock. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-08" tags="new-feature" %}

## Search Service - search, indexes, and saved searches

##### Overview

{% hint style="danger" %}
The service and this functionality are in preview mode - some of the features may not be fully operational yet.
{% endhint %}

The Search Service adds preview endpoints that search documents for a tenant, store a search and run it later with new text, and manage the indexes and jobs used by that search. Two read endpoints return a page of search indexes and a page of saved searches for the tenant. Each item includes `type`. For now, only custom schema types are supported. Saving or deleting a saved search does not start an index build.

##### New endpoints

| Endpoint                                                                                                                                                                               | Description                                                                                                                                                              |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Searching documents](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search#post-search-tenant-search-type)                          | Returns a page of matching documents. The request names an index and supplies queries, a filter, or both, or it sends `searchQueryId` and `query` to run a saved search. |
| [Upserting a saved search](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/saved-searches#put-search-tenant-search-type-queries-id)   | Creates or replaces one saved search. A new saved search returns its id.                                                                                                 |
| [Retrieving saved searches](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/saved-searches#get-search-tenant-search-type-queries)     | Returns a page of saved searches for one schema type.                                                                                                                    |
| [Retrieving all saved searches](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/saved-searches#get-search-tenant-search-queries)      | Returns a page of saved searches for every custom schema type on the tenant.                                                                                             |
| [Retrieving a saved search](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/saved-searches#get-search-tenant-search-type-queries-id)  | Returns one saved search by its id.                                                                                                                                      |
| [Deleting a saved search](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/saved-searches#delete-search-tenant-search-type-queries-id) | Removes one saved search.                                                                                                                                                |
| [Upserting a search index](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search-indexes#put-search-tenant-search-type-indexes-id)   | Creates or updates one index for a schema type. A changed field definition starts a job.                                                                                 |
| [Retrieving search indexes](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search-indexes#get-search-tenant-search-type-indexes)     | Returns a page of indexes for one schema type.                                                                                                                           |
| [Retrieving all search indexes](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search-indexes#get-search-tenant-search-indexes)      | Returns a page of search indexes for every custom schema type on the tenant.                                                                                             |
| [Retrieving a search index](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search-indexes#get-search-tenant-search-type-indexes-id)  | Returns one index by its index id.                                                                                                                                       |
| [Deleting a search index](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/search-indexes#delete-search-tenant-search-type-indexes-id) | Starts a job that removes one index.                                                                                                                                     |
| [Retrieving index jobs](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/index-jobs#get-search-tenant-jobs)                            | Returns a page of index jobs.                                                                                       |
| [Retrieving an index job](https://developer.emporix.io/api-documentation/api-guides/utilities/search-service/api-reference/index-jobs#get-search-tenant-jobs-id)                       | Returns one index job.                                                                                                                                                   |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-10-06" tags="improvement" %}
## AI Service - MS Teams and Slack native tool general availability

##### Overview

The MS Teams native tool type (`teams`) is generally available. Conversation listing and search operations for MS Teams collaboration are generally available. Slack `config.defaultInboundAgentId` and `config.allowedOperations` are generally available. Per-agent `nativeTools[].allowedOperations` overrides for MS Teams and Slack are generally available.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Listing conversations](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/conversation#get-ai-service-tenant-agentic-conversations) | Lists agent conversations created during MS Teams collaboration. The operation is generally available. |
| [Searching conversations](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/conversation#post-ai-service-tenant-agentic-conversations-search) | Searches agent conversations created during MS Teams collaboration. The operation is generally available. |
| [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#put-ai-service-tenant-agentic-tools-toolid) | Accepts the generally available `teams` native tool type. Slack `config.defaultInboundAgentId` and `config.allowedOperations` are generally available. |
| [Listing tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#get-ai-service-tenant-agentic-tools) | Responses can include generally available `teams` tools and Slack tools with `config.defaultInboundAgentId` and `config.allowedOperations`. |
| [Retrieving tool by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#get-ai-service-tenant-agentic-tools-toolid) | Responses can return a generally available `teams` tool or a Slack tool with `config.defaultInboundAgentId` and `config.allowedOperations`. |
| [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | `nativeTools[].allowedOperations` overrides for MS Teams and Slack are generally available. |
| [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | `nativeTools[].allowedOperations` overrides for MS Teams and Slack are generally available. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-09-30" tags="new-feature" %}

## Cart Service - command chain endpoint for cart operations

##### Overview

The Cart Service adds an opt-in `POST /cart/{tenant}/carts/{cartId}/execute` endpoint that runs existing cart operations in one request
while leaving cart, item, and discount endpoints unchanged. The cart ID is the path parameter. A storefront can chain a write operation
with `GetCart` in a single request, avoiding an additional round trip. The request duration is the combined execution time of all chained
commands, with a maximum of 10 commands per request. The response uses HTTP `207` and includes a results array containing the outcome of
each command. The `versioning=explicit` preflights participating writes for `resourceVersion`, and `versioning=follow` keeps a cursor for
that cart.

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Executing a chain of cart commands](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/execute#post-cart-tenant-carts-cartid-execute) | Runs up to 10 existing cart operations sequentially on one cart. Command types cover item, cart, and discount operations. The response is 207 with a `results` array. Duration is the sum of the chained commands. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-30" tags="new-feature, improvement" %}

## AI Service - agent version history

##### Overview

AI Service stores a version history for each agent. Every successful update increments `metadata.version` and keeps the previous configuration. Each entry in `versions[]` stores its snapshot number on `metadata.version`, not as a root field. You can read one stored version or the full history. Agent responses include `metadata.modifiedBy`, which records who last changed the agent. For `EMPLOYEE` and `CUSTOMER`, `modifiedBy` also includes `firstName` and `lastName`. A user update may set `metadata.changeNote`. 

Agent request logs include `agentVersion` on the request and on each separate message.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid) | Accepts `version` to return one stored configuration and `allVersions` to include the `versions` history. `version` and `allVersions` cannot be combined. The response includes `metadata.modifiedBy`. |
| [Listing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents) | The response includes `metadata.modifiedBy`. |
| [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search) | The response includes `metadata.modifiedBy`. |
| [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | A successful update increments `metadata.version` and stores the previous configuration. A stale `metadata.version` returns `409`. `modifiedBy.firstName` and `modifiedBy.lastName` are stored when available. Optional `metadata.changeNote` is stored on the new version. |
| [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | A successful update increments `metadata.version` and stores the previous configuration. A stale `metadata.version` returns `409`. `modifiedBy.firstName` and `modifiedBy.lastName` are stored when available. |
| [Listing agent requests](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-requests) | The response includes `agentVersion` on the request and on each message. The root-level `agentVersion` is the version of the agent that triggered the request. Each message `agentVersion` is the version of the agent that wrote that message. |
| [Retrieving agent request by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-requests-requestid) | The response includes `agentVersion` on the request and on each message. The root-level `agentVersion` remains the version of the agent that triggered the request, as recorded on the first log entry. Each message `agentVersion` is the version of the agent that wrote that message. |
| [Searching agent requests](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#post-ai-service-tenant-agentic-logs-requests-search) | The response includes `agentVersion` on the request and on each message. The root-level `agentVersion` remains the version of the agent that triggered the request, as recorded on the first log entry. Each message `agentVersion` is the version of the agent that wrote that message. |
| [Listing agent sessions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-sessions) | Each message includes `agentVersion`, which is the version of the agent that wrote that message. |
| [Retrieving agent session by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-sessions-sessionid) | Each message includes `agentVersion`, which is the version of the agent that wrote that message. |
| [Searching agent sessions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#post-ai-service-tenant-agentic-logs-sessions-search) | Each message includes `agentVersion`, which is the version of the agent that wrote that message. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-28" tags="new-feature, major-change" %}

## Media Service - direct storage uploads and downloads

##### Overview

Direct upload is available as an opt-in tenant feature. Customers can contact Emporix Support to enable it. Upload sessions let clients send private assets directly to Google Cloud Storage (GCS) with a signed `PUT` request or, when `uploadType` is `form`, a multipart `POST`. Public assets use a Cloudinary multipart `POST`.

Directly uploaded assets remain `PENDING` until storage confirms the upload, and then become `READY`. Upload sessions and upload credentials expire, and cleanup removes expired pending assets when no uploaded file exists.

The new direct-download endpoint returns expiring signed URLs for private GCS assets and permanent URLs for public Cloudinary assets. We recommend to choose this endpoint for every download. Direct download is always faster because the file travels from storage to the client and does not pass through the Media API. For private assets, clients can request `attachment` or `inline` content disposition.

The classic download endpoint remains available as a compatibility alternative. It now has a configurable size limit for files with a known size. The default is 31,457,280 bytes (30 MB).

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Starting an upload session](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#post-media-tenant-assets-upload-session) | Creates a pending asset and returns instructions for a private GCS signed `PUT`, a private GCS multipart `POST`, or a public Cloudinary multipart `POST`. |
| [Retrieving a download URL](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#get-media-tenant-assets-assetid-download-url) | Returns an expiring signed URL for a private asset or a permanent URL for a public asset. Use this endpoint as the default method for downloading assets. It is always faster than streaming the file through the Media API. Private signed URLs support `attachment` and `inline` disposition. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#post-media-tenant-assets) | The classic multipart upload supports files up to 30 MB. |
| [Updating an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#put-media-tenant-assets-assetid) | The classic multipart upload supports files up to 30 MB. |
| [Downloading an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#get-media-tenant-assets-assetid-download) | Remains available as a compatibility alternative and is slower than a direct download. Rejects files with a known size above the configurable streaming limit, which is 30 MB by default. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-28" tags="improvement" %}

## AI Service - chat stream event payloads

##### Overview

Starting agent chat stream returns named Server-Sent Events. Each frame has an `event` name and a JSON object in `data`. Clients concatenate successive `token` `content` values to build the assistant reply. When the `done` event includes `session_id`, clients send that value as the `session-id` header on later chat and attachment calls. The `thinking` and `error` events are in preview.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) | Returns `token`, `thinking`, `tool_start`, `tool_end`, `tool_result`, `done`, and `error` events. The `done` event uses snake_case `session_id`, `agent_id`, and `agent_type`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-28" tags="new-feature, major-change" %}

## Import Service - published mappings for import runs

##### Overview

An import run executes each stream's published mappings. Saved mapping changes are draft mappings and take effect only after they are published. Publishing mappings is an administrative operation that requires the `importtool.import_manage` scope. The run fixes each stream's published mapping version when it starts and reports it in the new `mappingVersions` field, so a version published during a run applies from the next run.

A stream whose mappings have never been published is not run. Its entry in the run details has the new `ABORTED` status, and the run finishes with the `PARTIAL` status. When `streamIds` includes such a stream, or when every enabled stream is in that state, the service refuses the whole run: the trigger request still returns `200`, and the run finishes with the `ABORTED` status and a `message` that names the streams.

A dry run uses the published mappings by default. Set the new `mappings` field to `draft` to check draft mappings before they are published. A real run ignores `mappings` and always uses the published mappings.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Triggering an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-configs-configid-runs) | Accepts an optional `mappings` field (`published` or `draft`) that selects the mappings a dry run uses. Returns `400` when a dry-run request sends another value. The response includes `mappingVersions` and `dryRunPublished`. |
| [Retrieving run history](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-configs-configid-runs) | Run entries include `mappingVersions` and `dryRunPublished`. The run status includes `ABORTED`. |
| [Retrying the failed records of a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-retry) | The new run includes `mappingVersions`, and it can finish with the `ABORTED` status. |
| [Retrieving a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) | Run details include `mappingVersions` and `dryRunPublished`. The run status and the per-stream status include `ABORTED`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-25" tags="deprecated" %}

## AI Service - deprecated `handOff` field

##### Overview

The `handOff` field on agent responses is deprecated and is no longer used. Clients should ignore it.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Listing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents) | The `handOff` field in the response is deprecated. |
| [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search) | The `handOff` field in the response is deprecated. |
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid) | The `handOff` field in the response is deprecated. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-09-25" tags="improvement" %}

## AI Service - JSON body for attachment reuse

##### Overview

You can assign an existing media asset by sending `attachmentId` in an `application/json` request body on the attachments endpoint. The multipart file upload and the `attachmentId` form field remain supported. The response is `200` and includes the attachment `id` and the `sessionId`.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Uploading attachment](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-agentid-attachments) | Accepts `attachmentId` in an `application/json` body to assign existing media. The multipart `attachment` file and `attachmentId` form field stay supported. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-09-23" tags="new-feature" %}

## Webhook Service - `customer.sign-up` event

##### Overview

The Webhook Service now emits the `customer.sign-up` event when a customer signs up.

##### Added events

| Event | Description |
| --- | --- |
| `customer.sign-up` | The event is emitted when a customer signs up. |

##### Known problems

There are no known problems.

##### Links

* [Events - Customer](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-events/events-customer)

{% endupdate %}

{% update date="2026-09-23" tags="new-feature, major-change" %}

## Import Service - run diagnostics and deletion settings

##### Overview

A run reports how many source rows repeated a natural key and how many child lines had no parent to attach to. These counters show how many rows are affected, but not which rows. Two new endpoints return details about the affected rows, including each record's key, its parent-linking field and value, and the number of lines waiting for each missing parent. The details are available as JSON or as a CSV file that you can open in a spreadsheet or attach to a ticket.

The rows are a capped sample rather than the complete set. The JSON response states how many rows were recorded and whether a stream reached the cap. The CSV includes the same information in comment lines above its header so that the context remains available when the file is shared. The run's own counters show the total number of affected rows.

The stream schema now documents `deleteConfig`, which controls how deletes are detected in the source and propagated to the target.

`targetDeleteSubscriptionEnabled` and `onTargetReappear` have been removed from the stream schema. Reacting to target objects being deleted outside the import is no longer supported.

##### New endpoints

| Endpoint | Description |
| -------- | ----------- |
| [Retrieving run diagnostics](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-diagnostics) | Returns the rows behind a run's repeated-key and unresolved-parent counters. |
| [Downloading run diagnostics as CSV](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-diagnostics-csv) | Returns the same rows as a CSV attachment. |

##### Updated endpoints

| Endpoint | Description |
| -------- | ----------- |
| [Retrieving all streams of a configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) | Documents `deleteConfig`; removes `targetDeleteSubscriptionEnabled` and `onTargetReappear`. |
| [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) | Documents `deleteConfig`; removes `targetDeleteSubscriptionEnabled` and `onTargetReappear`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-17" tags="improvement" %}

## AI Service - cursor-based pagination for agent logs and jobs

##### Overview

AI Service now supports cursor-based pagination for agent request and session listing and search, and for job listing and search. Clients can use the `next` and `prev` query parameters together with the `X-Next-Cursor` and `X-Prev-Cursor` response headers to navigate large result sets without relying on deep offset pagination.

Offset pagination with `pageNumber` and `pageSize` remains supported. In cursor mode, `pageNumber` is ignored, `X-Total-Count` is not calculated or returned, and requests that send both `next` and `prev` return `400`. When no sort is provided, results default to `_id:ASC`; when a sort is provided, `_id:ASC` is appended as a tie-breaker.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Listing agent requests](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-requests) | Added support for `next` and `prev` cursor parameters and `X-Next-Cursor` and `X-Prev-Cursor` response headers for stable next and previous page navigation. |
| [Searching agent requests](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#post-ai-service-tenant-agentic-logs-requests-search) | Added support for `next` and `prev` cursor parameters and `X-Next-Cursor` and `X-Prev-Cursor` response headers for stable next and previous page navigation. |
| [Listing agent sessions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-sessions) | Added support for `next` and `prev` cursor parameters and `X-Next-Cursor` and `X-Prev-Cursor` response headers for stable next and previous page navigation. |
| [Searching agent sessions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#post-ai-service-tenant-agentic-logs-sessions-search) | Added support for `next` and `prev` cursor parameters and `X-Next-Cursor` and `X-Prev-Cursor` response headers for stable next and previous page navigation. |
| [Listing available jobs](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/job#get-ai-service-tenant-jobs) | Added support for `next` and `prev` cursor parameters and `X-Next-Cursor` and `X-Prev-Cursor` response headers for stable next and previous page navigation. |
| [Searching jobs](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/job#post-ai-service-tenant-jobs-search) | Added support for `next` and `prev` cursor parameters and `X-Next-Cursor` and `X-Prev-Cursor` response headers for stable next and previous page navigation. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-09-16" tags="major-change" %}

## Supplier Service - removal of deprecated endpoints

##### Overview

The Supplier Service has reached End of Life and is no longer available. All previously deprecated endpoints are now removed ([Supplier Service - deprecation](https://developer.emporix.io/changelog/2026/readme#supplier-service-deprecation)).

{% hint style="danger" %}
The Supplier Service and all of its endpoints are no longer available.
{% endhint %}

##### Removed endpoints

| Endpoint | Description |
| --- | --- |
| Retrieving all suppliers | Endpoint removed. The `GET /supplier/{tenant}/suppliers` operation is no longer available. |
| Creating a supplier | Endpoint removed. The `POST /supplier/{tenant}/suppliers` operation is no longer available. |
| Retrieving a supplier | Endpoint removed. The `GET /supplier/{tenant}/suppliers/{supplierId}` operation is no longer available. |
| Updating a supplier | Endpoint removed. The `PUT /supplier/{tenant}/suppliers/{supplierId}` operation is no longer available. |
| Partially updating a supplier | Endpoint removed. The `PATCH /supplier/{tenant}/suppliers/{supplierId}` operation is no longer available. |
| Deleting a supplier | Endpoint removed. The `DELETE /supplier/{tenant}/suppliers/{supplierId}` operation is no longer available. |
| Retrieving all product-supplier relations | Endpoint removed. The `GET /supplier/{tenant}/PSRelations` operation is no longer available. |
| Creating a product-supplier relation | Endpoint removed. The `POST /supplier/{tenant}/PSRelations` operation is no longer available. |
| Retrieving a product-supplier relation | Endpoint removed. The `GET /supplier/{tenant}/PSRelations/{psRelationId}` operation is no longer available. |
| Updating a product-supplier relation | Endpoint removed. The `PUT /supplier/{tenant}/PSRelations/{psRelationId}` operation is no longer available. |
| Deleting a product-supplier relation | Endpoint removed. The `DELETE /supplier/{tenant}/PSRelations/{psRelationId}` operation is no longer available. |
| Retrieving a product-supplier relation by product ID and site code | Endpoint removed. The `GET /supplier/{tenant}/PSRelations/{productId}/{siteCode}` operation is no longer available. |
| Updating a product-supplier relation by product ID and site code | Endpoint removed. The `PUT /supplier/{tenant}/PSRelations/{productId}/{siteCode}` operation is no longer available. |
| Deleting a product-supplier relation by product ID and site code | Endpoint removed. The `DELETE /supplier/{tenant}/PSRelations/{productId}/{siteCode}` operation is no longer available. |
| Searching product-supplier relations | Endpoint removed. The `POST /supplier/{tenant}/PSRelations/search` operation is no longer available. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-16" tags="major-change" %}

## Pick-pack Service - removal of deprecated endpoints

##### Overview

All previously deprecated endpoints are now removed ([Pick-pack Service - service deprecation](https://developer.emporix.io/changelog/2026/readme#pick-pack-service-service-deprecation)).

{% hint style="danger" %}
The Pick-pack Service has reached End of Life and is no longer available.
{% endhint %}

##### Removed endpoints

| Endpoint | Description |
| --- | --- |
| Finishing an order | Endpoint removed. The `POST /pick-pack/{tenant}/orders/{orderId}/finish` operation is no longer available. |
| Retrieving all order cycles | Endpoint removed. The `GET /pick-pack/{tenant}/orderCycles` operation is no longer available. |
| Retrieving a packlist | Endpoint removed. The `GET /pick-pack/{tenant}/orders` operation is no longer available. |
| Retrieving an order | Endpoint removed. The `GET /pick-pack/{tenant}/orders/{orderId}` operation is no longer available. |
| Updating an order | Endpoint removed. The `PATCH /pick-pack/{tenant}/orders/{orderId}` operation is no longer available. |
| Adding an assignee to an order | Endpoint removed. The `POST /pick-pack/{tenant}/orders/{orderId}/assignees` operation is no longer available. |
| Deleting an assignee from an order | Endpoint removed. The `DELETE /pick-pack/{tenant}/orders/{orderId}/assignees/{assigneeId}` operation is no longer available. |
| Updating packaging products for an order | Endpoint removed. The `PUT /pick-pack/{tenant}/orders/{orderId}/packaging` operation is no longer available. |
| Creating a new packing event | Endpoint removed. The `POST /pick-pack/{tenant}/events` operation is no longer available. |
| Retrieving all events | Endpoint removed. The `GET /pick-pack/{tenant}/events` operation is no longer available. |
| Triggering an order recalculation | Endpoint removed. The `POST /pick-pack/{tenant}/jobs/recalculations` operation is no longer available. |
| Retrieving a job | Endpoint removed. The `GET /pick-pack/{tenant}/jobs/recalculations/{jobId}` operation is no longer available. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-16" tags="new-feature" %}

## Customer Segments Service - IAM group assignments

##### Overview

You can now assign IAM groups to customer segments. The new Customer Segments Service endpoints let you create, retrieve, search, and remove group assignments. Customers inherit segment membership through their IAM group assignments, in addition to direct customer assignments. 

Retrieving own customer segments returns the authenticated customer's active segments. That list includes segments assigned through groups that are not bound to a legal entity, and through groups bound to the customer's current legal entity.

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving own customer segments](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/segments#get-customer-segment-tenant-segments-me) | Returns active segments assigned directly to the authenticated customer and segments assigned through the customer's IAM groups. |
| [Retrieving all group assignments for a customer segment](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/groups-assignments#get-customer-segment-tenant-segments-segmentid-groups) | Returns all IAM group assignments for a customer segment. |
| [Searching with parameters for group assignments](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/groups-assignments#post-customer-segment-tenant-segments-segmentid-groups-search) | Returns IAM group assignments that match the provided search criteria. |
| [Retrieving a group assignment for a customer segment](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/groups-assignments#get-customer-segment-tenant-segments-segmentid-groups-groupid) | Returns an IAM group assignment for a specified group and customer segment. |
| [Upserting a group assignment for a customer segment](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/groups-assignments#put-customer-segment-tenant-segments-segmentid-groups-groupid) | Creates or updates an IAM group assignment. Only groups with `userType` `CUSTOMER` can be assigned. |
| [Removing a group from a customer segment](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-segments/api-reference/groups-assignments#delete-customer-segment-tenant-segments-segmentid-groups-groupid) | Removes an IAM group assignment from a customer segment. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-09-15" tags="improvement" %}

## Audit Logs (Changelog) Service - quote and site history

##### Overview

The Audit Logs (Changelog) Service now records change history for quotes and sites. Filter results with `entity:quote` or `entity:site` in the `q` parameter. For quotes, `entityId` is the quote ID. For sites, `entityId` is the site code.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving logs](https://developer.emporix.io/api-documentation/api-guides/utilities/audit-logs-changelog/api-reference/changelogs) | Returns change history for `quote` and `site` entities in addition to the previously supported types. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-09-14" tags="improvement" %}

## Webhook Service - new location events

##### Overview

The Webhook Service now emits events when a location is created, updated, or deleted.

##### Added events

| Event | Description |
| --- | --- |
| `client-management.location-created` | The event is emitted when a location is created. |
| `client-management.location-updated` | The event is emitted when a location is updated. |
| `client-management.location-deleted` | The event is emitted when a location is deleted. |

##### Known problems

There are no known problems.

##### Links

* [Events - Client Management](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/webhooks/webhook-events/events-client-management)

{% endupdate %}

{% update date="2026-09-14" tags="improvement" %}

## AI Service - prompt and completion tokens on agent logs

##### Overview

Agent request and session log responses now include `promptTokens` and `completionTokens`. These fields expose cumulative LLM token usage for a single request and the rolled-up totals for a session.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Listing agent requests](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-requests) | The response now includes `promptTokens` and `completionTokens`. |
| [Retrieving agent request by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-requests-requestid) | The response now includes `promptTokens` and `completionTokens`. |
| [Searching agent requests](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#post-ai-service-tenant-agentic-logs-requests-search) | The response now includes `promptTokens` and `completionTokens`. |
| [Listing agent sessions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-sessions) | The response now includes `promptTokens` and `completionTokens`. |
| [Retrieving agent session by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#get-ai-service-tenant-agentic-logs-sessions-sessionid) | The response now includes `promptTokens` and `completionTokens`. |
| [Searching agent sessions](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-logs#post-ai-service-tenant-agentic-logs-sessions-search) | The response now includes `promptTokens` and `completionTokens`. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-09-14" tags="new-feature" %}

## Import Service - stream order and run plans

##### Overview

The Import Service API now returns the computed run order of a configuration's streams, together with each stream's prerequisites. Triggering a run accepts an optional `streamIds` list so you can run only selected streams. Omit `streamIds` to run every stream in the configuration, which remains the default.

{% hint style="danger" %}
This functionality is in preview mode - some of the features may not be fully operational yet.
{% endhint %}

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving the stream run order](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-stream-order) | Retrieves stream names in run order and the prerequisite streams for each. Use this endpoint rather than calculating the order yourself. Mapping transformations can change the order at run time. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Triggering an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-configs-configid-runs) | Accepts an optional `streamIds` list to run only those streams. Send stream IDs, not names. The service rejects an empty list, a plan with no streams from the configuration, and streams that cannot produce data without their parent. Listed streams still run in the computed stream order. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-09-10" tags="new-feature" %}

## Media Service - JSON Patch for assets

##### Overview

The Media Service now supports partial updates of assets with JSON Patch documents that follow RFC 6902. You can change fields such as `refIds` without replacing the full asset or re-uploading a `BLOB` file. The `type` and `access` fields remain immutable. The `AGENT` reference type is now documented for private assets.

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Partially updating an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#patch-media-tenant-assets-assetid) | Applies RFC 6902 operations to an asset. Use `/refIds/-` to append one reference and keep the existing list. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#post-media-tenant-assets) | The `refIds.type` field now documents the `AGENT` type. Private assets can be linked to `AGENT`. |
| [Updating an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#put-media-tenant-assets-assetid) | The `refIds.type` field now documents the `AGENT` type. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-10" tags="improvement" %}

## AI Service - reuse of chat attachments

##### Overview

You can assign an existing media asset to an agent. Send `attachmentId` instead of a file on the attachments endpoint. Callers with the `ai.agentexecution_manage` scope can assign any existing media asset to the path `agentId`. The asset does not have to belong to the session. Callers with only the `ai.agentexecution_manage_own` scope can assign an attachment that already belongs to the session. AI Service adds an `AGENT` reference on the media asset. The response is `200` and includes the attachment `id` and the `sessionId` to send on later chat requests.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Uploading attachment](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-agentid-attachments) | Accepts `attachmentId` to assign existing media to the target `agentId`. Callers with `ai.agentexecution_manage` can assign any media asset. Callers with only `ai.agentexecution_manage_own` can assign an attachment that already belongs to the session. The response is `200` and includes `id` and `sessionId`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-09" tags="improvement" %}

## AI Service - commerce event trigger `eventScopes`

##### Overview

The AI Service API now supports optional `eventScopes` on `commerce_events` agent triggers. When you set this field, AI Service obtains an Emporix token with the listed IAM scopes and forwards it as `emporix-token` when the agent runs from a commerce event. When you omit the field or leave it empty, the agent does not receive `emporix-token`. Each listed scope must be one the caller is allowed to grant.

##### Updated types

| Type | Description |
| --- | --- |
| AgentTrigger | Added optional `eventScopes` field for the `commerce_events` trigger variant. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid) | Response can now include `config.eventScopes` for `commerce_events` triggers. |
| [Listing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents) | Response can now include `config.eventScopes` for `commerce_events` triggers. |
| [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search) | Response can now include `config.eventScopes` for `commerce_events` triggers. |
| [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | Request payload now supports optional `eventScopes` on `commerce_events` trigger configuration. |
| [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | Request payload now supports optional `eventScopes` on `commerce_events` trigger configuration. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-07" tags="improvement" %}

## AI Service - automatic agent disablement after consecutive configuration failures

##### Overview

When an agent repeatedly fails due to configuration errors, AI Service disables it after 10 consecutive configuration failures. AI Service sends an email with details about the disabled agent to the tenant email address configured for the tenant.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Starting agent chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat) | Repeated failures can disable the agent and trigger a tenant notification email. |
| [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) | Repeated failures can disable the agent and trigger a tenant notification email. |
| [Starting agent async chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-async) | Repeated failures can disable the agent and trigger a tenant notification email. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-04" tags="improvement" %}

## Indexing Service - BatteryIncluded credential validation

##### Overview

Creating or updating a `BATTERY_INCLUDED` configuration now validates `indexName` and `writeKey` before the configuration is saved. Product reindex also validates stored BatteryIncluded credentials before a reindex job is created. Invalid credentials return `400`. If credential validation is temporarily unavailable, the request returns `502`. Failed validation leaves configuration and reindex job state unchanged.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a new configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#post-indexing-tenant-configurations) | Validates BatteryIncluded credentials before storing the configuration. |
| [Updating configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#put-indexing-tenant-configurations-provider) | Validates BatteryIncluded credentials before updating the configuration. |
| [Creating a reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) | Validates stored BatteryIncluded credentials before creating a product reindex job. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-09-02" tags="improvement" %}

## Schema Service - support for `VENDOR_LOCATION` schema type

##### Overview

The Schema Service now supports the `VENDOR_LOCATION` schema type. You can create mixin schemas and references for vendor locations, and filter schemas and references by this type.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) | The `types` field now accepts the `VENDOR_LOCATION` schema type. |
| [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id) | The `types` field now accepts the `VENDOR_LOCATION` schema type. |
| [Updating types of a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/type#put-schema-tenant-schemas-id-types) | The list of assigned types now accepts the `VENDOR_LOCATION` schema type. |
| [Retrieving all schemas](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas) | The `type` query parameter accepts `VENDOR_LOCATION`. |
| [Creating a reference](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/reference#post-schema-tenant-references) | The `types` field now accepts the `VENDOR_LOCATION` schema type. |
| [Updating a reference](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/reference#put-schema-tenant-references-id) | The `types` field now accepts the `VENDOR_LOCATION` schema type. |
| [Retrieving all references](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/reference#get-schema-tenant-references) | The `type` query parameter accepts `VENDOR_LOCATION`. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-09-01" tags="new-feature" %}

## Import Service - schedule removal and run `origin`

##### Overview

You can now remove a configuration's schedule. Triggering a run accepts an optional `origin` so run history identifies which system started the run. Scheduling an import job now documents `400` and `404` responses.

{% hint style="danger" %}
This functionality is in preview mode - some of the features may not be fully operational yet.
{% endhint %}

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Removing a schedule](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/schedules#delete-importtool-tenant-configs-configid-schedule) | Removes the schedule for a configuration. The request is idempotent and returns `204` even when no schedule exists. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Scheduling an import job](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/schedules#put-importtool-tenant-configs-configid-schedule) | Documents `400` when the `cron` expression or `timezone` value is invalid, and `404` when the configuration does not exist. |
| [Triggering an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-configs-configid-runs) | Accepts an optional `origin` field that identifies what requested the run. |
| [Retrieving run history](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-configs-configid-runs) | Run entries include `origin`. |
| [Retrieving a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) | Run details include `origin`. |
| [Retrying the failed records of a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-retry) | The new run includes `origin`. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-08-31" tags="new-feature" %}

## Audit Logs (Changelog) Service - query API

##### Overview

The Audit Logs (Changelog) Service is now available. It provides a query API for tenant-wide change history of platform entities such as orders, customers, companies, products, segments, groups, coupons and custom entities.

{% hint style="danger" %}
This functionality is in preview mode - some of the features may not be fully operational yet.

If you have any questions, contact the [Emporix Support Team](mailto:support@emporix.com) or post directly in the [Community](https://community.emporix.io/) 
{% endhint %}

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving logs](https://developer.emporix.io/api-documentation/api-guides/utilities/audit-logs-changelog/api-reference/changelogs#get-changelog-tenant-changelogs) | Retrieves a paginated list of changed entries. Filter by entity, document ID, change type, actor, time range, and related entities with the `q` parameter. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-31" tags="major-change" %}

## SEPA Export Service - removal of deprecated endpoints

##### Overview

The SEPA Export Service has reached End of Life and is no longer available. All previously deprecated endpoints are now removed ([SEPA Export Service - deprecation](https://developer.emporix.io/changelog/2026/readme#sepa-export-service-deprecation)).

{% hint style="danger" %}
The SEPA Export Service and all of its endpoints are no longer available.
{% endhint %}

##### Removed endpoints

| Endpoint | Description |
| --- | --- |
| Retrieving a SEPA Export file by ID for tenant | Endpoint removed. The `GET /sepa-export/{tenant}/files/{fileId}` operation is no longer available. |
| Retrieving a list of export jobs | Endpoint removed. The `GET /sepa-export/{tenant}/jobs` operation is no longer available. |
| Creating a new export job | Endpoint removed. The `POST /sepa-export/{tenant}/jobs` operation is no longer available. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-26" tags="new-feature" %}

## Import Service - analytics and failed-record retry

##### Overview

The Import Service API now provides aggregated import statistics, dashboard job groups, tenant health thresholds, and tenant import limits. You can also retry only the failed records from an earlier run. Configuration, stream, and run responses now document the current service schemas.

{% hint style="danger" %}
This functionality is in preview mode - some of the features may not be fully operational yet.
{% endhint %}

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving import statistics](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/analytics#get-importtool-tenant-stats) | Returns aggregated import metrics, time series, stream health, failing streams, errors, and stream changes for a selected time window. |
| [Retrieving job groups](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/analytics#get-importtool-tenant-dashboard-job-groups) | Returns tenant job groups used to scope import analytics. |
| [Retrieving the tenant's health thresholds](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/analytics#get-importtool-tenant-settings-health-thresholds) | Returns tenant health thresholds and the built-in defaults used to determine stream health. |
| [Retrieving import limits](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/license#get-importtool-tenant-license) | Returns tenant limits for imported records, concurrent imports, batch size, and workers. |
| [Retrying the failed records of a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-retry) | Starts a new run that processes only records that failed in an earlier run. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving all import configurations](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/configurations#get-importtool-tenant-configs) | Responses include `aiEnabled`, `version`, `healthThresholds`, and `createdBy`. The `aiEnabled` field replaces `deltaEnabled` in the documented schema. |
| [Retrieving an import configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/configurations#get-importtool-tenant-configs-id) | Responses include `aiEnabled`, `version`, `healthThresholds`, and `createdBy`. The `aiEnabled` field replaces `deltaEnabled` in the documented schema. |
| [Retrieving all streams of a configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) | Responses include delta-import, composite-key, discriminator, target reappearance, health-threshold, and creation metadata fields. |
| [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) | Responses include delta-import, composite-key, discriminator, target reappearance, health-threshold, and creation metadata fields. |
| [Triggering an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-configs-configid-runs) | Responses include retry, force, dry-run, cancellation, and dry-run sample metadata. |
| [Retrieving run history](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-configs-configid-runs) | Run entries include retry, force, dry-run, cancellation, and dry-run sample metadata. |
| [Retrieving a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) | Run details include retry, force, dry-run, cancellation, and dry-run sample metadata. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-21" tags="improvement" %}

## AI Service - import job `details`

##### Overview

Import responses and stored import jobs now include per-entity `details`. Each detail has a `code` for localization, plus optional `objectId`, `objectName`, and `message`. `state` can be `FAILED` when a single entity upsert fails without aborting the rest of the import.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Importing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/import-export#post-ai-service-tenant-agentic-agents-import) | Summary entities include `details` and can return `state: FAILED`. |
| [Listing available jobs](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/job#get-ai-service-tenant-jobs) | Import job `importResult.summary` entities include `details`. |
| [Searching jobs](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/job#post-ai-service-tenant-jobs-search) | Import job `importResult.summary` entities include `details`. |
| [Retrieving available job](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/job#get-ai-service-tenant-jobs-jobid) | Import job `importResult.summary` entities include `details`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-20" tags="new-feature" %}

## AI Service - dynamic MCP servers

##### Overview

The MCP Server API accepts managed MCP servers with `type: dynamic` and inline `tools` that invoke Emporix cloud functions. Agents can attach those servers with `type: dynamic`, optionally restricting the attachment to a subset of tool names.

{% hint style="danger" %}
This functionality is in preview mode - some of the features may not be fully operational yet.
{% endhint %}

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Listing MCP servers](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#get-ai-service-tenant-agentic-mcp-servers) | Responses can include dynamic MCP servers with `type: dynamic` and inline `tools`. |
| [Searching MCP servers](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#post-ai-service-tenant-agentic-mcp-servers-search) | Responses can include dynamic MCP servers with `type: dynamic` and inline `tools`. |
| [Retrieving MCP server by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#get-ai-service-tenant-agentic-mcp-servers-mcpserverid) | Returns dynamic MCP servers with `type: dynamic` and inline `tools`. |
| [Upserting MCP server](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#put-ai-service-tenant-agentic-mcp-servers-mcpserverid) | Accepts preview `type: dynamic` with `tools` that reference Automation functions. Validates each `functionId` when the server is enabled. |
| [Partially updating MCP server](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/mcp-server#patch-ai-service-tenant-agentic-mcp-servers-mcpserverid) | Supports partial updates to dynamic MCP server fields, including `tools`. |
| [Upserting an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | Accepts `mcpServers` entries with `type: dynamic`, `mcpServer.id`, and optional `tools`. |
| [Partially updating an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | Accepts `mcpServers` entries with `type: dynamic`, `mcpServer.id`, and optional `tools`. |
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid) | Returns dynamic MCP attachments. `expand=mcpServer` hydrates the MCP server document. |
| [Listing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents) | Returns dynamic MCP attachments. |
| [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search) | Returns dynamic MCP attachments. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-18" tags="new-feature" %}

## Customer Service - password migration retention and bulk customer import

##### Overview

Customer Service now supports password migration for imported customer accounts. You can retrieve, configure, and remove a tenant-level password migration retention window, and import customers in bulk with either a native `passwordHash` or a `legacyAuth` payload. Customers imported with `legacyAuth` can keep their existing passwords; on first successful login the password is verified with the legacy algorithm and silently rehashed to the Emporix native format.

{% hint style="info" %}
Importing customers with `legacyAuth` requires an active password migration retention configuration. Provide exactly one of `passwordHash` or `legacyAuth` for each imported account.
{% endhint %}

##### New endpoints

| Endpoint                                                                                                                                                                                                                                                             | Description                                                                                                                          |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| [Retrieving password migration retention configuration](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/import-and-migration#get-customer-tenant-config-password-migration-retention)                   | Returns the tenant password migration retention configuration, or `404` when none is set.                                            |
| [Configuring password migration retention](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/import-and-migration#post-customer-tenant-config-password-migration-retention)                                 | Creates or updates the tenant password migration retention configuration, including `retentionEndDate` and optional `emailReminderDate`. |
| [Removing password migration retention configuration](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/import-and-migration#delete-customer-tenant-config-password-migration-retention)                   | Removes the password migration retention configuration when no accounts with `legacyAuth` remain.                                    |
| [Importing customers in bulk](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/import-and-migration#post-customer-tenant-customers-import)                                                                  | Imports up to 200 customers in one request, with either native `passwordHash` or `legacyAuth` credentials.                           |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-17" tags="new-feature" %}
<!-- emporix-ai-buddy:changelog:COP-6126 -->

## Sequential ID Service - custom site path placeholders

##### Overview

Sequential ID Service now supports custom placeholders that resolve from site data when a `nextId` request includes `siteCode`. Use `sitePath` to point at a field from [Retrieving a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#get-site-tenant-sites-sitecode) or [Retrieving site mixins](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/mixins#get-site-tenant-sites-sitecode-mixins), for example `mixins.customConfig.region`. This makes site-specific prefixes possible without supplying the placeholder in the `nextId` request.

Placeholder definitions also accept optional `arrayLimit` and `delimiter` properties for array values. Placeholder names on a schema must start and end with `__`. Request-supplied placeholder values still take precedence. Built-in placeholders (`__year__`, `__month__`, `__day__`, `__hour__`, `__minute__`, `__second__`, and `__country__`) keep their current behavior.

##### Updated endpoints

| Endpoint | Description |
|----------|-------------|
| [Creating a sequence schema](https://developer.emporix.io/api-documentation/api-guides/utilities/sequential-id/api-reference/sequential-ids-management#post-sequential-id-tenant-schemas) | Accepts optional `sitePath`, `arrayLimit`, and `delimiter` on placeholder definitions. The service validates `sitePath` against the Site schema, except for `mixins.*` paths, which are format-validated only. |
| [Retrieving all sequence schemas](https://developer.emporix.io/api-documentation/api-guides/utilities/sequential-id/api-reference/sequential-ids-management#get-sequential-id-tenant-schemas) | Returns the new placeholder properties when they are defined on a schema. |
| [Retrieving a sequence schema](https://developer.emporix.io/api-documentation/api-guides/utilities/sequential-id/api-reference/sequential-ids-management#get-sequential-id-tenant-schemas-schemaid) | Returns the new placeholder properties when they are defined on a schema. |
| [Creating a nextId for a sequence schema type](https://developer.emporix.io/api-documentation/api-guides/utilities/sequential-id/api-reference/sequential-ids-management#post-sequential-id-tenant-schemas-types-schematype-nextid) | Resolves custom `sitePath` placeholders from [Retrieving a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#get-site-tenant-sites-sitecode) or [Retrieving site mixins](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/mixins#get-site-tenant-sites-sitecode-mixins) when `siteCode` is provided. |
| [Creating nextIds for sequence schema types](https://developer.emporix.io/api-documentation/api-guides/utilities/sequential-id/api-reference/sequential-ids-management#post-sequential-id-sequenceschemabatch-nextids) | Resolves custom `sitePath` placeholders from [Retrieving a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#get-site-tenant-sites-sitecode) or [Retrieving site mixins](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/mixins#get-site-tenant-sites-sitecode-mixins) when `siteCode` is provided. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-13" tags="improvement" %}
<!-- emporix-ai-buddy:changelog:COP-6223 -->
## Indexing Service - BatteryIncluded site-aware availability

##### Overview

BatteryIncluded site-aware product data now includes availability for sites that do not have any prices. This change ensures that `productSiteAware.availability` remains exposed when a product has site availability but no site price, which helps integrations link unavailable or no-longer-sold products to newer versions. This change affects only BatteryIncluded output and does not change webhook payloads or Algolia data.

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-12" tags="new-feature, improvement" %}
<!-- emporix-ai-buddy:changelog:COP-6177 -->

## Webhook Service - multi-target HTTP event configuration

##### Overview

Webhook Service now supports multiple `eventsConfiguration` entries for the same event type in HTTP webhook configs. Each entry can have its own stable `id`, optional `filter`, and optional `excludedFields`, which lets API clients manage event-specific HTTP targets independently through the existing config API.

The `GET`, `POST`, `PUT`, and `PATCH` config endpoints now expose and accept these fields. The service assigns entry IDs on write, keeps `secretKey` write-only, validates `filter` as JsonPath, and preserves the difference between `excludedFields: null` and `excludedFields: []`.

##### Updated endpoints

| Endpoint | Description |
|----------|-------------|
| [Creating a single webhook config](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/config#post-webhook-tenant-config) | HTTP webhook configs now accept multiple `eventsConfiguration` entries for the same event type, with optional `filter` and `excludedFields`. |
| [Updating a single webhook config](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/config#put-webhook-tenant-config-code) | The endpoint now preserves or assigns per-entry `id` values and accepts the new `filter` and `excludedFields` fields. |
| [Retrieving a webhook config](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/config#get-webhook-tenant-config-code) | HTTP event configuration entries now return `id`, `filter`, and `excludedFields`, while `secretKey` remains hidden behind `secretKeyExists`. |
| [Partially updating a webhook config](https://developer.emporix.io/api-documentation/api-guides/webhooks/webhook-service/api-reference/config#patch-webhook-tenant-config-code) | PATCH operations can now address HTTP event configuration entries by entry `id`, including updates to `destinationUrl`, `secretKey`, `headers`, `filter`, and `excludedFields`. Legacy event-type-based PATCH paths still work when only one entry exists for the event type and return `409` when multiple entries exist. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-11" tags="major-change" %}

## AI Service - removal of `support` agent type

##### Overview

The `support` value is removed from the agent `type` enum. Existing support agents and predefined support templates were already migrated to `generic`.

{% hint style="info" %}
Migration has already been applied for existing tenants. Agents formerly stored with `type: support` were converted to `generic`.
{% endhint %}

##### Updated endpoints

| Endpoint                                                                                                                                                                                    | Description                                                                 |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid)        | Returned `type` is one of `generic`, `complaint`, or `anti_fraud`.          |
| [Listing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents)                        | Returned `type` is one of `generic`, `complaint`, or `anti_fraud`.          |
| [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search)              | Returned `type` is one of `generic`, `complaint`, or `anti_fraud`.          |
| [Listing available agent templates](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-template#get-ai-service-tenant-agentic-templates) | Template `type` no longer includes `support`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-10" tags="improvement" %}

## AI Service - `baseProvider` for self-hosted LLMs

##### Overview

Self-hosted LLM configurations (`self_hosted_ollama` and `self_hosted_vllm`) now support an optional `baseProvider` property on `llmConfig`.
Use `OPENAI`, `GOOGLE`, or `ANTHROPIC` to indicate which cloud LLM provider API the self-hosted endpoint is compatible with, so the service
can apply the correct request and response conventions. The property is ignored for non–self-hosted providers.

##### Updated endpoints

| Endpoint                                                                                                                                                                                    | Description                                                              |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| [Upserting an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid)            | Accepts optional `llmConfig.baseProvider` for self-hosted LLM providers. |
| [Partially updating an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | Accepts optional `llmConfig.baseProvider` for self-hosted LLM providers. |
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid)        | Returns `llmConfig.baseProvider` when set for a self-hosted LLM.         |
| [Listing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents)                        | Returns `llmConfig.baseProvider` when set for a self-hosted LLM.         |
| [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search)              | Returns `llmConfig.baseProvider` when set for a self-hosted LLM.         |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-10" tags="improvement" %}
## AI Service - Slack collaboration config and predefined agent migration
##### Overview

Slack native tool configuration now documents inbound-routing fields aligned with MS Teams: `defaultInboundAgentId` and `allowedOperations`. These fields are currently in preview mode. They control which agent handles the first inbound Slack message when no conversation routing context exists yet, and which collaboration operations the tool exposes.

Existing tenants were migrated to this model. Predefined agents are represented by three agent types — `support`, `complaint`, and `anti_fraud` — on the generic Slack/Teams collaboration runtime. Slack tools received `allowedOperations` and `defaultInboundAgentId` where missing. Live Slack channel routing was backfilled into communication conversation contexts. Complaint and anti-fraud agents collaborate with specialist categorization/scoring and audit agents; legacy collaboration agents are disabled.

{% hint style="danger" %}
Slack `defaultInboundAgentId` and `allowedOperations` are in preview mode - some of the features may not be fully operational yet.
{% endhint %}

{% hint style="info" %}
Migration has already been applied for existing tenants. New tenants receive the updated predefined-agent and Slack tool setup by default.
{% endhint %}

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#put-ai-service-tenant-agentic-tools-toolid) | Slack preview `config.defaultInboundAgentId` and `config.allowedOperations`. |
| [Listing tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#get-ai-service-tenant-agentic-tools) | Slack tool responses can include preview `config.defaultInboundAgentId` and `config.allowedOperations`. |
| [Retrieving tool by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#get-ai-service-tenant-agentic-tools-toolid) | Slack tool responses can include preview `config.defaultInboundAgentId` and `config.allowedOperations`. |
| [Upserting an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | `nativeTools[].allowedOperations` override applies to Slack (preview) as well as MS Teams. |
| [Partially updating an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | `nativeTools[].allowedOperations` override applies to Slack (preview) as well as MS Teams. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-07" tags="new-feature, improvement" %}
<!-- emporix-ai-buddy:changelog:COP-6152 -->

## Schema Service - cursor-based pagination for custom instances

##### Overview

Schema Service now supports cursor-based pagination for custom instance listing and search. Clients can use the `next` and `prev` query parameters together with the `X-Next-Cursor` and `X-Prev-Cursor` response headers to navigate large result sets without relying on deep offset pagination.

Offset pagination with `pageNumber` and `pageSize` remains supported. In cursor mode, `pageNumber` is ignored, `X-Total-Count` is not calculated or returned, and requests that send both `next` and `prev` return `400`. The service also now applies deterministic sorting to all custom instance list queries by defaulting to `_id:ASC` when no sort is provided and appending `_id:ASC` as a tie-breaker when a sort is provided.

##### Updated endpoints

| Endpoint | Description |
|----------|-------------|
| [Retrieving custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances) | Added support for `next` and `prev` cursor parameters and `X-Next-Cursor` and `X-Prev-Cursor` response headers for stable next and previous page navigation. |
| [Searching custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances-search) | Added support for `next` and `prev` cursor parameters and `X-Next-Cursor` and `X-Prev-Cursor` response headers for stable next and previous page navigation. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-08-03" tags="new-feature" %}

## Schema Service - `precision` for `DECIMAL` attributes

##### Overview

Schema attributes of type `DECIMAL` now support an optional `precision` property that defines the allowed decimal step for attribute values. You can set `-1` for no precision constraint, or a positive step such as `0.1`, `0.01`, or `0.001`. When omitted for a `DECIMAL` attribute, the default precision `0.01` applies. For array attributes, provide `precision` when `arrayType.type` is `DECIMAL`.

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) | Accepts `precision` on `DECIMAL` attributes in the request. |
| [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id) | Accepts `precision` on `DECIMAL` attributes in the request. |
| [Retrieving a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas-id) | Returns `precision` for `DECIMAL` attributes in the response. |
| [Retrieving all schemas](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas) | Returns `precision` for `DECIMAL` attributes in the response. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-07-31" tags="new-feature" %}

## Import Service - operational API for import runs

{% hint style="danger" %}
This functionality is in preview mode - some of the features may not be fully operational yet.
{% endhint %}

##### Overview

The Import Service API is now available for importing external master data into Emporix. A configuration groups one or more streams; each stream extracts from a source connection, maps fields to an Emporix target type, and upserts idempotently. Imports run asynchronously and stream per-stream progress over Server-Sent Events (SSE).

This release covers the operational surface available with the `importtool.import_trigger` scope: reading configurations and streams, scheduling and triggering runs, monitoring and cancelling runs, and searching imported records. Administrative operations that create or change configurations, connections, streams, and mappings require the `importtool.import_manage` scope.

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Retrieving all import configurations](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/configurations#get-importtool-tenant-configs) | Returns all import configurations defined for the tenant. |
| [Retrieving an import configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/configurations#get-importtool-tenant-configs-id) | Returns a single import configuration by its identifier. |
| [Retrieving all streams of a configuration](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-configs-configid-streams) | Returns the streams belonging to a configuration, ordered by sequence. |
| [Retrieving a stream](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/streams#get-importtool-tenant-streams-id) | Returns a single stream by its identifier, including resolved target types. |
| [Retrieving a schedule](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/schedules#get-importtool-tenant-configs-configid-schedule) | Returns the cron schedule for a configuration, or `204` when none is set. |
| [Scheduling an import job](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/schedules#put-importtool-tenant-configs-configid-schedule) | Creates or updates the cron schedule that runs a configuration automatically. |
| [Triggering an import run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-configs-configid-runs) | Starts an import run in `FULL` or `DELTA` mode, with an optional `dryRun`. |
| [Retrieving run history](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-configs-configid-runs) | Returns the run history for a configuration, most recent first. |
| [Retrieving a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid) | Returns a run's status together with its per-stream progress. |
| [Streaming run progress](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-events) | Streams run progress as Server-Sent Events (`snapshot`, `stream`, and final `run`). |
| [Cancelling a run](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#post-importtool-tenant-runs-runid-cancel) | Requests cancellation of an active run; `force=true` stops the run immediately. |
| [Retrieving run errors](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/runs#get-importtool-tenant-runs-runid-errors) | Returns the errors recorded during a run, paginated. |
| [Retrieving imported data types](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/data#get-importtool-tenant-data-types) | Returns the distinct target types that currently hold imported records. |
| [Searching imported records](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/data#get-importtool-tenant-data-records) | Searches imported records of a given type with an optional `search` filter on the natural key. |
| [Searching a stream's imported records](https://developer.emporix.io/api-documentation/api-guides/utilities/import-service/api-reference/data#get-importtool-tenant-data-streams-streamid-records) | Searches the imported records produced by a specific stream with an optional `search` filter. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-07-31" tags="new-feature" %}

## AI Service - `ORDER` support for `rag_emporix` tools

##### Overview

The `rag_emporix` native tool type now accepts `ORDER` as a predefined `entityType` alongside `PRODUCT` and custom entity types. You can configure RAG tools to search and filter against order data in the vector index.

##### Updated endpoints

| Endpoint                                                                                                                                                                                     | Description                                                                 |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [Listing tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#get-ai-service-tenant-agentic-tools)                           | `entityType` of `rag_emporix` tools supports the predefined `ORDER` type. |
| [Searching tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#post-ai-service-tenant-agentic-tools-search)                  | `entityType` of `rag_emporix` tools supports the predefined `ORDER` type. |
| [Retrieving tool by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#get-ai-service-tenant-agentic-tools-toolid)             | `entityType` of `rag_emporix` tools supports the predefined `ORDER` type. |
| [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#put-ai-service-tenant-agentic-tools-toolid)                    | `entityType` of `rag_emporix` tools supports the predefined `ORDER` type. |
| [Partially updating tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#patch-ai-service-tenant-agentic-tools-toolid)         | `entityType` of `rag_emporix` tools supports the predefined `ORDER` type. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-07-31" tags="new-feature" %}

## Indexing Service - `ORDER` support for reindex jobs

##### Overview

Reindex jobs now support `ORDER` as an `entityType` alongside `PRODUCT` and custom schema types. You can trigger a full reindex of order entities and track progress through the existing reindex job endpoints.

##### Updated endpoints

| Endpoint                                                                                                                                                                                       | Description                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|
| [Creating a reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs)                       | Accepts `ORDER` as a valid `entityType`.         |
| [Retrieving reindex jobs](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#get-indexing-tenant-reindex-jobs)                        | Returns jobs with `entityType` set to `ORDER`.   |
| [Retrieving a reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#get-indexing-tenant-reindex-jobs-reindexjobid)          | Returns jobs with `entityType` set to `ORDER`.   |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-07-24" tags="improvement" %}
## Schema Service - mixin schema support for `Location` and `Availability`

##### Overview

Schema Service now supports `LOCATION` and `AVAILABILITY` as valid entity types for mixin schema creation and management. This allows you to define and maintain mixin schemas for location and availability entities through the Schema Service API instead of managing these schemas manually.

##### Updated endpoints

| Endpoint | Description |
|----------|-------------|
| [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) | Added support for `LOCATION` and `AVAILABILITY` in schema `types`. |
| [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-schemaid) | Added support for `LOCATION` and `AVAILABILITY` in schema `types`. |
| [Partially updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#patch-schema-tenant-schemas-schemaid) | Added support for `LOCATION` and `AVAILABILITY` in schema `types`. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-07-23" tags="new-feature" %}

## AI Service - managed OAuth configurations

##### Overview

{% hint style="danger" %}
This functionality is in preview mode - some of the features may not be fully operational yet.
{% endhint %}

The AI Service now provides dedicated OAuth configuration resources for self-hosted LLM authentication. You can create and manage reusable
OAuth 2.0 client-credentials configurations under `/agentic/oauths`, then reference them from agents through
`llmConfig.selfHostedParams.oauth`. Agent responses support `expand=oauth` to return the full configuration, and OAuth responses support
`expand=token` to expand the referenced client secret token.

Currently only the `client_credentials` grant type is supported. Deleting an OAuth configuration that is assigned to an agent requires the
`force` query parameter.

##### New endpoints

| Endpoint                                                                                                                                                                                               | Description                                                                           |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| [Listing OAuth configurations](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/oauth#get-ai-service-tenant-agentic-oauths)                     | Returns OAuth configurations for the tenant.                                          |
| [Searching OAuth configurations](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/oauth#post-ai-service-tenant-agentic-oauths-search)           | Searches OAuth configurations for the tenant.                                         |
| [Retrieving OAuth configuration by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/oauth#get-ai-service-tenant-agentic-oauths-oauthid)     | Returns a single OAuth configuration by ID.                                           |
| [Upserting OAuth configuration](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/oauth#put-ai-service-tenant-agentic-oauths-oauthid)            | Creates or replaces an OAuth configuration.                                           |
| [Partially updating OAuth configuration](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/oauth#patch-ai-service-tenant-agentic-oauths-oauthid) | Applies a partial update to an OAuth configuration.                                   |
| [Deleting OAuth configuration](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/oauth#delete-ai-service-tenant-agentic-oauths-oauthid)          | Deletes an OAuth configuration. Use `force=true` when it is still assigned to agents. |

##### Updated endpoints

| Endpoint                                                                                                                                                                                    | Description                                                                                 |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid)        | Supports `llmConfig.selfHostedParams.oauth` and `expand=oauth`.                             |
| [Listing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents)                        | Supports `llmConfig.selfHostedParams.oauth` and `expand=oauth`.                             |
| [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search)              | Supports `llmConfig.selfHostedParams.oauth` and `expand=oauth`.                             |
| [Upserting an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid)            | Accepts `llmConfig.selfHostedParams.oauth` as a reference to a managed OAuth configuration. |
| [Partially updating an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | Accepts `llmConfig.selfHostedParams.oauth` as a reference to a managed OAuth configuration. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-07-21" tags="new-feature" %}
## AI Service - agent conversation listing and MS Teams tools

##### Overview

The AI Service API now exposes preview endpoints for listing and searching agent conversations created during MS Teams collaboration flows. Responses include conversation identifiers, context references, linked agent and session IDs, and the timestamp of the last message.

The Tools API adds the preview `teams` native tool type for MS Teams collaboration. Tool configuration supports `teamId`, `tenantId`, `defaultInboundAgentId`, and `allowedOperations`. Agent upsert requests can assign native tools with optional per-agent `allowedOperations` overrides.

{% hint style="danger" %}
This functionality is in preview mode - some of the features may not be fully operational yet.
{% endhint %}

##### New endpoints

| Endpoint | Description |
| --- | --- |
| [Listing conversations](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/conversation#get-ai-service-tenant-agentic-conversations) | Returns agent conversations for the tenant. |
| [Searching conversations](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/conversation#post-ai-service-tenant-agentic-conversations-search) | Searches agent conversations for the tenant. |

##### Updated endpoints

| Endpoint | Description |
| --- | --- |
| [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#put-ai-service-tenant-agentic-tools-toolid) | Supports the preview `teams` native tool type with `config.teamId`, `config.tenantId`, `config.defaultInboundAgentId`, and `config.allowedOperations`. |
| [Listing tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#get-ai-service-tenant-agentic-tools) | Responses can include `teams` tools with the new configuration fields. |
| [Retrieving tool by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#get-ai-service-tenant-agentic-tools-toolid) | Responses can return a `teams` tool with the new configuration fields. |
| [Upserting an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid) | `nativeTools` items now accept `id` and optional preview `allowedOperations` per assigned tool. |
| [Partially updating an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | `nativeTools` items now accept `id` and optional preview `allowedOperations` per assigned tool. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-07-20" tags="new-feature" %}

## Category Tree - `rebuild` endpoint

##### Overview

The Category Tree service now supports rebuilding a category tree for a given root category on demand. The rebuilt tree is returned in the response.

##### New endpoints

| Endpoint | Description |
|---|---|
| [Rebuilding a category tree](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-tree-resources#post-category-tenant-category-trees-rootcategoryid-rebuild) | Triggers a rebuild of the category tree for the given root category and returns the result. |

##### Known problems

There are no known problems.

{% endupdate %}

{% update date="2026-07-14" tags="improvement" %}

## Webhook Events - `restriction` on `order.created` and `order.updated`

##### Overview

The `order.created` and `order.updated` webhook event payloads were extended with `restriction`.

##### Updated events

| Event           | Description                                        |
|-----------------|----------------------------------------------------|
| `order.created` | Event schema extended with `restriction` property. |
| `order.updated` | Event schema extended with `restriction` property. |

##### Known problems

There are no known problems.

##### Links

* [Events - Order](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/webhooks/webhook-events/events-order)
{% endupdate %}

{% update date="2026-07-14" tags="new-feature" %}

## AI Rag Indexer - support for `ORDER` type in `/filter-metadata` and `/rag-metadata` endpoints

##### Overview

The endpoints `/filter-metadata` and `/rag-metadata` of AI Rag Indexer have been enhanced to support `ORDER` type.

##### Updated endpoints

| Endpoint                                                                                                                                                                                                          | Description               |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------|
| [Listing fields for RAG search](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/metadata#get-ai-rag-indexer-tenant-type-rag-metadata)                 | Support for `ORDER` type. |
| [Listing fields for vector search filtering](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/metadata#get-ai-rag-indexer-tenant-type-filter-metadata) | Support for `ORDER` type. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-07-09" tags="new-feature" %}
## Indexing Service - mixin path allowlist for BatteryIncluded

##### Overview

The `IndexConfiguration` object has been extended with a new optional `includedMixinPaths` property for the `BATTERY_INCLUDED` provider. It is a glob-based allowlist of product mixin paths (matched against full dot-notation paths rooted at the mixin key), where `*` matches within a single path segment and `**` matches across one or more segments. When `includedMixinPaths` is non-empty, only matching mixin paths are indexed, and it must not be combined with `excludedMixinKeys`. Malformed glob patterns are rejected with a validation error.

##### Updated endpoints

| Endpoint | Description |
|---|---|
| [Creating a new configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#post-indexing-tenant-configurations) | Property `includedMixinPaths` can be provided for the `BATTERY_INCLUDED` provider. |
| [Getting all configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#get-indexing-tenant-configurations) | Property `includedMixinPaths` is returned. |
| [Getting configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#get-indexing-tenant-configurations-provider) | Property `includedMixinPaths` is returned. |
| [Updating configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/configuration#put-indexing-tenant-configurations-provider) | Property `includedMixinPaths` can be updated. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-07-08" tags="new-feature" %}

## Schema Service - bulk patching of custom instances

##### Overview

The Schema Service now supports partially updating multiple custom instances in a single request. Each item provides the custom instance `id` and a list of patch operations to apply. The maximum batch size is 200, and each item returns its own result status.

##### New endpoints

| Endpoint                                                                                                                                                                                     | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [Patching custom instances in bulk](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#patch-schema-tenant-custom-entities-type-instances-bulk) | Partially updates up to 200 custom instances in one request by applying patch operations to each item. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-07-07" tags="new-feature" %}
## Quote Service - customerReference and customerComment properties

##### Overview

The `Quote` object has been extended with two new properties that allow customers to provide additional information on their quotes:

- `customerReference` - A customer-provided reference stored on the quote (e.g., a purchase order number like "PO-12345")
- `customerComment` - A customer-provided comment stored on the quote (e.g., "Please deliver before Friday")

These properties can be set when creating a quote, creating a quote from a cart, or when updating a quote.

##### Updated endpoints

| Endpoint                                                                                                                                                            | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [Creating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes)                     | Properties `customerReference` and `customerComment` can be provided.                                         |
| [Creating a quote from a cart](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes-from-cart) | Properties `customerReference` and `customerComment` can be provided.                                         |
| [Retrieving quotes](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#get-quote-tenant-quotes)                     | Properties `customerReference` and `customerComment` are returned.                                            |
| [Retrieving a single quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#get-quote-tenant-quotes-quoteid)     | Properties `customerReference` and `customerComment` are returned.                                            |
| [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid)  | Properties `customerReference` and `customerComment` can be updated. Customers can update these on own quotes. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-07-06" tags="new-feature" %}
## AI Service - streaming chat responses

##### Overview

AI Service now supports streaming LLM responses for endpoint-triggered agents through a new Server-Sent Events endpoint. This lets clients receive incremental output over `text/event-stream`.

##### New endpoints

| Endpoint                                                                                                                                                                                      | Description                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [Starting agent chat stream](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-stream) | Adds `POST /ai-service/{tenant}/agentic/chat-stream` for streaming chat responses over `text/event-stream`. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-07-01" tags="improvement" %}
## Schema and IAM Services - digits now supported in custom entity and scope IDs

##### Overview

Custom entity IDs in the Schema Service and scope IDs in the IAM Service now accept digits alongside letters and other allowed characters, giving more flexibility when naming custom types and scopes.

##### Updated endpoints

| Endpoint                                                                                                                                                                        | Description                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| [Creating a custom schema type](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-schema-type#post-schema-tenant-custom-entities)    | The `id` field now accepts digits.               |
| [Upserting a custom schema type](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-schema-type#put-schema-tenant-custom-entities-id) | The `id` field now accepts digits.               |
| [Upserting a custom scope](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/scopes#put-iam-tenant-scopes-scopeid)                 | The `scopeId` path parameter now accepts digits. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-06-30" tags="improvement" %}
## AI Service - introduction of 'outputFormat' field

##### Overview

The AI Service API now accepts a JSON Schema (as a JSON string) in the `outputFormat` field to constrain the structure of the agent response. This enables clients to request predictable, machine-readable output for easier integration with downstream workflows.

##### Updated endpoints

| Endpoint                                                                                                                                                                                            | Description                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid)                | Response now includes the `outputFormat` field. |
| [Listing agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents)                                | Response now includes the `outputFormat` field. |
| [Searching agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#post-ai-service-tenant-agentic-agents-search)                      | Response now includes the `outputFormat` field. |
| [Upserting an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid)                    | Request now includes the `outputFormat` field.  |
| [Partially updating an agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid)         | Request now includes the `outputFormat` field.  |
| [Listing available agent templates](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-template#get-ai-service-tenant-agentic-templates) | Response now includes the `outputFormat` field. |
| [Searching agent templates](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-template#post-ai-service-tenant-agentic-templates-search) | Response now includes the `outputFormat` field. |
{% endupdate %}

{% update date="2026-06-30" tags="improvement" %}
## Country Service - X-Version header no longer required

##### Overview

The `X-Version` header is no longer required for Country Service endpoints.

##### Updated endpoints

| Endpoint                                                                                                                                                                      | Description                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| [Retrieving all countries](https://developer.emporix.io/api-documentation/api-guides/configuration/country-service/api-reference/countries#get-country-tenant-countries)         | The `X-Version` header is no longer required. |
| [Retrieving a country](https://developer.emporix.io/api-documentation/api-guides/configuration/country-service/api-reference/countries#get-country-tenant-countries-countrycode) | The `X-Version` header is no longer required. |
| [Updating a country](https://developer.emporix.io/api-documentation/api-guides/configuration/country-service/api-reference/countries#patch-country-tenant-countries-countrycode) | The `X-Version` header is no longer required. |
| [Get all regions](https://developer.emporix.io/api-documentation/api-guides/configuration/country-service/api-reference/regions#get-country-tenant-regions)                      | The `X-Version` header is no longer required. |
| [Retrieving a region](https://developer.emporix.io/api-documentation/api-guides/configuration/country-service/api-reference/regions#get-country-tenant-regions-regioncode)       | The `X-Version` header is no longer required. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-06-23" tags="improvement" %}
## Media, Schema, and Product Services - mixin support for media assets

##### Overview

Media assets now support mixins, consistent with other Emporix entities. The Schema Service supports a new `MEDIA` schema type for defining mixin schemas, but custom attribute values must still be provided in the asset payload through `mixins` and `metadata.mixins` when creating or updating assets through the Media Service. Category and Product Service endpoints do not accept `media` in requests; when media is created and linked to a category or product, the `media` items in responses include the corresponding mixin values.

##### Updated endpoints

| Endpoint                                                                                                                                                                                                 | Description                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| [Creating an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#post-media-tenant-assets)                                                                    | Request accepts `mixins` and `metadata.mixins`.   |
| [Updating an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#put-media-tenant-assets-assetid)                                                             | Request accepts `mixins` and `metadata.mixins`.   |
| [Retrieving all assets](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#get-media-tenant-assets)                                                                 | Response includes `mixins` and `metadata.mixins`. |
| [Retrieving an asset](https://developer.emporix.io/api-documentation/api-guides/media/media/api-reference/assets#get-media-tenant-assets-assetid)                                                           | Response includes `mixins` and `metadata.mixins`. |
| [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas)                                                             | `MEDIA` added to supported schema types.          |
| [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id)                                                           | `MEDIA` added to supported schema types.          |
| [Retrieving a list of categories](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#get-category-tenant-categories)          | Response `media` items include a `mixins` field.  |
| [Retrieving a category details](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#get-category-tenant-categories-categoryid) | Response `media` items include a `mixins` field.  |
| [Retrieving a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products-productid)                   | Response `media` items include a `mixins` field.  |
| [Retrieving all products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products)                          | Response `media` items include a `mixins` field.  |
| [Searching for products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products-search)                   | Response `media` items include a `mixins` field.  |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-06-18" tags="deprecated" %}
## AI Rag Indexer Service - deprecated endpoint

##### Overview

The AI Rag Indexer Service endpoint for reindexing has been marked as deprecated and will be removed on **2026-12-01**. Instead, use the [Creating reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) endpoint.

##### Deprecated endpoints

| Endpoint                                                                                                                                                                                             | Description                                                                                                                                                                                     |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Reindexing the entities of given type](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/reindex#post-ai-rag-indexer-tenant-type-reindex) | Use the [Creating reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) endpoint instead. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-06-18" tags="deprecated" %}
## Indexing Service - deprecated endpoint

##### Overview

The Indexing Service endpoint for reindexing has been marked as deprecated and will be removed on **2026-12-01**. Use the [Creating reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) endpoint instead.

##### Deprecated endpoints

| Endpoint                                                                                                                                               | Description                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Reindexing](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex) | Use the [Creating reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs) endpoint instead. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-06-18" tags="new-feature,improvement" %}
## Indexing Service - Reindex Jobs

##### Overview

The Indexing Service was extended with new endpoints for creating and fetching reindex jobs. For now, reindexing supports `PRODUCT` and custom schema entity types.

##### New endpoints

| Endpoint                                                                                                                                                                          | Description                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| [Creating reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#post-indexing-tenant-reindex-jobs)             | Endpoint for creating reindex job.  |
| [Fetching reindex jobs](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#get-indexing-tenant-reindex-jobs)             | Endpoint for fetching reindex jobs. |
| [Fetching reindex job](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference/reindex#get-indexing-tenant-reindex-jobs-reindexjobid) | Endpoint for fetching reindex job.  |
{% endupdate %}

{% update date="2026-06-10" tags="improvement" %}
## AI Service - commerce event trigger filter support and job status update

##### Overview

The AI Service API now supports payload-level filtering for `commerce_events` agent triggers. You can define filter expressions so an agent is triggered only when an incoming commerce event payload matches the configured criteria. Additionally, jobs now support the `skipped` status value.

##### Updated types

| Type         | Description                                                              |
| ------------ | ------------------------------------------------------------------------ |
| AgentTrigger | Added optional `filter` field for the `commerce_events` trigger variant. |
| JobStatus    | Added `skipped` enum value.                                              |

##### Updated endpoints

| Endpoint                                                                                                                                                                                 | Description                                                                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| [Retrieving agent by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents-agentid)     | Response can now include `trigger.filter` for `commerce_events` triggers.     |
| [Listing Agents](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#get-ai-service-tenant-agentic-agents)                     | Response can now include `trigger.filter` for `commerce_events` triggers.     |
| [Upserting agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#put-ai-service-tenant-agentic-agents-agentid)            | Request payload now supports `trigger.filter` for `commerce_events` triggers. |
| [Partially updating agent](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent#patch-ai-service-tenant-agentic-agents-agentid) | Request payload now supports `trigger.filter` for `commerce_events` triggers. |
| [Listing available jobs](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/job#get-ai-service-tenant-jobs)                         | Job responses can now return `status: skipped`.                               |
| [Searching jobs](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/job#post-ai-service-tenant-jobs-search)                         | Job responses can now return `status: skipped`.                               |
| [Retrieving available job](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/job#get-ai-service-tenant-jobs-jobid)                 | Job response can now return `status: skipped`.                                |
{% endupdate %}

{% update date="2026-06-10" tags="improvement" %}
## Category Service - `X-Version` header no longer required

##### Overview

The Category Service no longer requires the `X-Version` header to be passed in requests. Existing integrations that still send the `X-Version` header will continue to work without any changes.

##### Affected endpoints

All Category Service endpoints are affected. The `X-Version` request header is no longer required and can be safely omitted.

| Endpoint                                                                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [Category Service API](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference) | The `X-Version` request header is no longer required and is ignored when provided. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-06-09" tags="improvement" %}
## Webhook Events - `cartId` and `quoteId` on `order.created` and `order.updated`

##### Overview

The `order.created` and `order.updated` webhook event payloads were extended with `cartId` and `quoteId`. These fields link an order to its source cart or quote and are populated when the order was created from checkout.

* `cartId` — identifier of the cart used to create the order (cart checkout).
* `quoteId` — identifier of the quote from which the order was created (quote checkout).

Either field may be omitted when it does not apply to the order.

##### Updated events

| Event           | Description                                                            |
| --------------- | ---------------------------------------------------------------------- |
| `order.created` | Event schema extended with optional `cartId` and `quoteId` properties. |
| `order.updated` | Event schema extended with optional `cartId` and `quoteId` properties. |

##### Known problems

There are no known problems.

##### Links

* [Events - Order](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/webhooks/webhook-events/events-order)
{% endupdate %}

{% update date="2026-06-09" tags="major-change" %}
## Approval Service - legal entity scoping and approval response fields

##### Overview

The Approval Service now scopes approvals to the B2B legal entity from the customer token. Previously, customers could see approvals created for other companies because the `Legal-Entity-Id` has not been stored on the `Approval` model.

New and updated approvals store `legalEntity` on the document and are filtered by `legalEntity.id`. GET responses also expose `createdResource` when a downstream resource (for checkout, typically an order) exists after the approval flow completes.

##### Behavior change (not backward compatible)

When the `Legal-Entity-Id` request header is sent (injected for B2B customer tokens — see [B2B token and legal entity](https://developer.emporix.io/api-documentation/quickstart/authentication-and-authorization/tokens-and-scopes#b2b-token)), the service:

* **Creates** approvals for that legal entity only (requestor and approver contact assignments are resolved for the given entity).
* **Returns** only approvals whose stored `legalEntity.id` matches the `legal-entity-id` from token.

**Existing approvals created before this release do not have `legalEntity` stored.** They are **not** returned when `Legal-Entity-Id` is present in token, because they cannot match the legal-entity filter. This is intentional and **not backward compatible**: tenants will not see historical approvals through the scoped B2B API.

##### Updated endpoints

| Endpoint                                                                                                                                                                                                  | Description                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [Creating an approval](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#post-approval-tenant-approvals)                   | Respects `Legal-Entity-Id`; persists `legalEntity` on the approval.                                         |
| [Retrieving a list of approvals](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#get-approval-tenant-approvals)          | Filtered by `Legal-Entity-Id` when present; response includes `legalEntity` and optional `createdResource`. |
| [Retrieving an approval](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#get-approval-tenant-approvals-approvalid)       | Filtered by `Legal-Entity-Id` when present; response includes `legalEntity` and optional `createdResource`. |
| [Updating an approval](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#patch-approval-tenant-approvals-approvalid)       | Filtered by `Legal-Entity-Id` when present.                                                                 |
| [Deleting an approval](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#delete-approval-tenant-approvals-approvalid)      | Filtered by `Legal-Entity-Id` when present.                                                                 |
| [Checking the resource approval](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approval#post-approval-tenant-approval-permitted) | Respects `Legal-Entity-Id` when checking existing approvals.                                                |
| [Searching for approver users](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/search#post-approval-tenant-search-users)           | Respects `Legal-Entity-Id` for contact assignment and approver resolution.                                  |

##### Schema updates

The `getApprovalResponse` schema was extended with:

* `legalEntity` — object with `id` (legal entity identifier); set when the approval is created
* `createdResource` — object with `id` (identifier of the created resource; for checkout, typically an order ID); omitted until the approved action produces a linked resource

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-06-08" tags="new-feature,improvement" %}
## Emporix SDK - Batch cart item update and removal of X-Version header from category clients

##### Overview

A new version `1.3.1` of the Emporix SDK has been released with the following changes:

* support for batch updating cart items via `PUT /cart/{tenant}/carts/{cartId}/itemsBatch`
* removal of the `X-Version` header from Category Service clients (`CategoryClient`, `CategoryAssignmentClient`, `CategoryTreeClient`)

##### New methods

| Method                                      | Description                                                                                                                                                  |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `CartItemsClient.updateMultipleItemsToCart` | Updates multiple cart items in a single batch operation (maximum 50 items). Returns HTTP 207 (Multi-Status) with per-item outcomes aligned to request order. |

##### New types

| Type                                | Description                                                                                  |
| ----------------------------------- | -------------------------------------------------------------------------------------------- |
| `UpdateCartItemsBatchRequest`       | Batch cart item update request. Each entry must include a cart item `id`.                    |
| `UpdateCartItemsBatchEntryResponse` | Per-item outcome for a batch update (`index`, `id`, `code`, `status`, `message`, `details`). |

##### Updated types

| Type                | Description                                                                |
| ------------------- | -------------------------------------------------------------------------- |
| `BatchItemResponse` | Added `index` field matching the position of the item in the request body. |

##### Updated clients

| Client                     | Description                                         |
| -------------------------- | --------------------------------------------------- |
| `CategoryClient`           | No longer sends the `X-Version` header on requests. |
| `CategoryAssignmentClient` | No longer sends the `X-Version` header on requests. |
| `CategoryTreeClient`       | No longer sends the `X-Version` header on requests. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-06-02" tags="new-feature" %}
## AI Service - Support for file upload

##### Overview

The AI Service has been enhanced with a new endpoint that allows you to upload a file and attach it to the agent. Then, when calling chat endpoints it is possible to reference this file.

##### New endpoints

| Endpoint                                                                                                                                                                                      | Description                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| [Uploading attachment](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-agentId-attachments) | Attaches a file to the agent |

##### Updated endpoints

| Endpoint                                                                                                                                                                                  | Description                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| [Starting agent chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat)             | Request body extended with `attachments` field. |
| [Starting agent async chat](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-chat#post-ai-service-tenant-agentic-chat-async) | Request body extended with `attachments` field. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-29" tags="new-feature" %}
## AI Service - LLM models from supported providers

##### Overview

The AI Service has been enhanced with a new endpoint that lists available LLM models from supported LLM providers: OpenAI, Anthropic, and Google.

The service retrieves models directly from each provider's models API.

Each model entry includes an identifier, display name, optional description, and a `thinking` flag indicating whether the model supports thinking capabilities.

##### New endpoints

| Endpoint                                                                                                                                                                        | Description                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [Listing LLM models from supported providers](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/model#GET-ai-list-models) | Returns models grouped by provider (`openai`, `anthropic`, `google`). Requires `ai.agent_read`. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-29" tags="new-feature" %}
## Indexing Service - BatteryIncluded provider support

##### Overview

The Indexing Service now supports **BatteryIncluded** as a new index provider alongside Algolia. Only one provider can be active per tenant at a time. BatteryIncluded only supports the `MERGE` site-aware fields strategy; tenants configured with the `SPLIT` strategy will have BatteryIncluded indexing silently skipped.

This feature is in a `preview` state and payload sent to BatteryIncluded is subject to change.

##### Updated endpoints

| Endpoint                                                                                                                                                                                      | Description                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| [Creating a new configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference#post-indexing-create-config)                               | Added `BATTERY_INCLUDED` provider support with new `excludedMixinKeys` field. Only one provider can be active per tenant at a time. |
| [Retrieving all configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference#get-indexing-list-configs)                                | Response may include BatteryIncluded configurations with `excludedMixinKeys`.                                                      |
| [Retrieving a configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference#get-indexing-retrieve-config)               | `provider` path parameter now accepts `BATTERY_INCLUDED`.                                                                           |
| [Updating a configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference#put-indexing-update-config)                                    | Supports updating BatteryIncluded configurations with `excludedMixinKeys`.                                                         |
| [Retrieving all public configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference#get-indexing-list-public-configs)                  | Response may include BatteryIncluded public configurations.                                                                        |
| [Retrieving a public configuration by provider name](https://developer.emporix.io/api-documentation/api-guides/configuration/indexing-service/api-reference#get-indexing-retrieve-public-config) | `provider` path parameter now accepts `BATTERY_INCLUDED`.                                                                           |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-28" tags="deprecated" %}
## Availability Service - deprecated endpoints

##### Overview

The Availability Service endpoints for managing availabilities that accept `site` as a query parameter, which were [marked as deprecated on 2025-01-13](https://developer.emporix.io/changelog/archive/changelog-2025/2025-01-13-availability), will be removed on **2026-09-01**. They have been replaced with new endpoints that accept `site` as a path parameter.\
The Availability Service endpoints for managing locations have been marked as deprecated and will be removed on **2026-09-01** due to the planned sunset of the related functionalities.

##### Deprecated endpoints

**Availability endpoints accepting `site` as query parameter**

| Endpoint                                                                                                                                                                         | Description                                                                                                                                                                                                                               |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `[GET] /{tenant}/availability/{productId}?site`                                                                                                                                  | Deprecated. Use [Retrieving a product availability](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#get-availability-tenant-availability-productid-site) instead.                 |
| `[POST] /{tenant}/availability/{productId}?site`                                                                                                                                 | Deprecated. Use [Creating a new availability for a product](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#post-availability-tenant-availability-productid-site) instead.        |
| `[PUT] /{tenant}/availability/{productId}?site`                                                                                                                                  | Deprecated. Use [Upserting availability information of a product](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#put-availability-tenant-availability-productid-site) instead.   |
| `[DELETE] /{tenant}/availability/{productId}?site`                                                                                                                               | Deprecated. Use [Deleting availability information of a product](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#delete-availability-tenant-availability-productid-site) instead. |
| `[GET] /{tenant}/availability?site`                                                                                                                                              | Deprecated. Use [Retrieving all availability information for a site](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#get-availability-tenant-availability-site-site) instead.     |
| `[POST] /{tenant}/availability?site`                                                                                                                                             | Deprecated. Use [Retrieving product availabilities](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#post-availability-tenant-availability-productid-site) instead.                |
| [Retrieving all locations for a site](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/locations#get-availability-tenant-locations-site) | Deprecated due to planned sunset of related functionalities.                                                                                                                                                                              |
| [Adding a new location to a site](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/locations#post-availability-tenant-locations-site)    | Deprecated due to planned sunset of related functionalities.                                                                                                                                                                              |
| [Updating locations](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/locations#put-availability-tenant-locations-site)                  | Deprecated due to planned sunset of related functionalities.                                                                                                                                                                              |
| [Deleting a location](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/locations#delete-availability-tenant-locations-location)          | Deprecated due to planned sunset of related functionalities.                                                                                                                                                                              |
| [Retrieving product locations](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/locations#post-availability-tenant-search-locations)     | Deprecated due to planned sunset of related functionalities.                                                                                                                                                                              |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-28" tags="deprecated" %}
## Supplier Service - deprecation

##### Overview

The Supplier Service has been deprecated and will be removed on **2026-09-01**.

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-27" tags="improvement" %}
## Schema Service - explicit `owner` on custom instance creation

##### Overview

The Schema Service now accepts an optional `owner` field in the request body when creating a custom instance, so clients can assign ownership explicitly instead of relying on the platform to derive it from the calling principal.

The `owner` field can be set explicitly only by clients authorized with a `manage` scope (`schema.custominstance_manage` or `custom.{lowerCaseType}_manage`). When the request is authorized with a `manage_own` scope, the field is ignored and ownership is set automatically to the user who created the custom instance. When a `manage` scope is granted but the field is omitted, ownership is likewise set automatically to the user who created the custom instance.

The following limitations apply when providing `owner`:

* `type` can only be set to `CUSTOMER` or `EMPLOYEE`. The `SERVICE` type cannot be assigned explicitly.
* `legalEntityId` can be provided only when `type` is `CUSTOMER`.
* The `owner` field is immutable. It can only be set during creation.

##### Updated endpoints

| Endpoint                                                                                                                                                                                 | Description                                             |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| [Creating a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances)    | The request body now accepts an optional `owner`.       |
| [Upserting a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#put-schema-tenant-custom-entities-type-instances-id) | The request body now accepts an optional `owner` field. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-27" tags="new-feature" %}
## AI Service - RAG\_EMPORIX support for custom entity types

##### Overview

The tool of `RAG_EMPORIX` type allow specifying the custom entity type by using `entityType` field.

##### Updated endpoints

| Endpoint                                                                                                                                                     | Description                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------- |
| [Listing tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#GET-ai-list-tools)              | Field `entityType` of `RAG_EMPORIX` tool type supports custom entity types. |
| [Searching tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#POST-ai-search-tools)         | Field `entityType` of `RAG_EMPORIX` tool type supports custom entity types. |
| [Retrieving tool by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#GET-ai-retrieve-tool)   | Field `entityType` of `RAG_EMPORIX` tool type supports custom entity types. |
| [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#PUT-ai-upsert-tool)            | Field `entityType` of `RAG_EMPORIX` tool type supports custom entity types. |
| [Partially updating tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#PATCH-ai-update-tool) | Field `entityType` of `RAG_EMPORIX` tool type supports custom entity types. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-27" tags="improvement" %}
## Webhook Events - updated `schema.custom-instance-updated` and `schema.custom-instance-created` events schema

##### Overview

The `schema.custom-instance-updated` and `schema.custom-instance-created` webhook events documentation has been updated to reflect the current payload structure.

##### Updated event

| Event                            | Description                                                    |
| -------------------------------- | -------------------------------------------------------------- |
| `schema.custom-instance-updated` | Updated event schema by including nested media and owner data. |
| `schema.custom-instance-created` | Updated event schema by including nested media and owner data. |

##### Known problems

There are no known problems.

##### Links

* [Events - Custom Instance](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/webhooks/webhook-events/events-index)
{% endupdate %}

{% update date="2026-05-26" tags="improvement" %}
## Approval Service - quote approval process

##### Overview

The Approval Service supports quote checkout approvals alongside cart approvals. For `resourceType: QUOTE`, the client sends the quote ID in `resourceId` and does not send `details`. The service loads quote line and price data from the quote integration. For `resourceType: CART`, `details` remains required as before.

##### Updated endpoints

| Endpoint                                                                                                                                                       | Description                                                           |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| [Creating an approval](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#post-approval-tenant-approvals)                   | Supports `resourceType: QUOTE` with quote `resourceId`.               |
| [Retrieving a list of approvals](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#get-approval-tenant-approvals)          | Response resource payloads align with updated item and price schemas. |
| [Retrieving an approval](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#get-approval-tenant-approvals-approvalid)       | Response resource payloads align with updated item and price schemas. |
| [Checking the resource approval](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approval#post-approval-tenant-approval-permitted) | Request may use `resourceType: QUOTE` and a quote `resourceId`.       |
| [Searching for approver users](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/search#post-approval-tenant-search-users)           | Request may use `resourceType: QUOTE` and a quote `resourceId`.       |

##### Schema updates

The Approval Service API reference schemas were extended with:

* `resourceType` value `QUOTE`
* `resourceItem`: `itemId`; `itemPrice` as line-level price (`unitPrice`, `newUnitPrice`, `calculatedPrice`)
* `price` (totals): `netValue`, `grossValue`, `taxValue`

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-26" tags="deprecated" %}
## Approval Service - deprecated fields

##### Overview

All deprecations will be removed on 2026-11-30. Several fields in the approval response have been deprecated in favor of new, more descriptive fields. The new fields provide a more comprehensive and consistent way to access price calculations.

**Deprecated approval resource level fields:**

* `totalPrice.amount` - use `totalPrice.netValue`, `totalPrice.grossValue` and `totalPrice.taxValue` instead
* `subTotalPrice.amount` - use `subTotalPrice.netValue`, `subTotalPrice.grossValue` and `subTotalPrice.taxValue` instead

**Deprecated approval resource-item level fields:**

* `itemYrn` - use `itemId` instead
* `itemPrice.amount` - use `calculatedPrice` and `unitPrice` instead

##### Updated endpoints

| Endpoint                                                                                                                                                 | Description                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [Retrieving a list of approvals](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#get-approval-tenant-approvals)    | Deprecated response fields in favor of new more comprehensive way to represent prices. |
| [Retrieving an approval](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/approval-service/approval-api-reference/approvals#get-approval-tenant-approvals-approvalid) | Deprecated response fields in favor of new more comprehensive way to represent prices. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-25" tags="new-feature" %}
## AI Rag Indexer - support for custom entity types in `/filter-metadata` and `/rag-metadata` endpoints

##### Overview

The endpoints `/filter-metadata` and `/rag-metadata` of AI Rag Indexer have been enhanced to support custom entity types.

##### Updated endpoints

| Endpoint                                                                                                                                                                                                          | Description                      |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| [Listing fields for vector search filtering](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/metadata#GET-ai-rag-indexer-tenant-type-filter-metadata) | Support for custom entity types. |
| [Listing fields for RAG search](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/metadata#GET-ai-rag-indexer-retrieve-rag-metadata)                    | Support for custom entity types. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-25" tags="deprecated" %}
## AI Rag Indexer - `name` and `description` fields from `/filter-metadata` endpoint deprecated

##### Overview

The fields `name` and `description` from the response of `/filter-metadata` endpoint of AI Rag Indexer have been deprecated. These fields were previously used to provide additional information about the filters, but they are no longer necessary for the functionality of the service. They will be removed on **2026-12-01**.

##### Affected endpoint

| Endpoint                                                                                                                                                                                                          | Description                                                                 |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [Listing fields for vector search filtering](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-rag-indexer/api-reference/metadata#GET-ai-rag-indexer-tenant-type-filter-metadata) | Fields `name` and `description` from the response are marked as deprecated. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-25" tags="new-feature" %}
## AI Service - RAG\_EMPORIX filter fields

##### Overview

The tool of `RAG_EMPORIX` type has been enhanced with a `filterFields` field, which allows specifying which fields are available for filtering in the vector index.

##### Updated endpoints

| Endpoint                                                                                                                                                     | Description                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------ |
| [Listing tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#GET-ai-list-tools)              | Response enhanced with `filterFields` field.     |
| [Searching tools](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#POST-ai-search-tools)         | Response enhanced with `filterFields` field.     |
| [Retrieving tool by ID](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#GET-ai-retrieve-tool)   | Response enhanced with `filterFields` field.     |
| [Upserting tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#PUT-ai-upsert-tool)            | Request body enhanced with `filterFields` field. |
| [Partially updating tool](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/tool#PATCH-ai-update-tool) | Request body enhanced with `filterFields` field. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-25" tags="deprecated" %}
## SEPA Export Service - deprecation

##### Overview

The SEPA Export Service has been deprecated and will be removed on 2026-08-24.

##### Known problems

There are no known problems.

##### Overview

The SEPA Export Service is now deprecated in its entirety. All endpoints exposed by the service are deprecated and the service is scheduled to be officially removed on **2026-08-24**.

{% hint style="warning" %}
The SEPA Export Service and all of its endpoints are no longer maintained and will be officially removed on **2026-08-24**. Make sure to migrate any integrations that still rely on the service before that date.
{% endhint %}

##### Deprecated endpoints

All endpoints under the `/sepa-export/{tenant}/` base path are deprecated. The service has since reached End of Life; see [SEPA Export Service - removal of deprecated endpoints](https://developer.emporix.io/changelog/2026/readme#sepa-export-service-removal-of-deprecated-endpoints).

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-25" tags="deprecated" %}
## Pick-pack Service - service deprecation

##### Overview

The Pick-pack Service is now deprecated in its entirety. All endpoints exposed by the service are deprecated and the service is scheduled to be officially removed on **2026-08-24**. The service has since reached End of Life; see [Pick-pack Service - removal of deprecated endpoints](https://developer.emporix.io/changelog/2026/readme#pick-pack-service-removal-of-deprecated-endpoints).

{% hint style="warning" %}
The Pick-pack Service and all of its endpoints are no longer maintained and will be officially removed on **2026-08-24**. Make sure to migrate any integrations that still rely on the service before that date.
{% endhint %}

##### Deprecated endpoints

All endpoints under the `/pick-pack/{tenant}` base path are deprecated, including those used to manage pick-pack orders, order cycles, assignees, recalculations, and events. The service has since reached End of Life; see [Pick-pack Service - removal of deprecated endpoints](https://developer.emporix.io/changelog/2026/readme#pick-pack-service-removal-of-deprecated-endpoints).

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-18" tags="new-feature" %}
## Price Service - siteCodes support in price search

##### Overview

The Price Service search endpoint now supports a new `siteCodes` field, which allows searching for prices across multiple site codes in a single request. If the existing `siteCode` field is specified, `siteCodes` is ignored.

##### Updated endpoints

| Endpoint                                                                                                                                                           | Description                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| [Searching for prices](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices#post-price-tenant-prices-search) | New attribute `siteCodes` added to request payload. Accepts an array of site codes for which the prices should be retrieved. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-13" tags="new-feature" %}
## Emporix SDK - Dynamic variants support and recalculation jobs

##### Overview

A new version `1.3.0` of the Emporix SDK adds support for `DYNAMIC_VARIANT` products and introduces a dedicated client for asynchronous dynamic variant recalculation jobs.

Dynamic variants form a flexible hierarchy (up to 4 levels). Each variant stores its own distinguishing attributes (`ownVariantAttributes`) and a root dynamic variant contains a denormalized `variants` map of all descendants. For bulk imports, the variant tree can be rebuilt asynchronously using the recalculation job endpoints.

##### New client

| Client                 | Description                                                                                                                |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| RecalculationJobClient | Declarative HTTP client for Product Service dynamic variant recalculation jobs. Automatically registered as a Spring bean. |

##### New methods

| Method                                                     | Description                                                                |
| ---------------------------------------------------------- | -------------------------------------------------------------------------- |
| RecalculationJobClient.triggerDynamicVariantRecalculation  | Triggers asynchronous recalculation jobs for one or more dynamic variants. |
| RecalculationJobClient.listDynamicVariantRecalculationJobs | Lists recalculation jobs, optionally filtered by status.                   |
| RecalculationJobClient.getDynamicVariantRecalculationJob   | Retrieves a single recalculation job by ID.                                |

##### New types

**Dynamic variant recalculation**

| Type                                   | Description                                                                         |
| -------------------------------------- | ----------------------------------------------------------------------------------- |
| DynamicVariantRecalculationRequest     | Request body for triggering recalculation. Contains up to 1000 `productIds`.        |
| DynamicVariantRecalculationResponse    | Response containing `jobs` and `skippedProductIds`.                                 |
| DynamicVariantRecalculationJobResponse | Represents a single recalculation job (id, root, status, timestamps, error).        |
| DynamicVariantRecalculationJobStatus   | Job status enum: `PENDING`, `PROCESSING`, `FINISHED`, `FAILED`, `FAILED_PERMANENT`. |

**Dynamic variant attributes and variant map**

| Type                         | Description                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------ |
| DynamicVariantAttribute      | Attribute entry with localized `name` and typed `value`.                                         |
| DynamicVariantAttributeValue | Typed value containing `type`, `qualifier`, optional `unit`, and localized display `name`.       |
| DynamicVariantAttributeType  | Attribute value type enum (e.g. `STRING`, `BOOLEAN`, `NUMBER`, `DECIMAL`).                       |
| VariantAttributeQualifier    | Qualifier value with custom serializer/deserializer for stable JSON representation.              |
| VariantMapEntry              | Entry stored in a root product’s `variants` map with accumulated attributes for a descendant.    |
| DynamicVariantInfo           | Metadata information for dynamic variant trees (for example, missing ancestor, cycle detection). |

**Requests for `DYNAMIC_VARIANT` products**

| Type                        | Description                                                                      |
| --------------------------- | -------------------------------------------------------------------------------- |
| DynamicVariantCreateRequest | Create request for `DYNAMIC_VARIANT` products, including `ownVariantAttributes`. |
| DynamicVariantUpdateRequest | Update request for `DYNAMIC_VARIANT` products, including `ownVariantAttributes`. |

**Product presentation - brand & labels**

| Type  | Description                                                                             |
| ----- | --------------------------------------------------------------------------------------- |
| Brand | Brand representation embedded in `ProductResponse` (resolved when expanded by the API). |
| Label | Label representation embedded in `ProductResponse` (resolved when expanded by the API). |

##### Updated types

| Type                        | Change summary                                                                                                                                                                                                                                          |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ProductResponse             | Added dynamic variant support (`dynamicVariantType`, `parentVariantId`, `parentVariantPath`, `sellable`, `ownVariantAttributes`, `inheritedVariantAttributes`, root `variants` map) and presentation fields (`labelIds`, `labels`, `brandId`, `brand`). |
| ProductMetadataResponse     | Added `dynamicVariantInfo` for dynamic-variant tree diagnostics.                                                                                                                                                                                        |
| GenericProductCreateRequest | Added dynamic variant fields (`productType`, `parentVariantId`, `dynamicVariantType`, `sellable`, `ownVariantAttributes`).                                                                                                                              |
| GenericProductUpdateRequest | Added dynamic variant fields (`sellable`, `dynamicVariantType`, `parentVariantId`, `ownVariantAttributes`).                                                                                                                                             |
| ProductPartialUpdateRequest | Added dynamic variant fields (`dynamicVariantType`, `sellable`, `ownVariantAttributes`) and additional partial-update fields (`labelIds`, `brandId`).                                                                                                   |

##### Known problems

**Constructor signature changes (compile-time breaking for some usages)**

The all-args constructors generated by Lombok changed due to newly added fields in:

* `ProductResponse`
* `GenericProductCreateRequest`
* `GenericProductUpdateRequest`
* `ProductPartialUpdateRequest`

If your code instantiates these classes using constructors, you may hit compilation errors after upgrading.

**Recommended fix**: use the Lombok builder (`.builder()...build()`) instead of constructors.

Class `GenericProductUpdateRequest` is now using `MetadataRequest` instead of `VariantProductMetadataRequest` for the `metadata` field.

The following classes were updated to contain `productType` field that is necessary for upserting and creating products:

* `BundledProductCreateRequest`
* `DynamicVariantCreateRequest`
* `ParentVariantCreateRequest`
* `ProductVariantCreateRequest`
* `BundledProductUpdateRequest`
* `ParentVariantUpdateRequest`
* `ProductVariantUpdateRequest`
{% endupdate %}

{% update date="2026-05-13" tags="improvement" %}
## IAM Service - access control restrictions, predefined scopes, and deprecations

##### Overview

The IAM Service has been extended in three main areas, and the legacy roles/permissions/resources object model is being phased out.

**Access control assignment restrictions**

Access controls now expose a `restrictedTo` property that limits the type of group an access control can be assigned to:

* `CUSTOMER` - the access control can be assigned only to groups of `CUSTOMER` user type.
* `EMPLOYEE` - the access control can be assigned only to groups of `EMPLOYEE` user type.

If `restrictedTo` is not present on an access control, it can be assigned to any group regardless of its user type.

**Multiple domains per access control**

The `domain` property on access controls has been replaced with `domains` - a list of domain identifiers.

**Predefined scopes**

The endpoints for listing and retrieving scopes now also return predefined scopes and scopes responses now include a read-only `predefined` flag indicating whether a scope is system-defined or user-created. Moreover, predefined scopes can now be referenced when creating or updating access controls.

**Deprecation of the roles, permissions, and resources model**

The legacy roles, permissions, and resources object model is being phased out. The endpoints that retrieve these objects, as well as the `roleId` and `resourceId` properties on access controls and the `expand`, `roleId`, and `resourceId` query parameters that resolved them, are now deprecated. The endpoints for retrieving user access controls and user permissions for a specific resource - which are also tied to the legacy model - are deprecated as well.

{% hint style="warning" %}
The deprecated endpoints, properties, and query parameters listed above are no longer maintained and will be removed on **October 1, 2026**. Make sure to migrate any integrations that still rely on them before that date.
{% endhint %}

##### Updated endpoints

| Endpoint                                                                                                                                                                                                    | Description                                                                                                                                                                                                                |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Retrieving all access controls](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#get-iam-tenant-access-controls)                             | Property `restrictedTo` introduced. Property `domain` replaced with `domains`. Response properties `roleId` and `resourceId` are now deprecated. Query parameters `expand`, `roleId`, and `resourceId` are now deprecated. |
| [Retrieving an access control](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#get-iam-tenant-access-controls-accesscontrolid)               | Property `restrictedTo` introduced. Property `domain` replaced with `domains`. Response properties `roleId` and `resourceId` are now deprecated. Query parameter `expand` is now deprecated.                               |
| [Upserting an access control](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#put-iam-tenant-access-controls-accesscontrolid)                | Property `restrictedTo` introduced. Property `domain` replaced with `domains`. Predefined scopes can now be used when creating or updating access controls.                                                                |
| [Retrieving all access controls assigned to a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#get-iam-tenant-groups-groupid-access-controls)   | Property `restrictedTo` introduced. Property `domain` replaced with `domains`. Response properties `roleId` and `resourceId` are now deprecated. Query parameter `expand` is now deprecated.                               |
| [Retrieving all access controls assigned to a user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-access-controls)       | Property `restrictedTo` introduced. Property `domain` replaced with `domains`. Response properties `roleId` and `resourceId` are now deprecated. Query parameter `expand` is now deprecated.                               |
| [Retrieving all access controls assigned to a requested user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-me-access-controls) | Property `restrictedTo` introduced. Property `domain` replaced with `domains`. Response properties `roleId` and `resourceId` are now deprecated. Query parameter `expand` is now deprecated.                               |
| [Retrieving all scopes](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/scopes#get-iam-tenant-scopes)                                                 | Response now includes the read-only `predefined` flag. The endpoint now also returns predefined access control scopes in addition to user-created custom scopes.                                                           |
| [Retrieving a scope](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/scopes#get-iam-tenant-scopes-scopeid)                                            | Response now includes the read-only `predefined` flag. The endpoint now also returns predefined access control scopes in addition to user-created custom scopes.                                                           |

##### Deprecated endpoints

| Endpoint                                                                                                                                                                                                      | Description          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| [Retrieving all permissions](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/permissions#get-iam-tenant-permissions)                                           | Endpoint deprecated. |
| [Retrieving a permission](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/permissions#get-iam-tenant-permissions-permissionid)                                 | Endpoint deprecated. |
| [Retrieving all resources](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/resources#get-iam-tenant-resources)                                                 | Endpoint deprecated. |
| [Retrieving a resource](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/resources#get-iam-tenant-resources-resourceid)                                         | Endpoint deprecated. |
| [Retrieving a list of roles](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/roles#get-iam-tenant-roles)                                                       | Endpoint deprecated. |
| [Retrieving a role](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/roles#get-iam-tenant-roles-roleid)                                                         | Endpoint deprecated. |
| [Retrieving user access controls for a resource](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-access-controls-resourceid) | Endpoint deprecated. |
| [Retrieving user permissions for a resource](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-permissions-resourceid)         | Endpoint deprecated. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-11" tags="improvement" %}
## Product Service - code on dynamic variant variants map entries

##### Overview

For `DYNAMIC_VARIANT` root products, each entry in the denormalized `variants` map now includes `code`: the business code of the corresponding variant product (the same value as on the variant product itself). This lets storefronts and integrations read SKU-style identifiers from the root response without an extra lookup.

Webhook event documentation for payloads that include the dynamic variant `variants` structure has been aligned with this field.

##### Modified behavior

When you retrieve a dynamic variant **root** product, every key under `variants` includes:

* `code` — string, code of the source variant product

Existing fields such as `version`, `name`, `parentVariantId`, `sellable`, `dynamicVariantType`, and `variantAttributes` are unchanged.

##### Known problems

There are no known problems.

##### Links

* [How to work with dynamic variant products](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/products-labels-and-brands/product-service/product#how-to-work-with-dynamic-variant-products)
* [Events - Index Item](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/webhooks/webhook-events/events-index)
{% endupdate %}

{% update date="2026-05-11" tags="improvement" %}
## Product Service - expand brand and labels in product responses

##### Overview

Product responses can now be enriched with expanded brand and label data using the `expand` query parameter.

##### Modified behavior

When requesting product data, you can now use:

* `expand=brand` to include a `brand` object expanded from `brandId`
* `expand=labels` to include a `labels` array expanded from `labelIds`
* multiple values can be combined, for example: `expand=template,parentVariant,brand,labels`

##### Schema updates

The product response schemas were extended with:

* `brand` (expanded object)
* `labels` (expanded array)

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-11" tags="improvement" %}
## Webhook Events - updated `index-item.updated` event schema

##### Overview

The `index-item.updated` webhook event documentation has been updated to reflect the current payload structure used by staging changes.

##### Updated event

| Event                | Description                                                                                                                        |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `index-item.updated` | Updated event schema for index item update payload, including nested product, variant, site-specific price, and availability data. |

##### Known problems

There are no known problems.

##### Links

* [Events - Index Item](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/webhooks/webhook-events/events-index)
{% endupdate %}

{% update date="2026-05-11" tags="new-feature" %}
## Cart Service - batch update endpoint for cart items

##### Overview

The Cart Service API reference now documents a new batch update endpoint for cart items. You can update multiple items in a cart in a single request using `PUT /cart/{tenant}/carts/{cartId}/itemsBatch`. The response for `POST /cart/{tenant}/carts/{cartId}/itemsBatch` was extended with the `index` property in each batch entry.

##### New endpoints

| Endpoint                                                                                                                                                                   | Description                                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| [Updating multiple products in cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#put-cart-update-multiple-items-in-cart) | New endpoint for updating multiple cart items in one request. The number of cart items that can be edited in one request is limited to 50. |

##### Updated endpoints

| Endpoint                                                                                                                                                               | Description                                                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| [Adding multiple products to cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#post-cart-add-multiple-items-to-cart) | Response for `POST /cart/{tenant}/carts/{cartId}/itemsBatch` was extended with the `index` property for each batch entry. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-08" tags="new-feature" %}
## Schema Service - Export and Import functionality for custom schema types

##### Overview

The Schema Service has been extended with endpoints for exporting and importing custom schema types.

##### Updated endpoints

| Endpoint                                                                                                                                                                   | Description                                 |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| [Exporting custom entities](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/export-import#post-schema-tenant-custom-entities-export) | New endpoint for exporting custom entities. |
| [Importing custom entities](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/export-import#post-schema-tenant-custom-entities-import) | New endpoint for importing custom entities. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-05-07" tags="improvement" %}
## Emporix SDK - Availability Service Q-param support, total count header and search improvements

##### Overview

A new `1.2.5` version of the Emporix SDK has been released with the following changes:

* support for the `X-Total-Count` response header on availability search endpoints
* support for the standard `q` query parameter on the site-specific availability endpoint
* support for the `q` request body attribute on the availability search endpoint
* support for the standard `sort` parameter on both availability retrieval and search endpoints

##### Updated methods

| Method                                        | Description                                                                                                                                                              |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `AvailabilityClient.getAvailabilitiesForSite` | The response now includes the `X-Total-Count` header. Added support for the standard `q` query parameter and `sort` parameter.                                           |
| `AvailabilityClient.searchAvailability`       | The response now includes the `X-Total-Count` header. Added support for the standard `q` request body attribute as an alternative filtering method and `sort` parameter. |

##### New types

| Type      | Description                                                                                                                                                                                                   |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SearchDto | Request body for the availability search endpoint. Accepts either a set of `productIds` for filtering by specific products, or a `q` string for query-based filtering. The two fields are mutually exclusive. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-29" tags="new-feature" %}
## Emporix SDK - Multi-tenant support

##### Overview

A new `1.2.4` version of the Emporix SDK has been released with multi-tenant support.

The SDK now supports running **multiple Emporix tenants within a single JVM**. This is useful when your application needs to communicate with different Emporix environments (e.g., QA, staging, production) or different tenant accounts simultaneously.

When additional tenants are configured, the SDK automatically creates a full bean stack for each tenant — including `EmporixProperties`, `EmporixClientFactory`, `EmporixTokenService`, and all API clients. These beans are injected using Spring's `@Qualifier` annotation with the tenant key as the qualifier value.

##### New features

| Feature                       | Description                                                                                                                                 |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Multi-tenant configuration    | Define additional tenants under `emporix.tenants.<key>` in `application.yml`. Each `<key>` becomes the `@Qualifier` value for injection.    |
| Property inheritance          | Each tenant inherits shared settings (timeouts, cache) from the default configuration. Only differing properties need to be specified.      |
| Custom credentials per tenant | Custom OAuth2 credentials can be defined per tenant, with fallback to the default custom credentials.                                       |
| Startup validation            | The SDK validates multi-tenant configuration at startup and fails fast with descriptive error messages if rules are violated.               |
| Non-intrusive design          | Tenant-specific beans are non-default candidates, so they never interfere with unqualified injection or user-provided `@Primary` overrides. |
{% endupdate %}

{% update date="2026-04-28" tags="new-feature" %}
## Availability Service - Q-param support, total count header and search improvements

##### Overview

The Availability Service has been updated with support for the standard Q-param query parameter on the site-specific endpoint, a Q-param request body option for the search endpoint, and `X-Total-Count` response header on search endpoints.

##### Updated endpoints

| Endpoint                                                                                                                                                                                                     | Description                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Retrieving all availability information for a site](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#get-availability-tenant-availability-site-site) | The response now includes the `X-Total-Count` header. Added support for the standard `q` query parameter.                                           |
| [Retrieving product availabilities](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#post-availability-tenant-availability-search)                    | The response now includes the `X-Total-Count` header. Added support for the standard `q` request body attribute as an alternative filtering method. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-27" tags="improvement" %}
## Product Service - dynamic variant product type and recalculation

##### Overview

A new product type `DYNAMIC_VARIANT` has been introduced, enabling flexible multi-level variant hierarchies of up to 4 levels.

Unlike `PARENT_VARIANT` products, which use a fixed attribute template, `DYNAMIC_VARIANT` products form a tree where each variant stores its own `ownVariantAttributes` - these are the attributes that distinguish it from its parent. The root product maintains a denormalized flat map of all descendants in its `variants` field, with accumulated attributes.

Key features of `DYNAMIC_VARIANT` products:

* Variants can be created in any order — a child variant may exist before its parent, simplifying bulk data imports.
* Each variant stores only delta attributes, which are the attributes introduced at its own level. The accumulated, fully merged, attributes are computed by the API at response time by following the `parentVariantId` chain.
* Variant responses expose `ownVariantAttributes` (modifiable, stored in the database) and `inheritedVariantAttributes` (read-only, inherited from ancestors).
* Every variant carries a `parentVariantPath` array (ancestor IDs, direct-parent-first) enabling efficient tree traversal without database graph lookups.
* A `dynamicVariantType` label (for example: `H1_L1`, `H1_L2`) identifies the variant's level in the hierarchy.
* The `sellable` flag indicates whether a variant can be sold directly.

For single product writes, the variant tree on ancestor products is updated synchronously and inline. For bulk imports, a dedicated asynchronous recalculation mechanism is provided by the new `/recalculate` endpoints.

{% hint style="info" %}
See the tutorial section [How to work with dynamic variant products](https://app.gitbook.com/s/d4POTWomuSS7d3dnh4Dg/api-guides/products-labels-and-brands/product-service/product#how-to-work-with-dynamic-variant-products).
{% endhint %}

##### New endpoints

| Endpoint                                                                                                                                                                                                                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Triggering dynamic variant recalculation](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-trigger-dynamic-variant-recalculation) | Accepts up to 1000 product IDs at any hierarchy level and triggers asynchronous recalculation of the variant tree. The system resolves the root for each submitted ID and creates one recalculation job per unique root product. Returns `202 Accepted` with the list of created jobs. If a job for a given root is already `PENDING` or `PROCESSING`, the affected IDs are returned in `skippedProductIds`. Intended to be called after a full batch import, not per individual product write. |
| [Listing recalculation jobs](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-list-recalculation-jobs)                              | Retrieves all dynamic variant recalculation jobs for the tenant. Supports optional filtering by job `status` (`PENDING`, `PROCESSING`, `FINISHED`, `FAILED`, `FAILED_PERMANENT`). Jobs are retained for approximately 30 days after reaching a terminal state and then automatically removed.                                                                                                                                                                                                   |
| [Retrieving a recalculation job](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-get-recalculation-job)                            | Retrieves the current status and details of a specific recalculation job by its ID. Use this endpoint to poll for job completion. Returns `404` if the job does not exist or has been removed after 30 days.                                                                                                                                                                                                                                                                                    |

##### Modified endpoints

| Endpoint                                                                                                                                                                                         | Description                                                                                                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Creating a new product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products)                  | Now accepts `DYNAMIC_VARIANT` as a valid `productType`. New fields: `parentVariantId`, `dynamicVariantType`, `sellable`, `ownVariantAttributes`.                                                                                                                                                          |
| [Upserting a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#put-product-tenant-products-productid)            | Now accepts `DYNAMIC_VARIANT` product creation and update payloads.                                                                                                                                                                                                                                       |
| [Partially updating a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#patch-product-tenant-products-productid) | Now accepts partial updates for `DYNAMIC_VARIANT` products.                                                                                                                                                                                                                                               |
| [Creating multiple products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products-bulk)         | Now accepts `DYNAMIC_VARIANT` products in bulk creation payloads.                                                                                                                                                                                                                                         |
| [Upserting multiple products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#put-product-tenant-products-bulk)         | Now accepts `DYNAMIC_VARIANT` products in bulk upsert payloads.                                                                                                                                                                                                                                           |
| [Retrieving a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products-productid)           | Response now includes `DYNAMIC_VARIANT`-specific fields: `variants` (root product, accumulated attributes), `ownVariantAttributes`, `inheritedVariantAttributes`, `parentVariantId`, `parentVariantPath`, `dynamicVariantType`, `sellable`, and extended `metadata` with hierarchy integrity information. |

##### New schemas

| Schema                                   | Description                                                                                                                                                                                                                                      |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dynamicVariantProductBase`              | Base schema for `DYNAMIC_VARIANT` products. Includes `parentVariantId`, `parentVariantPath`, `dynamicVariantType`, `sellable`, `ownVariantAttributes`, and `inheritedVariantAttributes`.                                                         |
| `dynamicVariantProductCreation`          | Schema for creating `DYNAMIC_VARIANT` products.                                                                                                                                                                                                  |
| `dynamicVariantProductsArray`            | Schema for arrays of `DYNAMIC_VARIANT` products (used in bulk endpoints).                                                                                                                                                                        |
| `dynamicVariantProductUpdate`            | Schema for updating `DYNAMIC_VARIANT` products.                                                                                                                                                                                                  |
| `dynamicVariantProductBulkUpdate`        | Schema for bulk-updating `DYNAMIC_VARIANT` products.                                                                                                                                                                                             |
| `variantAttribute`                       | Structured variant attribute object with localized `name`, `value.type` (`STRING`, `BOOLEAN`, `NUMBER`, `DECIMAL`), `value.qualifier` (canonical matching value), `value.name` (localized display label), and optional `value.unit` (unit code). |
| `dynamicVariantRecalculationRequest`     | Request body for the recalculation endpoint. Contains a `productIds` array (up to 1000 IDs).                                                                                                                                                     |
| `dynamicVariantRecalculationResponse`    | Response from the recalculation endpoint. Contains a `jobs` array and a `skippedProductIds` array.                                                                                                                                               |
| `dynamicVariantRecalculationJobResponse` | Represents a single recalculation job with `id`, `parentRoot`, `requestedByIds`, `status`, `createdAt`, `processingStartedAt`, `finishedAt`, `error`, and `attempts`.                                                                            |
| `dynamicVariantRecalculationJobStatus`   | Enum of job statuses: `PENDING`, `PROCESSING`, `FINISHED`, `FAILED`, `FAILED_PERMANENT`.                                                                                                                                                         |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-27" tags="major-change" %}
## Customer Service - contactEmail field cannot be unset once a value is present

##### Overview

The Customer Service has been updated so that the `contactEmail` field can no longer be unset through the customer profile **partial update (PATCH)** endpoints if it already contains a value. This restriction applies to both the customer-managed and tenant-managed API.

##### Updated endpoints

| Endpoint                                                                                                                                                                            | Description                                                              |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [Updating a customer profile (by customer)](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/account-and-profile#patch-customer-tenant-me)                     | The `contactEmail` field can no longer be unset once a value is present. |
| [Updating a customer profile (by tenant)](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#patch-customer-tenant-customers-customernumber) | The `contactEmail` field can no longer be unset once a value is present. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-27" tags="new-feature" %}
## Client Management Service - customer group role in Legal Entities

##### Overview

The `customerGroups` object in Legal Entity responses now includes an optional `role` property. This field represents the customer group role and is returned for GET endpoints.

##### Updated endpoints

| Endpoint                                                                                                                                                                                                                                                      | Description                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| [Retrieving all legal entities](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/legal-entities#get-customer-management-tenant-legal-entities)                                                  | Property `customerGroups.role` is now returned in the response. |
| [Searching with parameters for legal entities](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/legal-entities#post-customer-management-tenant-legal-entities-search)                           | Property `customerGroups.role` is now returned in the response. |
| [Retrieving a legal entity](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/legal-entities#get-customer-management-tenant-legal-entities-legalentityid)                                        | Property `customerGroups.role` is now returned in the response. |
| [Retrieving a legal entity with parent hierarchy](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/legal-entities#get-customer-management-tenant-legal-entities-legalentityid-parent-hierarchy) | Property `customerGroups.role` is now returned in the response. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-24" tags="new-feature" %}
## Cart Service - `cart.updated` event on any cart modification

##### Overview

The Cart Service now emits the `cart.updated` event whenever a cart is modified. This standardizes event behavior so downstream consumers can reliably react to all cart changes.

##### Updated endpoints

| Endpoint                                                                                                                                                                           | Description                                             |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| [Updating a cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#put-cart-tenant-carts-cartid)                                           | Emits `cart.updated` when cart-level data is changed.   |
| [Changing a cart site](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts-cartid-changesite)                          | Emits `cart.updated` when the cart site is changed.     |
| [Changing a cart currency](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts-cartid-changecurrency)                  | Emits `cart.updated` when the cart currency is changed. |
| [Refreshing a cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#put-cart-tenant-carts-cartid-refresh)                                 | Emits `cart.updated` when the cart is refreshed.        |
| [Merging carts](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts-cartid-merge)                                      | Emits `cart.updated` when carts are merged.             |
| [Adding a cart item to cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#post-cart-tenant-carts-cartid-items)                    | Emits `cart.updated` when a new item is added.          |
| [Adding multiple cart items to cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#post-cart-tenant-carts-cartid-itemsbatch)       | Emits `cart.updated` when items are added in batch.     |
| [Updating a cart item](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#put-cart-tenant-carts-cartid-items-itemid)                    | Emits `cart.updated` when an item is updated.           |
| [Deleting a cart item](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#delete-cart-tenant-carts-cartid-items-itemid)                 | Emits `cart.updated` when an item is removed.           |
| [Deleting all items from cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/cart-items#delete-cart-tenant-carts-cartid-items)                | Emits `cart.updated` when cart items are cleared.       |
| [Applying a discount to cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/discounts#post-cart-tenant-carts-cartid-discounts)                | Emits `cart.updated` when a discount is applied.        |
| [Removing all discounts from cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/discounts#delete-cart-tenant-carts-cartid-discounts)         | Emits `cart.updated` when all discounts are removed.    |
| [Removing a discount from cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/discounts#delete-cart-tenant-carts-cartid-discounts-discountid) | Emits `cart.updated` when a single discount is removed. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-23" tags="new-feature" %}
## AI Service - Agent Analytics

##### Overview

The AI Service has been enhanced with new analytics capabilities for agents. New endpoints are now available to retrieve per-agent execution counts and a comprehensive analytics bundle for the last four weeks, allowing for better tracking of agent usage and performance over time.

##### New endpoints

| Endpoint                                                                                                                                                                                                           | Description                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| [Retrieving agent analytics bundle for last four weeks](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-analytics#get-ai-service-tenant-agentic-analytics)      | Returns a single bundle of analytics for dashboards including request and session aggregates, resolution efficiency, and weekly trends. |
| [Retrieving per-agent execution counts by period](https://developer.emporix.io/api-documentation/api-guides/artificial-intelligence/ai-service/api-reference/agent-analytics#get-ai-service-tenant-agentic-analytics-executions) | Returns execution counts per agent for each calendar period (quarter, month, or week).                                                  |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-21" tags="improvement" %}
## Session Context Service - language attribute added to session context model

##### Overview

The Session Context Service has been updated with a new `language` attribute in the session context model. This attribute is now returned in session context GET responses and accepted in session context update requests.

##### Updated endpoints

| Endpoint                                                                                                                                                                       | Description                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| [Retrieving a session context](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/session-context/api-reference/session-management#get-session-context-tenant-context-sessionid)          | The response now includes the `language` attribute in the session context. |
| [Retrieving own session context](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/session-context/api-reference/own-session-management#get-session-context-tenant-me-context)           | The response now includes the `language` attribute in the session context. |
| [Partially updating own session context](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/session-context/api-reference/own-session-management#patch-session-context-tenant-me-context) | The `language` attribute is now accepted as an updatable field.            |
| [Updating a session context](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/session-context/api-reference/session-management#put-session-context-tenant-context-sessionid)            | The `language` attribute is now accepted as an updatable field.            |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-21" tags="improvement" %}
## Customer Service - session context attributes on anonymous login

##### Overview

The Customer Service has been updated to support passing optional session attributes — `currency`, `siteCode`, `language`, and `targetLocation` — when requesting an anonymous token. These attributes are set directly in the session context upon creation.

##### Updated endpoints

| Endpoint                                                                                                                                                                       | Description                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| [Requesting an anonymous token](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#get-customerlogin-auth-anonymous-login) | New optional parameters, updating session context upon anonymous token acquisition: `currency`, `siteCode`, `language`, `targetLocation`. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-13" tags="new-feature" %}
## Schema Service - custom instance scopes, owner, and type-scoped access

##### Overview

{% hint style="info" %}
This functionality is still under development and not yet fully complete. Updates to the Management Dashboard for this area are currently in progress.
{% endhint %}

The Schema Service now exposes finer-grained access for custom instances, returns ownership metadata on custom instances, and automatically provisions type-specific scopes when a custom entity type is created.

When a new custom schema type is created the platform provisions scopes for that type so clients can read and manage custom instances of that type using the `custom.{lowerCaseType}_*` pattern.

Custom instance APIs accept **one** of several scopes:

* **Read**:
  * `schema.custominstance_read`
  * `custom.{lowerCaseType}_read`
  * `custom.{lowerCaseType}_read_own`
* **Manage**:
  * `schema.custominstance_manage`
  * `custom.{lowerCaseType}_manage`
  * `custom.{lowerCaseType}_manage_own`

Tenant-wide scopes apply to all custom types, while type-specific scopes restrict access to a single custom entity type.

Custom instance responses include a read-only `owner` object indicating who created the instance: `type` (`EMPLOYEE`, `CUSTOMER`, or `SERVICE`), `userId`, and for customer owners an optional `legalEntityId`.

##### Updated endpoints

| Endpoint                                                                                                                                                                                          | Description                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [Creating a custom schema type](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-schema-type#post-schema-tenant-custom-entities)                      | Creating a new type provisions scopes for reading and managing custom instances of that type.               |
| [Upserting a custom schema type](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-schema-type#put-schema-tenant-custom-entities-id)                   | When the upsert creates a new type, scopes are provisioned for that type’s custom instances.                |
| [Retrieving all custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances)         | Authorization now accepts type-specific `read` / `read_own` scopes; each item includes an `owner` property. |
| [Retrieving a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances-id)         | Authorization now accepts type-specific `read` / `read_own` scopes; each item includes an `owner` property. |
| [Searching for custom instances](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances-search)  | Authorization now accepts type-specific `read` / `read_own` scopes; each item includes an `owner` property. |
| [Creating a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances)             | Authorization now accepts type-specific `manage` / `manage_own` scopes.                                     |
| [Upserting a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#put-schema-tenant-custom-entities-type-instances-id)          | Authorization now accepts type-specific `manage` / `manage_own` scopes.                                     |
| [Patching a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#patch-schema-tenant-custom-entities-type-instances-id)         | Authorization now accepts type-specific `manage` / `manage_own` scopes.                                     |
| [Deleting a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#delete-schema-tenant-custom-entities-type-instances-id)        | Authorization now accepts type-specific `manage` / `manage_own` scopes.                                     |
| [Creating custom instances in bulk](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#post-schema-tenant-custom-entities-type-instances-bulk) | Authorization now accepts type-specific `manage` / `manage_own` scopes.                                     |
| [Upserting custom instances in bulk](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#put-schema-tenant-custom-entities-type-instances-bulk) | Authorization now accepts type-specific `manage` / `manage_own` scopes.                                     |
| [Deleting custom instances in bulk](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#delete-schema-tenant-custom-entities-type-instances-bulk)        | Authorization now accepts type-specific `manage` / `manage_own` scopes.                                     |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-13" tags="new-feature" %}
## IAM Service - custom scopes and access controls

##### Overview

{% hint style="info" %}
This functionality is still under development and not yet fully complete. Updates to the Management Dashboard for this area are currently in progress.
{% endhint %}

The IAM Service lets tenants define **custom scopes** and manage them over dedicated APIs.

**Access control** responses now include the following properties:

* `domain` property
* `predefined` property - tells if the access control is system-defined or user-created
* `vendorAware` - tells if the access control is associated with vendor scopes

The endpoint for listing access controls supports the `q` search parameter. Additionally, it's now possible to create, update, and delete custom access controls.

##### New Endpoints

| Endpoint                                                                                                                                                                                       | Description                                 |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| [Retrieving all scopes](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/scopes#get-iam-tenant-scopes)                                           | New endpoint for retrieving scopes.         |
| [Retrieving a scope](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/scopes#get-iam-tenant-scopes-scopeid)                                      | New endpoint for retrieving a scope.        |
| [Upserting a custom scope](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/scopes#put-iam-tenant-scopes-scopeid)                                | New endpoint for upserting custom scopes.   |
| [Deleting a custom scope](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/scopes#delete-iam-tenant-scopes-scopeid)                              | New endpoint for deleting custom scopes.    |
| [Upserting an access control](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#put-iam-tenant-access-controls-accesscontrolid)   | New endpoint for upserting access controls. |
| [Deleting an access control](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#delete-iam-tenant-access-controls-accesscontrolid) | New endpoint for deleting access controls.  |

##### Updated endpoints

| Endpoint                                                                                                                                                                                      | Description                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| [Retrieving all access controls](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#get-iam-tenant-access-controls)               | Access control response now includes `domain`, `predefined`, and `vendorAware` properties; the endpoint now supports the `q` query parameter. |
| [Retrieving an access control](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#get-iam-tenant-access-controls-accesscontrolid) | Access control response now includes `domain`, `predefined`, and `vendorAware`.                                                               |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-07" tags="new-feature" %}
## Order Service - historical transitions endpoint for tenant-managed orders

##### Overview

Order Service has been enhanced by exposing information about history of order status changes.

##### Updated endpoints

| Endpoint                                                                                                                                                                                                                                | Description                                                              |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [Retrieving historical status transitions for a specific order](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#get-order-v2-tenant-salesorders-orderid-historical-transitions) | New endpoint returning historical order status transitions and metadata. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-07" tags="new-feature" %}
## Emporix SDK - Availability Service support

##### Overview

A new `1.2.2` version of the Emporix SDK has been released with support for the Availability Service.

A new `AvailabilityClient` has been introduced, providing full access to the Availability Service API. It enables managing product availability information including stock levels, availability flags, distribution channels, and popularity scores. Both single-product and bulk operations are supported.

##### New client

| Client             | Description                                                                                                                |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| AvailabilityClient | Declarative HTTP client for the Availability Service. Automatically registered as a Spring bean when tenant is configured. |

##### New methods

| Method                                      | Description                                                                                   |
| ------------------------------------------- | --------------------------------------------------------------------------------------------- |
| AvailabilityClient.createAvailability       | Creates a new availability entry for a specific product and site.                             |
| AvailabilityClient.bulkCreateAvailability   | Creates availability entries for multiple products in a single bulk operation.                |
| AvailabilityClient.upsertAvailability       | Creates or fully replaces the availability entry for a specific product and site.             |
| AvailabilityClient.bulkUpsertAvailability   | Creates or fully replaces availability entries for multiple products in a single bulk upsert. |
| AvailabilityClient.deleteAvailability       | Deletes the availability entry for a specific product and site.                               |
| AvailabilityClient.bulkDeleteAvailability   | Deletes availability entries for multiple products in a single bulk operation.                |
| AvailabilityClient.searchAvailability       | Searches for availability information across multiple products on a given site.               |
| AvailabilityClient.getAvailabilitiesForSite | Retrieves all availability entries for a specific site.                                       |
| AvailabilityClient.getAvailability          | Retrieves the availability details for a specific product on a specific site.                 |

##### New types

| Type                      | Description                                                                                                                                                                                    |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AvailabilityDto           | Request body for creating or upserting a single availability entry. Contains `stockLevel`, `available`, `popularity`, `distributionChannel`, `mixins`, `metadata`, and `bundleAvailabilities`. |
| AvailabilityBulkDto       | Extends `AvailabilityDto` with `productId` and `site` fields for use in bulk create and upsert operations.                                                                                     |
| AvailabilityDeleteBulkDto | Identifies an availability entry by `productId` and `site` for use in bulk delete operations.                                                                                                  |
| AvailabilityResponse      | Extends `AvailabilityDto` with `id`, `site`, `productId`, and `vendorId` fields returned by read operations.                                                                                   |
| DistributionChannel       | Enum representing the distribution channel of an availability entry. Possible values: `ASSORTMENT`, `HOME_DELIVERY`, `PICKUP`.                                                                 |

##### Known problems

We recommend to avoid creating new availabilities for the site `main`. More details in [API Reference](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#post-availability-tenant-availability-productid-site).
{% endupdate %}

{% update date="2026-04-02" tags="new-feature" %}
## Availability Service - new bulk processing endpoints

##### Overview

The Availability Service has been enhanced with bulk processing endpoints allowing for creating, upserting and deleting product availabilities in bulk up to 200 elements.

##### New endpoints

| Endpoint                                                                                                                                                                                    | Description                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [Creating multiple product availabilities](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#post-availability-tenant-availability-bulk)                  | Creates new product availabilities specified by product ID and site.     |
| [Upserting multiple product availabilities](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#put-availability-tenant-availability-bulk)                  | Creates/updates product availabilities specified by product ID and site. |
| [Deleting multiple availability information of a product](https://developer.emporix.io/api-documentation/api-guides/orders/availability/api-reference/availabilities#delete-availability-tenant-availability-bulk) | Deletes product availabilities specified by product ID and site.         |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-04-01" tags="improvement" %}
## IAM Service - last login information exposed in user GET endpoints

##### Overview

IAM Service has been enhanced by exposing information about user's last login in selected user GET endpoints.

##### Updated endpoints

| Endpoint                                                                                                                                                                 | Description                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| [Retrieving a list of users](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/management-dashboard-users#get-iam-tenant-users)                      | The `lastLogin` field has been added the response body. |
| [Retrieving a user of the `EMPLOYEE` type](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/management-dashboard-users#get-iam-tenant-users-userid) | The `lastLogin` field has been added the response body. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-03-27" tags="new-feature" %}
## Schema Service - support for `CART_ITEM` and `ORDER_ENTRY` type

##### Overview

Schema Service has been extended with new schema types - `CART_ITEM`, `ORDER_ENTRY`.

##### Updated endpoints

| Endpoint                                                                                                                                       | Description                                                                                           |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas)   | The `CART_ITEM` and `ORDER_ENTRY` schema type has been added and can now be used in the request body. |
| [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id) | The `CART_ITEM` and `ORDER_ENTRY` schema type has been added and can now be used in the request body. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-03-23" tags="improvement" %}
## Emporix SDK cartItem type replacement

##### Overview

A new version `1.2.1` of the Emporix SDK has been released, introducing the following change:

* The `type` field has been removed from the `UpdateCartItem` DTO and replaced with `itemType`.

##### Updated DTO

| DTO                 | Description                                                                           |
| ------------------- | ------------------------------------------------------------------------------------- |
| UpdateCartItem.java | The `type` field has been removed and replaced with `itemType` to align with the API. |

##### Known Issues

If your code previously relied on the `type` field, it will no longer compile. Note, however, that this field was ignored by the Emporix API in earlier versions.
{% endupdate %}

{% update date="2026-03-20" tags="new-feature" %}
## Returns Service - calculated price properties for returns

##### Overview

The `Return` object has been extended with new calculated price properties that provide a detailed net, gross, and tax breakdown derived from the order entry's `calculatedPrice.finalPrice`.

The following new properties have been introduced:

* **`calculatedUnitPrice`** on return items — unit price derived from the order entry's `calculatedPrice.finalPrice` divided by the order entry amount. Includes discounts and fees.
* **`calculatedPrice`** on return items — total calculated price for the returned quantity of the item, computed as `calculatedUnitPrice` multiplied by the returned quantity.
* **`calculatedPrice`** on the return level — aggregated calculated price across all returned items.

Each calculated price object contains `netValue`, `grossValue`, `taxValue`, `taxCode`, and `taxRate` fields.

##### Updated endpoints

| Endpoint                                                                                                                                                     | Description                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| [Retrieving a list of returns](https://developer.emporix.io/api-documentation/api-guides/orders/returns/api-reference/returns#get-return-tenant-returns)        | New properties `calculatedUnitPrice` and `calculatedPrice` on return items, and `calculatedPrice` on the return level. |
| [Retrieving a single return](https://developer.emporix.io/api-documentation/api-guides/orders/returns/api-reference/returns#get-return-tenant-returns-returnid) | New properties `calculatedUnitPrice` and `calculatedPrice` on return items, and `calculatedPrice` on the return level. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-03-19" tags="new-feature" %}
## Sequential ID Service - new schema removal endpoint

##### Overview

The Sequential ID Service has been enhanced with a new delete endpoint that allows for removing schemas by ID.

##### New endpoints

| Endpoint                                                                                                                                                              | Description                                        |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| [Removing schema by ID](https://developer.emporix.io/api-documentation/api-guides/utilities/sequential-id/api-reference/sequential-ids-management#delete-sequential-id-tenant-schemas-schemaid) | New endpoint that allows for schema removal by ID. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-03-16" tags="new-feature" %}
## Order Service - checkout property for sales orders

##### Overview

The sales order resource has been extended with a new `checkout` boolean field.

* This field can be provided only when creating an order.
* It is included only in tenant-managed order responses (not in customer-managed order responses).
* When set to `true`, it enforces that only one order can be created per cart ID.
* Orders created through the checkout flow have this flag set to `true` by default.

##### Updated endpoints

| Endpoint                                                                                                                                                                             | Description                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------- |
| [Creating a new order](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#post-order-v2-tenant-salesorders)                     | Property `checkout` has been introduced. |
| [Retrieving orders](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#get-order-v2-tenant-salesorders)                         | Property `checkout` has been introduced. |
| [Searching for orders](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#post-order-v2-tenant-salesorders-search)              | Property `checkout` has been introduced. |
| [Retrieving a specific order by ID](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#get-order-v2-tenant-salesorders-orderid) | Property `checkout` has been introduced. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-03-12" tags="deprecated" %}
## Order Service - hybris-count header deprecated

##### Overview

The `hybris-count` response header is deprecated as the same information is provided by the `X-Total-Count` header. The `hybris-count` will be removed on **2026-09-14**

The `hybris-count` response header:

* Returns the order count in a number of GET endpoints
* Information provided by the header duplicates the information already provided by the `X-Total-Count` header

##### Affected endpoints

| Endpoint                                                                                                                                                                    | Description                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [Retrieving a list of orders](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-customer-managed#get-order-v2-tenant-orders)         | Response header `hybris-count` is deprecated, `X-Total-Count` should be used instead. |
| [Retrieving orders](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#get-order-v2-tenant-salesorders)                | Response header `hybris-count` is deprecated, `X-Total-Count` should be used instead. |
| [Retrieving the number of orders](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#head-order-v2-tenant-salesorders) | Response header `hybris-count` is deprecated, `X-Total-Count` should be used instead. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-03-10" tags="new-feature" %}
## Customer Service - SSO customer authentication based on token exchange

##### Overview

The Customer Service exposes a new endpoint that provides the possibility to authenticate customers using token exchange approach. It allows you to exchange an external access token from a chosen identity provider for an Emporix customer access token.

##### New endpoints

| Endpoint                                                                                                                                                                                                                                                    | Description                                                 |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [Exchanging an external access token for an Emporix customer token](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer--tenant-exchangeauthtoken) | A new endpoint for token exchange authentication mechanism. |

##### Known problems

There are no known problems.

##### Documentation

For more information, refer to the [SSO with Token Exchange](../quickstart/authentication-and-authorization/token-exchange.md).
{% endupdate %}

{% update date="2026-03-09" tags="improvement" %}
## Emporix SDK - Product API skipRelatedItemsValidation support

##### Overview

A new `1.2.0` version of the Emporix SDK has been released with support for the `skipRelatedItemsValidation` query parameter in product create, update, partial update, and bulk operations.

When set to `true`, the validation that checks whether related products exist is skipped. This is useful during data loading scenarios where related products may not yet exist and will be created later.

**Important:** The `skipRelatedItemsValidation` parameter is only respected when the `allowToSkipRelatedProductsValidation` system setting is set to `true`. Otherwise, it is disregarded.

##### Updated methods

| Method                               | Description                                         |
| ------------------------------------ | --------------------------------------------------- |
| ProductClient.createProduct          | Added `skipRelatedItemsValidation` query parameter. |
| ProductClient.bulkCreateProducts     | Added `skipRelatedItemsValidation` query parameter. |
| ProductClient.upsertProduct          | Added `skipRelatedItemsValidation` query parameter. |
| ProductClient.bulkUpsertProduct      | Added `skipRelatedItemsValidation` query parameter. |
| ProductClient.partiallyUpdateProduct | Added `skipRelatedItemsValidation` query parameter. |

##### Known problems

A new `skipRelatedItemsValidation` parameter has been added to the method signatures of `createProduct`, `bulkCreateProducts`, `upsertProduct`, `bulkUpsertProduct`, and `partiallyUpdateProduct`. This is a breaking change — existing callers of these methods will need to be updated to pass the additional parameter (use `null` to preserve the previous default behavior).
{% endupdate %}

{% update date="2026-03-09" tags="improvement" %}
## Product Service - skip related items validation

##### Overview

A new query parameter `skipRelatedItemsValidation` has been added to product creation and update endpoints. When set to `true`, the validation that checks whether related products exist is skipped. This is useful during data loading scenarios where related products may not yet exist and will be created later.

**Important:** The `skipRelatedItemsValidation` parameter is only respected when the `allowToSkipRelatedProductsValidation` system setting is set to `true`. Otherwise, it is disregarded.

##### Modified endpoints

| Endpoint                                                                                                                                                                                         | Description                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| [Creating a new product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products)                  | New query parameter `skipRelatedItemsValidation` added. |
| [Upserting a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#put-product-tenant-products-productid)            | New query parameter `skipRelatedItemsValidation` added. |
| [Partially updating a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#patch-product-tenant-products-productid) | New query parameter `skipRelatedItemsValidation` added. |
| [Creating multiple products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products-bulk)         | New query parameter `skipRelatedItemsValidation` added. |
| [Upserting multiple products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#put-product-tenant-products-bulk)         | New query parameter `skipRelatedItemsValidation` added. |

##### New system setting

| Setting                                | Description                                                                                                                                                                      |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `allowToSkipRelatedProductsValidation` | When set to `true`, it allows the `skipRelatedItemsValidation` query parameter to take effect. If this setting is `false` or not configured, the query parameter is disregarded. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-02-24" tags="improvement" %}
## Emporix SDK - price list prices q param search support

##### Overview

A new version of the Emporix SDK has been released with the following changes:

* support for the `q` query parameter in the price list prices retrieval endpoint
* support for the new price list prices search endpoint

##### New methods

| Method                            | Description                                                                 |
| --------------------------------- | --------------------------------------------------------------------------- |
| PriceListPriceClient.searchPrices | New method that allows searching for price list prices with a request body. |

##### Updated methods

| Method                         | Description                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------- |
| PriceListPriceClient.getPrices | Added support for the standard `q` query parameter to filter price list prices. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-02-20" tags="improvement" %}
## Price Service - new search endpoint and query parameter for price list prices

##### Overview

The Price Service has been enhanced with a new search endpoint that allows searching for prices assigned to a price list using a request body. Additionally, the existing GET prices endpoint now supports the `q` query parameter for filtering results.

##### New endpoints

| Endpoint                                                                                                                                                                                                                                    | Description                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| [Searching for prices assigned to a price list](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices-assigned-to-price-lists#post-price-tenant-price-lists-pricelistid-prices-search) | New endpoint that allows searching for price list prices with a request body. |

##### Updated endpoints

| Endpoint                                                                                                                                                                                                                             | Description                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| [Retrieving all prices assigned to a price list](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices-assigned-to-price-lists#get-price-tenant-price-lists-pricelistid-prices) | Added support for the standard `q` query parameter to filter price list prices. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-02-12" tags="new-feature" %}
## Emporix SDK - restrictions support

##### Overview

A new `1.1.1` version of the Emporix SDK has been released with the following changes:

* support for the `restrictions`
* fixes to the `deliveryWindowValidations` client path

##### Updated types

| Type                               | Description                                  |
| ---------------------------------- | -------------------------------------------- |
| CartResponse                       | Property `restriction` has been introduced.  |
| CreateCart                         | Property `restriction` has been introduced.  |
| UpdateCart                         | Property `restriction` has been introduced.  |
| OrderCommon                        | Property `restriction` has been introduced.  |
| OrderPartialUpdateRequest          | Property `restriction` has been introduced.  |
| CustomerCommon                     | Property `restriction` has been introduced.  |
| CommonCustomerPartialUpdateRequest | Property `restriction` has been introduced.  |
| LegalEntityCommonDto               | Property `restrictions` has been introduced. |

##### Known problems

All args constructors require the new parameters. Use the builders to avoid breaking changes in the future.
{% endupdate %}

{% update date="2026-02-11" tags="new-feature" %}
## Quote Service - restriction property for quotes

##### Overview

The `Quote` object was extended with a new `restriction` property. This property is an access control identifier that determines who can view or manage the quote.

The `restriction` field:

* Restricts quote visibility based on scope permissions
* Users can only query and view quotes whose `restriction` value matches one of their authorized restrictions

##### Updated endpoints

| Endpoint                                                                                                                                                            | Description                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| [Creating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes)                     | Property `restriction` has been introduced. |
| [Retrieving quotes](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#get-quote-tenant-quotes)                     | Property `restriction` has been introduced. |
| [Retrieving a single quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#get-quote-tenant-quotes-quoteid)     | Property `restriction` has been introduced. |
| [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid)  | Property `restriction` has been introduced. |
| [Retrieving quote history](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-history#get-quote-tenant-quotes-quoteid-history) | Property `restriction` has been introduced. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-02-11" tags="new-feature" %}
## Customer Service - restriction property for customers

##### Overview

The `Customer` object was extended with a new `restriction` property. This property is an access control identifier that determines who can view or manage the customer.

The `restriction` field:

* Restricts customer visibility based on scope permissions
* Users can only query and view customers whose `restriction` value matches one of their authorized restrictions

##### Updated endpoints

| Endpoint                                                                                                                                                                                                        | Description                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| [Creating a customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#post-customer-tenant-customers)                         | Property `restriction` has been introduced. |
| [Retrieving all customers](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#get-customer-tenant-customers)                     | Property `restriction` has been introduced. |
| [Searching for customers](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#post-customer-tenant-customers-search)              | Property `restriction` has been introduced. |
| [Retrieving a customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#get-customer-tenant-customers-customernumber)         | Property `restriction` has been introduced. |
| [Upserting a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#put-customer-tenant-customers-customernumber)  | Property `restriction` has been introduced. |
| [Updating a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#patch-customer-tenant-customers-customernumber) | Property `restriction` has been introduced. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-02-11" tags="new-feature" %}
## Order Service - restriction property for orders

##### Overview

The `Order` object was extended with a new `restriction` property. This property is an access control identifier that determines who can view or manage the order.

The `restriction` field:

* Restricts order visibility based on scope permissions
* Users can only query and view orders whose `restriction` value matches one of their authorized restrictions

##### Updated endpoints

| Endpoint                                                                                                                                                                             | Description                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------- |
| [Creating a new order](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#post-order-v2-tenant-salesorders)                     | Property `restriction` has been introduced. |
| [Retrieving orders](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#get-order-v2-tenant-salesorders)                         | Property `restriction` has been introduced. |
| [Searching for orders](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#post-order-v2-tenant-salesorders-search)              | Property `restriction` has been introduced. |
| [Retrieving a specific order by ID](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#get-order-v2-tenant-salesorders-orderid) | Property `restriction` has been introduced. |
| [Updating an order](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#put-order-v2-tenant-salesorders-orderid)                 | Property `restriction` has been introduced. |
| [Partially updating an order](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-tenant-managed#patch-order-v2-tenant-salesorders-orderid)     | Property `restriction` has been introduced. |
| [Retrieving a list of orders](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-customer-managed#get-order-v2-tenant-orders)                  | Property `restriction` has been introduced. |
| [Retrieving order details](https://developer.emporix.io/api-documentation/api-guides/orders/order/api-reference/orders-customer-managed#get-order-v2-tenant-orders-orderid)             | Property `restriction` has been introduced. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-02-11" tags="new-feature" %}
## Cart Service - restriction property for carts

##### Overview

The `Cart` object was extended with a new `restriction` property. This property is an access control identifier that determines who can view or manage the cart.

The `restriction` field:

* Restricts cart visibility based on scope permissions
* Users can only query and view carts whose `restriction` value matches one of their authorized restrictions

##### Updated endpoints

| Endpoint                                                                                                                                      | Description                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| [Creating a new cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts)        | Property `restriction` has been introduced. |
| [Updating a cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#put-cart-tenant-carts-cartid)      | Property `restriction` has been introduced. |
| [Retrieving all carts](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#get-cart-tenant-carts)        | Property `restriction` has been introduced. |
| [Retrieving a cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#get-cart-tenant-carts-cartid)    | Property `restriction` has been introduced. |
| [Searching for carts](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts-search) | Property `restriction` has been introduced. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-02-11" tags="new-feature" %}
## Client Management Service - restrictions property for Legal Entities

##### Overview

The `LegalEntity` object was extended with a new `restrictions` property. This property is an access control identifier that determines who can view or manage the LegalEntity.

The `restrictions` field:

* Restricts Legal Entities visibility based on scope permissions
* Users can only query and view Legal Entities and Contact Assignments whose `restrictions` value matches one of their authorized restrictions

##### Updated endpoints

| Endpoint                                                                                                                                                                                                                                                      | Description                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| [Retrieving all legal entities](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/legal-entities#get-customer-management-tenant-legal-entities)                                                  | Property `restrictions` has been introduced.             |
| [Creating legal entity](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/legal-entities#post-customer-management-tenant-legal-entities)                                                         | Property `restrictions` has been introduced.             |
| [Searching with parameters for legal entities](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/legal-entities#post-customer-management-tenant-legal-entities-search)                           | Property `restrictions` has been introduced.             |
| [Retrieving a legal entity](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/legal-entities#get-customer-management-tenant-legal-entities-legalentityid)                                        | Property `restrictions` has been introduced.             |
| [Upserting a legal entity](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/legal-entities#put-customer-management-tenant-legal-entities-legalentityid)                                         | Property `restrictions` has been introduced.             |
| [Retrieving a legal entity with parent hierarchy](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/legal-entities#get-customer-management-tenant-legal-entities-legalentityid-parent-hierarchy) | Property `restrictions` has been introduced.             |
| [Retrieving all contact assignments](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/contact-assignments#get-customer-management-tenant-contact-assignments)                                   | Property `legalEntity.restrictions` has been introduced. |
| [Retrieving a contact assignment](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/client-management/api-reference/contact-assignments#get-customer-management-tenant-contact-assignments-contactassignmentid)                  | Property `legalEntity.restrictions` has been introduced. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-02-11" tags="new-feature" %}
## IAM Service - restrictions and restrictionAware properties

##### Overview

**restrictions property for groups**

The `Group` object was extended with a new `restrictions` property. This property limits the visibility of permission-aware entities for users based on scope permissions.

**restrictionAware property for access controls**

The `AccessControl` object was extended with a new `restrictionAware` property. This property determines whether an access control generates scopes with restriction suffixes when assigned to a group that has restrictions defined.

When `restrictionAware` is set to `true`, the generated scopes will include restrictions (e.g., `order.order_manage--DE`) based on the group's restrictions list. When `false`, scopes are generated without restriction suffixes regardless of the group's restrictions.

##### Updated endpoints

**Groups**

| Endpoint                                                                                                                                                  | Description                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| [Creating a new group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#post-iam-tenant-groups)      | Property `restrictions` has been introduced. |
| [Upserting a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#put-iam-tenant-groups-groupid)  | Property `restrictions` has been introduced. |
| [Retrieving all groups](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#get-iam-tenant-groups)      | Property `restrictions` has been introduced. |
| [Retrieving a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#get-iam-tenant-groups-groupid) | Property `restrictions` has been introduced. |

**Access Controls**

| Endpoint                                                                                                                                                                                                      | Description                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [Retrieving all access controls](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#get-iam-tenant-access-controls)                               | Property `restrictionAware` has been introduced.                             |
| [Retrieving an access control](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#get-iam-tenant-access-controls-accesscontrolid)                 | Property `restrictionAware` has been introduced.                             |
| [Retrieving all access controls assigned to a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#get-iam-tenant-groups-groupid-access-controls)     | Property `restrictionAware` has been introduced.                             |
| [Retrieving all access controls assigned to a user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-access-controls)         | Property `restrictionAware` has been introduced.                             |
| [Retrieving user access controls for a resource](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-access-controls-resourceid) | Property `restrictionAware` has been introduced.                             |
| [Retrieving all access controls assigned to the current user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-me-access-controls)   | Property `restrictionAware` has been introduced.                             |
| [Retrieving all access control templates](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-control-templates#get-iam-tenant-templates)                   | Property `restrictionAware` has been introduced in expanded access controls. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-02-06" tags="new-feature" %}
## IAM Service - new endpoint for retrieving own user

##### Overview

A new endpoint has been added to allow users to retrieve their own user information.

##### New endpoints

| Endpoint                                                                                                                                                                 | Description                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| [Retrieving own user](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/management-dashboard-users#get-iam-tenant-users-me) | Retrieves the currently authenticated user along with the groups this user belongs to. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-02-04" tags="improvement" %}
## Product Service - category and customer segment IDs no longer in preview

##### Overview

The `customerSegmentIds` and `categoryIds` fields in product retrieval responses are now fully operational and no longer in preview mode.

##### Modified endpoints

| Endpoint                                                                                                                                                                               | Description                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| [Searching for products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products-search) | The `customerSegmentIds` and `categoryIds` attributes are now fully operational. |
| [Retrieving all products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products)        | The `customerSegmentIds` and `categoryIds` attributes are now fully operational. |
| [Retrieving a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products-productid) | The `customerSegmentIds` and `categoryIds` attributes are now fully operational. |

##### Known problems

There are no known problems.
{% endupdate %}

{% update date="2026-01-08" tags="new-feature" %}
## Configuration Service - New properties for configurations

##### Overview

The `Configuration` and `Client Configuration` objects were extended with following properties:

* `readOnly`
* `restricted`
* `description`
* `schemaUrl`

##### Updated endpoints

| Endpoint                                                                                                                                                                                                                               | Description                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| [Retrieving configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/tenant-configurations#get-configuration-tenant-configurations)                                    | Properties `readOnly`, `restricted`, `description` and `schemaUrl` have been introduced. |
| [Creating configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/tenant-configurations#post-configuration-tenant-configurations)                                     | Properties `readOnly`, `restricted`, `description` and `schemaUrl` have been introduced. |
| [Retrieving a configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/tenant-configurations#get-configuration-tenant-configurations-propertykey)                       | Properties `readOnly`, `restricted`, `description` and `schemaUrl` have been introduced. |
| [Updating a configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/tenant-configurations#put-configuration-tenant-configurations-propertykey)                         | Properties `readOnly`, `restricted`, `description` and `schemaUrl` have been introduced. |
| [Retrieving client configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/client-configurations#get-configuration-tenant-clients-client-configurations)              | Properties `readOnly`, `restricted`, `description` and `schemaUrl` have been introduced. |
| [Creating client configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/client-configurations#post-configuration-tenant-clients-client-configurations)               | Properties `readOnly`, `restricted`, `description` and `schemaUrl` have been introduced. |
| [Retrieving a client configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/client-configurations#get-configuration-tenant-clients-client-configurations-propertykey) | Properties `readOnly`, `restricted`, `description` and `schemaUrl` have been introduced. |
| [Updating a client configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/client-configurations#put-configuration-tenant-clients-client-configurations-propertykey)   | Properties `readOnly`, `restricted`, `description` and `schemaUrl` have been introduced. |
| [Retrieving global configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/global-configurations)                                                                     | Properties `readOnly`, `restricted`, `description` and `schemaUrl` have been introduced. |

##### Known problems

There are no known problems.
{% endupdate %}
{% endupdates %}
