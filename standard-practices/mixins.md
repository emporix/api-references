---
seo:
  title: Mixins
  description: Standard practices
toc:
  enable: true
tocMaxDepth: 3
editPage:
  disable: true
label: Mixins
icon: diamonds-4
layout:
  width: wide
description: Mixins let you extend business resources with custom properties by defining JSON schemas, hosting them, and referencing them in resource metadata for flexible, schema-driven data enrichment.
---

# Mixins

Mixins are custom properties that you can use to describe your business resources in more details. Mixins can be applied to most objects in the Emporix API.\
Learn more about mixin schemas in [Schema Service](../utilities/schema/).

## APIs that support mixins

The following APIs and services support mixins in their data models:

### Core entities (with Schema Service support)
These entities support mixin schema creation through the [Schema Service API](../utilities/schema/):
- **Brand** - Brand Service
- **Cart** - Cart Service
- **Catalog** - Catalog Service
- **Category** - Category Tree Service
- **Company** - Client Management Service  
- **Coupon** - Coupon Service
- **Custom Entities** and **Custom Instances**
- **Customer** - Customer Service / Customer Management Service
- **Media** - Media Service
- **Customer Address** - Customer Service
- **Label** - Label Service
- **Location** - Vendor Service
- **Order** - Order Service
- **Availability** - Availability Service
- **Price List** - Price Service
- **Product** - Product Service
- **Quote** - Quote Service
- **Return** - Returns Service
- **Site** - Site Settings Service
- **Vendor** - Vendor Service

### Additional mixin support 
These services accept mixins in their API requests and responses, but require manually created JSON schemas (not supported through Schema Service schema creation):
- **Customer, Item, and Group Assignments** - Customer Segments Service
- **Customer Segments** - Customer Segments Service
- **Groups** - IAM Service (supports `mixins` field directly, without `metadata.mixins`)
- **Locations and Contact Assignment** - Client Management Service 
- **Prices** - Price Service
- **Returns** - Returns Service
- **Shopping List** - Shopping List Service
- **Agents and MCP Servers** - AI Service (schema-validated `mixins` and `metadata.mixins`; schemas are hosted and referenced manually)


{% hint style="warning" %}
**Note:** For services that don't support schema creation through the Schema Service API, you need to manually create and host your JSON schema, then reference it in the `metadata.mixins` field when using mixins with those APIs. See the [Schema Service tutorial](../utilities/schema/schema.md#how-to-create-a-more-complex-schema) for details on creating references with manually defined JSON schemas.
{% endhint %}

## Schemas

To apply a mixin to a resource, you need to define the mixin schema in the form of a JSON Schema object. Mixin schemas need to be uploaded to a hosting service and then referenced in a resource's mixin metadata.

Here's an example of a JSON schema that defines custom delivery options for customers:

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "description": "Mixin schema for delivery options.",
  "properties": {
    "packaging": {
      "type": ["string", "null"],
      "description": "Delivery packaging."
    },
    "hint": {
      "type": ["string", "null"],
      "description": "Additional information from the customer."
    },
    "substituteProduct": {
      "type": ["boolean"],
      "default": false,
      "description": "Flag indicating whether products that are out of stock can be substituted."
    }
  }
}
```

## Usage example

Here's an example of custom delivery options applied inside a `Customer` object with the schema referenced in mixin metadata:

```json
{
  "mixins": {
    "deliveryOptions": {
      "packaging": "Paper",
      "hint": "If we are not home, the package can be left in front of the door.",
      "substituteProduct": true
    }
  },
  "metadata": {
    "mixinMetadata": {
      "mixins": {
        "deliveryOptions": "https://res.cloudinary.com/saas-ag/raw/upload/schemata/deliveryOptionsMixIn.v6.json"
      }
    }
  }
}
```

## How to add mixins to an object

{% hint style="warning" %}
The procedure below presents applying mixins to a `Customer` object.
{% endhint %}

1. Define your mixin schema.

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "description": "Mixin schema for delivery options.",
  "properties": {
    "packaging": {
      "type": ["string", "null"],
      "description": "Delivery packaging."
    },
    "hint": {
      "type": ["string", "null"],
      "description": "Additional information from the customer."
    },
    "substituteProduct": {
      "type": ["boolean"],
      "default": false,
      "description": "Flag indicating whether products that are out of stock can be substituted."
    }
  }
}
```

2. Upload your schema to a hosting service and save its URL.
3. Update an object with mixins and the mixin schema.

```bash
curl -i -X PATCH \
  'https://api.emporix.io/customer/{tenant}/customers/{customerNumber}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "contactEmail": "example@customer.com",
    "active": true,
    "mixins": {
      "deliveryOptions": {
        "packaging": "Paper",
        "hint": "If we are not home, the package can be left in front of the door.",
        "substituteProduct": true
      }
    },
    "metadata": {
      "mixins": {
        "deliveryOptions": "{{schemaURL}}"
      }
    }
  }
```

## Site-aware mixins

Site-aware mixins are supported for **products** and **custom instances** only. They let those resources store per-site overlay values on top of a shared base mixin. The product stays the same across sites, and site-aware mixins let you add attribute values per site. For how site codes fit the wider platform model, see [Multi-Site Architecture](../quickstart/multisites.md).

Mark the mixin schema with `siteAware: true` in Schema Service. On the product or custom instance, use the same mixin key you would use without site awareness (`{mixinName}` under `mixins` and `metadata.mixins`), then store overlays under `{mixinName}__{siteCode}`, where `{siteCode}` matches a site code in your tenant. Declare only the base mixin name in `metadata.mixins`. Overlay values are validated against the same JSON Schema URL as the base mixin.

When you send the `emporix-site` header on a read request, Product Service or Schema Service deep-merges the overlay whose `{siteCode}` matches that header into the base mixin and returns only the merged base keys. Nested objects are merged recursively. Non-null, non-object values in the overlay replace the base value. A null overlay node does not clear the base value. If there is no overlay for that site, the base mixin is returned. Without the header, base and overlay keys are returned as stored. If mixin fields are localized, `Accept-Language` is applied to the merged result when `emporix-site` is present.

{% hint style="info" %}
Schema Service rejects overlay keys on custom instances when the mixin schema is not site-aware. Product Service does not reject overlay keys when the schema is not marked `siteAware`. Send overlays only for schemas marked `siteAware: true` in Schema Service.
{% endhint %}

For step-by-step procedures, see:

* [How to create a site-aware mixin schema](../utilities/schema/schema.md#how-to-create-a-site-aware-mixin-schema)
* [How to use site-aware mixins on products](../products-labels-and-brands/product-service/product.md#how-to-use-site-aware-mixins-on-products)

Custom instances use the same overlay key pattern and `emporix-site` read behavior on the [Schema Service custom instance endpoints](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance).

## Localized mixin attributes

Mixin schemas can mark `TEXT` attributes as localized. With the tenant configuration `languageSchemaVersion` set to `v2`, you can also localize `OBJECT` attributes and array items of localized `TEXT` or `OBJECT`. Under `v2`, those fields store language-keyed maps. Under `v1`, localized mixin `TEXT` values can still use `[{language,value}]` arrays. On product and custom-instance reads, `Accept-Language` filters v2 maps to a single preferred language key and leaves v1 arrays unchanged.

For the workflow, localization rules, and migration notes, see [How to use localized OBJECT mixin attributes](../utilities/schema/schema.md#how-to-use-localized-object-mixin-attributes). For first-class localized fields such as product `name`, see [Translations](translations.md).

## Read-only mixin attributes

Mark a mixin attribute as read-only when customers must see the value but not change it, for example a customer number that your ERP system assigns. When you create the schema with the [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) endpoint, set the attribute's `metadata.readOnly` to `true`. The generated JSON schema then contains `"readOnly": true` for that property. In a JSON schema that you host yourself, add `"readOnly": true` to the property. In Management Dashboard, enable **ReadOnly** for the field (see [Mixin Schemas](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/management-dashboard/settings/mixin-schemas#defining-a-schema-manually)).

{% hint style="warning" %}
Only the Customer Service enforces `readOnly`, and only for mixins of customers and customer addresses. For other resources, such as products, orders, carts, quotes, or custom entities, the API does not check the flag. Management Dashboard shows such a field as non-editable, but anyone who can update the resource can still change the field through the API. Do not rely on `readOnly` to protect data outside customers and customer addresses.
{% endhint %}

Whether the Customer Service enforces `readOnly` depends on the caller:

* Customers – a sign-up request cannot set a read-only property, and a request with a customer access token cannot set or change one in the customer's profile or addresses.
* B2B company admins – a request with `customer.customer_manage_own` and without `customer.customer_manage` cannot set or change a read-only property of another customer in the same company.
* Merchants and integrations – a request with `customer.customer_manage`, or with the deprecated `customer.customer_create` or `customer.customer_update` scope, can set and change read-only properties without restriction.

A rejected request returns `400` with a message that lists the paths of the read-only properties, for example `Mixin properties are read-only and cannot be changed: mixins.erp.sapNumber`. Nothing is stored. Sending the stored value back unchanged is accepted, so a storefront can save the whole profile it retrieved. Removing a read-only value or setting it to `null` counts as a change. A read-only object or array is protected as a whole, including its nested fields and elements.

When a customer or an address is updated, the check uses the schema https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/ stored on it as well as the https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/ sent in `metadata.mixins`. On updates, leaving out `metadata.mixins`, or pointing it at a schema that does not mark the property as read-only, does not lift the restriction.

For a restricted caller, a request is also rejected with `400` when a mixin schema cannot be loaded or is too complex to check (`Mixin schema cannot be loaded: {url}`), or when the check does not finish in time (`Mixin properties could not be checked for read-only changes in time`).

The following endpoints check read-only mixin properties:

* [Creating a new customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-signup) – sign-up
* [Updating a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/account-and-profile#patch-customer-tenant-me) – the logged-in customer's profile
* [Adding a customer address](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/addresses#post-customer-tenant-me-addresses) – a new address of the logged-in customer
* [Updating a customer address](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/addresses#patch-customer-tenant-me-addresses-addressid) – an address of the logged-in customer
* [Creating a customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#post-customer-tenant-customers) – B2B company admins only
* [Upserting a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#put-customer-tenant-customers-customernumber) – B2B company admins only
* [Updating a customer profile](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#patch-customer-tenant-customers-customernumber) – B2B company admins only

## Updating and removing mixins

How you update or remove mixins depends on the API.

### Product Service

The [Partially updating a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#patch-product-tenant-products-productid) endpoint keeps mixin names that you omit from the request. It merges sent mixin fields recursively. A `null` value does not remove a mixin.

To remove a mixin, retrieve the product and send a full replacement to the [Upserting a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#put-product-tenant-products-productid) endpoint with `partial=false`. Omit the mixin from `mixins` and `metadata.mixins`. For the full procedure, see [How to update product mixins](../products-labels-and-brands/product-service/product.md#how-to-update-product-mixins).

### Quote Service and Schema Service

The [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) and [Patching a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#patch-schema-tenant-custom-entities-type-instances-id) endpoints use `add`, `replace`, and `remove` operations on mixin paths. You can send the operation names in lowercase or uppercase. Both endpoints can remove a mixin without replacing the entire resource.
