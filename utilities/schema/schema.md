---
seo:
  title: Schema Service Tutorials
icon: graduation-cap
layout:
  width: wide
---

# Schema Tutorial

With the Schema Service you can easily create and manage customized/industry-specific fields for different types in Management Dashboard. The new fields appear in a separate tab when you create an instance of the extended type.

## Supported entity types for schema creation

When creating a mixin schema through the Schema Service API, you can select from the following entity types: `availability`, `brand`, `cart`, `cart_item`, `catalog`, `category`, `classification`, `company`, `coupon`, `customer`, `customer_address`, `custom_entity`, `label`, `location`, `media`, `order`, `order_entry`, `price_list`, `product`, `quote`, `return`, `site`, `vendor`, and `vendor_location`.

{% hint style="info" %}
**Important distinction:** The list above shows which entity types support mixin schema creation through the Schema Service API. APIs that support mixins but are not listed there still require you to create mixin schemas manually (as JSON schemas) and reference them when using those APIs. See the [Mixins standard practices](../../standard-practices/mixins.md) page for a complete list of APIs that support mixins.
{% endhint %}

## How to add custom fields for an entity

This tutorial explains how to add custom fields for a product entity.

### Create a schema

To extend the product entity in Management Dashboard with some industry-specific fields, create a schema that defines the required fields and generates JSON file representation by sending a request to the [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/schema/{tenant}/schemas' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": {
      "en": "Product Custom Attributes"
    },
    "types": [
      "PRODUCT"
    ],
    "attributes": [
      {
        "key": "weight",
        "name": {
          "en": "Weight of a product"
        },
        "description": {
          "en": "The exact weight of a product in grams."
        },
        "type": "TEXT",
        "metadata": {
          "readOnly": true,
          "required": true
        }
      },
      {
        "key": "size",
        "name": {
          "en": "Size of a product"
        },
        "description": {
          "en": "The exact size of a product. Possible values are S, M, L."
        },
        "type": "ENUM",
        "metadata": {
          "readOnly": true,
          "required": true
        },
        "values": [
          {
            "value": "S"
          },
          {
            "value": "M"
          },
          {
            "value": "L"
          }
        ]
      },
      {
        "key": "advertisement",
        "name": {
          "en": "Advertisement of a product"
        },
        "description": {
          "en": "A localized advertisement of a product."
        },
        "type": "TEXT",
        "metadata": {
          "localized": true,
          "required": true
        }
      }
    ]
  }'
```

 Request result is the new schema ID - "id": "6915ec3c047dc4456d86a26f".

### Retrieve a schema

Retrieve the created schema to get the schema URL by calling the [Retrieving a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas-id) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --url 'https://api.emporix.io/schema/{tenant}/schemas/{id}' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: */*'
```

In the response, you can see the URL link to cloudinary repository, where the schema for the product type has been uploaded.

```json
{
  "id": "6915ec3c047dc4456d86a26f",
  "name": {
    "en": "Product Custom Attributes"
  },
  "attributes": [
    {
      "key": "weight",
      "name": {
        "en": "Weight of a product"
      },
      "description": {
        "en": "The exact weight of a product in grams."
      },
      "type": "TEXT",
      "metadata": {
        "readOnly": true,
        "localized": false,
        "required": true,
        "nullable": false
      }
    },
    {
      "key": "size",
      "name": {
        "en": "Size of a product"
      },
      "description": {
        "en": "The exact size of a product. Possible values are S, M, L."
      },
      "type": "ENUM",
      "metadata": {
        "readOnly": true,
        "localized": false,
        "required": true,
        "nullable": false
      },
      "values": [
        {
          "value": "S"
        },
        {
          "value": "M"
        },
        {
          "value": "L"
        }
      ]
    },
    {
      "key": "advertisement",
      "name": {
        "en": "Advertisement of a product"
      },
      "description": {
        "en": "A localized advertisement of a product."
      },
      "type": "TEXT",
      "metadata": {
        "readOnly": false,
        "localized": true,
        "required": true,
        "nullable": false
      }
    }
  ],
  "types": [
    "PRODUCT"
  ],
  "metadata": {
    "version": 1,
    "createdAt": "2025-11-13T14:33:32.059Z",
    "modifiedAt": "2025-11-13T14:33:32.059Z",
    "url": "https://res.cloudinary.com/saas-ag/raw/upload/schemata2/featuredemo/6915ec3c047dc4456d86a26f_v1.json"
  }
}
```

{% hint style="warning" %}
When you create a product, the validation mechanism runs against the schema stored under the mentioned cloudinary URL.
{% endhint %}

### Create a product

Now, create a product that contains additional fields by sending a request to [Creating a new product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products) endpoint.

The product should contain "metadata.mixins.\{{id\}}: \{{cloudinaryUrl\}}", where `id` is the schema URL you retrieved with `GET` operation in the previous step.

For example, you created a schema with **size** attribute and it got assigned a schema id: `6915ec3c047dc4456d86a26f`. When creating or editing a product, provide the schema `id` and `URL` details in the payload of the `POST` request:

```json
{
  "mixins": {
    "6915ec3c047dc4456d86a26f": {
      "size": 6557
    }
  },
  "metadata": {
    "mixins": {
      "6915ec3c047dc4456d86a26f": "https://res.cloudinary.com/saas-ag/raw/upload/schemata2/featuredemo/6915ec3c047dc4456d86a26f_v1.json"
    }
  }
}
```



The product you created has already the custom fields added in the separate **Product Custom Attributes** tab.

## How to limit the length of text values

Set a minimum length, a maximum length, or both on a `TEXT` attribute when the length of its values must stay within limits, for example a product code of exactly six characters or a label of up to 30 characters. The limits are enforced for entities whose service validates mixin values against the schema. They are not available for localized attributes.

### Create a schema with length limits

Send a request to the [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) endpoint. The request requires the `schema.schema_manage` scope.

Where you set `minLength` and `maxLength` depends on the attribute:

* For a text value, set the limits on the attribute. In the example, `articleCode` must have exactly six characters.
* For a `TEXT` attribute inside an `OBJECT` attribute that is not localized, set the limits on the nested attribute.
* For a list of text, set the limits in `arrayType`. The limits apply to each item, not to the number of items. In the example, each item of `careLabels` must have from 2 to 30 characters.

{% include "../../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X POST \
  'https://api.emporix.io/schema/{tenant}/schemas' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": {
      "en": "Product Labeling"
    },
    "types": [
      "PRODUCT"
    ],
    "attributes": [
      {
        "key": "articleCode",
        "name": {
          "en": "Article code"
        },
        "type": "TEXT",
        "minLength": 6,
        "maxLength": 6,
        "metadata": {
          "required": false
        }
      },
      {
        "key": "careLabels",
        "name": {
          "en": "Care labels"
        },
        "type": "ARRAY",
        "arrayType": {
          "type": "TEXT",
          "minLength": 2,
          "maxLength": 30
        },
        "metadata": {
          "required": false
        }
      }
    ]
  }'
```

The response contains the `id` of the new schema.

{% hint style="info" %}
To get the schema URL, see [Retrieve a schema](#retrieve-a-schema).
{% endhint %}

### Check the limits on a product

Create a product with the [Creating a new product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products) endpoint. The request requires the `product.product_manage` scope.

Add the following part to the request body together with the other product fields. Replace `694a5b1e2f7c3d0012ab34cd` with your schema `id`, and use the `metadata.url` value from the retrieved schema as the URL. The values in the example are within the limits:

```json
{
  "mixins": {
    "694a5b1e2f7c3d0012ab34cd": {
      "articleCode": "TS1042",
      "careLabels": ["Hand wash", "Do not bleach"]
    }
  },
  "metadata": {
    "mixins": {
      "694a5b1e2f7c3d0012ab34cd": "https://res.cloudinary.com/saas-ag/raw/upload/schemata2/{tenant}/694a5b1e2f7c3d0012ab34cd_v1.json"
    }
  }
}
```

If you change `articleCode` to `TS10`, the value is shorter than six characters. The request is rejected with `400`, and the error message names the `articleCode` field.

The limits are not checked when an optional attribute is omitted. An empty string counts as zero characters, so it is rejected when the minimum length is greater than zero.

### Change or remove a length limit

Send a request to the [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id) endpoint with all current attributes and the current `metadata.version`. Change the values of `minLength` or `maxLength`, or omit them to remove the limits.

The update creates a new schema version with a new URL. An entity keeps the limits of the version whose URL is in its `metadata.mixins`. To apply the new limits, retrieve the schema again and replace the URL in the entity.

## How to create a site-aware mixin schema

Set `siteAware` to `true` when you create or update a mixin schema so products and custom instances can store per-site overlays for that schema. After the schema exists, attach it to a product or custom instance as usual: declare only the base mixin name in `metadata.mixins`, and store overlays under keys in the form `{mixinName}__{siteCode}`.

{% hint style="info" %}
For the product workflow after the schema exists, see [How to use site-aware mixins on products](../../products-labels-and-brands/product-service/product.md#how-to-use-site-aware-mixins-on-products). For an overview of overlay and merge behavior, see [Site-aware mixins](../../standard-practices/mixins.md#site-aware-mixins).
{% endhint %}

### Create a site-aware schema

Send a request to the [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) endpoint and include `"siteAware": true`.

{% include "../../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X POST \
  'https://api.emporix.io/schema/{tenant}/schemas' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": {
      "en": "Market Attributes"
    },
    "types": [
      "PRODUCT"
    ],
    "siteAware": true,
    "attributes": [
      {
        "key": "taxCategory",
        "name": {
          "en": "Tax category"
        },
        "type": "TEXT",
        "metadata": {
          "required": false
        }
      },
      {
        "key": "shippingRestricted",
        "name": {
          "en": "Shipping restricted"
        },
        "type": "BOOLEAN",
        "metadata": {
          "required": false
        }
      }
    ]
  }'
```

Retrieve the schema with the [Retrieving a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas-id) endpoint. The response includes `siteAware: true` and the schema URL to reference from products or custom instances.

### Enable site awareness on an existing schema

To mark an existing mixin schema as site-aware, send a request to the [Updating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#put-schema-tenant-schemas-id) endpoint. Include the current schema attributes, set `"siteAware": true`, and send the current `metadata.version`. The `siteAware` flag is stored with that attributes version.

{% include "../../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X PUT \
  'https://api.emporix.io/schema/{tenant}/schemas/{id}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": {
      "en": "Market Attributes"
    },
    "types": [
      "PRODUCT"
    ],
    "siteAware": true,
    "attributes": [
      {
        "key": "taxCategory",
        "name": {
          "en": "Tax category"
        },
        "type": "TEXT",
        "metadata": {
          "required": false
        }
      },
      {
        "key": "shippingRestricted",
        "name": {
          "en": "Shipping restricted"
        },
        "type": "BOOLEAN",
        "metadata": {
          "required": false
        }
      }
    ],
    "metadata": {
      "version": 1
    }
  }'
```

## How to use localized OBJECT mixin attributes

When your tenant's `languageSchemaVersion` configuration is `v2`, you can mark an `OBJECT` attribute as localized. Schema Service then generates a language-keyed map of nested objects. Array items of localized `TEXT` or `OBJECT` also use v2 language maps.

Under `v1`, localized mixin `TEXT` values are often stored as arrays such as `[{ "language": "en", "value": "Organic" }]`. Under `v2`, the same kind of value is a language map such as `{ "en": "Organic", "de": "Bio" }`. Localized `TEXT` attributes work with either version. Localized `OBJECT` attributes require `v2`.

### Prerequisites

Before you start, complete the following prerequisites:

1. Set the tenant configuration key `languageSchemaVersion` to the string value `v2`. Use the [Creating configurations](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/tenant-configurations#post-configuration-tenant-configurations) endpoint, or [Updating a configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/tenant-configurations#put-configuration-tenant-configurations-propertykey) if the key already exists. For the broader workflow, see [Managing tenant configurations](../../configuration/configuration-service/configuration-service-tutorial.md#managing-tenant-configurations).

```bash
curl -i -X POST \
  'https://api.emporix.io/configuration/{tenant}/configurations' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '[
    {
      "key": "languageSchemaVersion",
      "secured": false,
      "value": "v2",
      "version": 1
    }
  ]'
```

2. Use language codes that exist in your tenant language configuration. See [Language Tutorials](../../configuration/configuration-service/language.md).

{% hint style="info" %}
If `languageSchemaVersion` is missing or set to `v1`, Schema Service rejects localized `OBJECT` attributes.
{% endhint %}

### Create a schema with a localized OBJECT

Send a request to the [Creating a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#post-schema-tenant-schemas) endpoint. For an `OBJECT` attribute, set `"localized": true` in that attribute's `metadata`. For localized array items, set `"localized": true` on `arrayType`. Nested attributes inside a localized `OBJECT` must not set `localized` to `true`. Nested localized attributes remain allowed only under a plain (non-localized) `OBJECT`.

{% include "../../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X POST \
  'https://api.emporix.io/schema/{tenant}/schemas' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": {
      "en": "Localized content attributes"
    },
    "types": [
      "PRODUCT"
    ],
    "attributes": [
      {
        "key": "address",
        "name": {
          "en": "Address"
        },
        "type": "OBJECT",
        "metadata": {
          "localized": true,
          "nullable": true
        },
        "attributes": [
          {
            "key": "city",
            "name": {
              "en": "City"
            },
            "type": "TEXT",
            "metadata": {}
          }
        ]
      },
      {
        "key": "labels",
        "name": {
          "en": "Labels"
        },
        "type": "ARRAY",
        "metadata": {},
        "arrayType": {
          "type": "TEXT",
          "localized": true
        }
      },
      {
        "key": "contentBlocks",
        "name": {
          "en": "Content blocks"
        },
        "type": "ARRAY",
        "metadata": {},
        "arrayType": {
          "type": "OBJECT",
          "localized": true,
          "attributes": [
            {
              "key": "title",
              "name": {
                "en": "Title"
              },
              "type": "TEXT",
              "metadata": {}
            }
          ]
        }
      }
    ]
  }'
```

Retrieve the schema with the [Retrieving a schema](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/schema#get-schema-tenant-schemas-id) endpoint. Use the returned `metadata.url` when you attach the mixin to a product or custom instance.

### Store localized OBJECT values

Unlike first-class localized fields in [Translations](../../standard-practices/translations.md), mixin writes are not reshaped by `Content-Language`. Always send full language maps in the mixin JSON body.

Attach the mixin when you create or update a product or custom instance. Choose a stable mixin key, for example `localizedContentAttributes`, and put the schema URL under `metadata.mixins` for that same key. For products, see [Create a product](#create-a-product) or [How to update product mixins](../../products-labels-and-brands/product-service/product.md#how-to-update-product-mixins).

Example product mixin payload:

```json
{
  "mixins": {
    "localizedContentAttributes": {
      "address": {
        "en": {
          "city": "Berlin"
        },
        "de": {
          "city": "Berlin"
        }
      },
      "labels": [
        {
          "en": "Organic",
          "de": "Bio"
        }
      ],
      "contentBlocks": [
        {
          "en": {
            "title": "Care instructions"
          },
          "de": {
            "title": "Pflegehinweise"
          }
        }
      ]
    }
  },
  "metadata": {
    "mixins": {
      "localizedContentAttributes": "{{schemaURL}}"
    }
  }
}
```

A nullable localized `OBJECT` can be `null` for the whole field, or `null` for a single language key, for example `"en": null`.

### Read a preferred language with Accept-Language

On product and custom-instance reads, send `Accept-Language` to filter v2 mixin language maps. Unlike first-class localized fields, which return a string for one language (or a full map when the header is `*`), a filtered mixin field remains a single-key map, for example `{ "de": { "city": "Berlin" } }`.

Accept-Language filtering for v2 mixin maps follows these rules:

* A specific language or ordered list returns the first matching non-null translation as a single-key map.
* A map with no matching non-null translation is omitted. A whole-field `null` localized `OBJECT` is preserved.
* In an array of language maps, an element without a matching translation is omitted.
* `*`, an omitted header, or an empty header leaves full v2 mixin maps unchanged.
* v1 `[{language,value}]` mixin arrays are not filtered.

For first-class localized fields on the same responses, an omitted or empty header uses the tenant's default language. Only `*` returns every translation.

For product reads, see [Retrieving a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#get-product-tenant-products-productid). For custom instances, see [Retrieving a custom instance](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-instance#get-schema-tenant-custom-entities-type-instances-id).

### Localization rules

Localization for mixin attributes follows these rules:

* A localized `OBJECT` cannot contain another localized attribute anywhere in its subtree.
* A plain (non-localized) `OBJECT` can contain nested localized `TEXT` or nested localized `OBJECT` attributes.
* Under `v2`, creating or updating a schema regenerates array-of-localized `TEXT` and `OBJECT` fields as language maps.

{% hint style="warning" %}
When a `v2` tenant updates a schema that still uses nested v1 arrays for array-of-localized fields, Schema Service regenerates those fields as v2 maps. Stored values such as `[{ "language": "en", "value": "Organic" }]` then fail validation until you replace them with language maps such as `{ "en": "Organic", "de": "Bio" }`.
{% endhint %}

## How to create a more complex schema

In case you need to add a schema for more complex attribute types than those supported by default, instead of creating a schema, you can create a reference. This tutorial shows you how to upload more complex schemas.

### Prepare a JSON schema definition

See the example JSON file that defines fields of different types:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "description": "Schema for mixins for custom attributes at products.",
  "properties": {
    "storageCapacity": {
      "type": "string",
      "description": "Storage Capacity. Rules: Must be one of the following values: '128 GB', '256 GB', '512 GB', '1000 GB'.",
      "enum": ["128 GB", "256 GB", "512 GB", "1000 GB"]
    },
    "color": {
      "type": "string",
      "description": "Color. Rules: Must be one of the following values: 'Black', 'Blue', 'Natural', 'White'.",
      "enum": ["Black", "Blue", "Natural", "White"]
    },
    "memory": {
      "type": "string",
      "description": "Memory. Rules: Can only be '8 GB'.",
      "enum": ["8 GB"]
    },
    "displaySize": {
      "type": "string",
      "description": "Display Size. Rules: Must follow the format of '[number]\"' (e.g. '5.5\"').",
      "pattern": "^[0-9]+(\\.[0-9]{1,2})?\"$"
    },
    "imageResolution": {
      "type": "string",
      "description": "Image Resolution. Rules: Must follow the format of '[width] x [height] pixels'.",
      "pattern": "^[0-9]+ x [0-9]+ pixels$"
    },
    "iOSOperatingSystem": {
      "type": "boolean",
      "description": "iOS Operating System. Rules: Must be a boolean (true or false)."
    },
    "capacity": {
      "type": "string",
      "description": "Capacity. Rules: Must follow the format '[number] mAh'.",
      "pattern": "^[0-9]+ mAh$"
    },
    "itemNumber": {
      "type": "number",
      "description": "Item Number. Rules: Must be a number between 0 and 99999999 inclusive.",
      "minimum": 0,
      "maximum": 99999999
    },
    "manufacturerNo": {
      "type": "string",
      "description": "Manufacturer No. Rules: Cannot exceed 10 characters in length.",
      "maxLength": 10
    },
    "releaseDate": {
      "type": "string",
      "description": "Release Date. Rules: Must be in the format 'YYYY-MM-DD'.",
      "format": "date",
      "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}$"
    },
    "salesRank": {
      "type": "object",
      "description": "Sales Rank. Rules: 1. 'total' can be set and 'rank' can be empty. 2. When 'rank' is set, 'total' also has to be set.",
      "properties": {
        "rank": {
          "type": "number",
          "minimum": 1
        },
        "total": {
          "type": "number",
          "minimum": 1
        }
      },
      "dependencies": {
        "rank": ["total"]
      }
    },
    "externalLinks": {
      "type": "string",
      "description": "External Links. Rules: Must be a valid URI starting with 'http://' or 'https://'.",
      "format": "uri",
      "pattern": "^https?://.+"
    },
    "maxOrderQuantity": {
      "type": "number",
      "description": "Max Order Quantity. Rules: Must be a number greater than or equal to 1.",
      "minimum": 1
    },
    "contactDetails": {
      "type": "string",
      "description": "Contact Details. Rules: Must be a valid email format.",
      "format": "email",
      "pattern": "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$"
    },
    "specifications": {
      "type": "array",
      "description": "Technical specifications. Rules: Each item must have a 'name', 'summary', and 'details'.",
      "items": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string",
            "description": "Name of the specification or technology"
          },
          "summary": {
            "type": "string",
            "description": "A brief summary of the specification"
          },
          "details": {
            "type": "string",
            "description": "Detailed information about the specification"
          }
        },
        "required": ["name", "summary", "details"]
      }
    }
  },
  "oneOf": [
    {
      "properties": {
        "color": {
          "const": "Blue"
        },
        "storageCapacity": {
          "enum": ["512 GB", "1000 GB"]
        }
      }
    },
    {
      "properties": {
        "color": {
          "enum": ["Black", "Natural", "White"]
        },
        "storageCapacity": {
          "enum": ["128 GB", "256 GB", "512 GB", "1000 GB"]
        }
      }
    }
  ],
  "required": [
    "storageCapacity",
    "color",
    "memory",
    "displaySize",
    "imageResolution",
    "capacity",
    "itemNumber",
    "manufacturerNo",
    "releaseDate",
    "externalLinks",
    "maxOrderQuantity",
    "contactDetails",
    "specifications"
  ]
}

```

### Create a reference

To use the schema in Emporix Commerce Engine, send a request to the [Creating a reference](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/reference#post-schema-tenant-references) endpoint. This action creates a reference to your schema so that you use the extended type.
The schema reference is used to create or edit product objects.

{% hint style="warning" %}
Note that the fields of types that are not supported by default are not displayed in the Management Dashboard. You can edit them by API requests.
{% endhint %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

CURL request example:

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/schema/{tenant}/references' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: multipart/form-data' \
  --form 'file=[object Object]' \
  --form 'body=[object Object]'
```

JSON example:

```json
{
  "file": {
    "externalValue": "https://res.cloudinary.com/saas-ag/raw/upload/schemata2/saastest2/653a30c0951b2b0665884f89_v1.json"
  },
  "body": {
    "name": {
      "en": "Product Custom Attributes"
    },
    "types": [
      "PRODUCT"
    ]
  }
}
```

### Create a product

Now, create a product and provide values for the customized fields by sending a request to [Creating a new product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products) endpoint.

See the example payload for creating a product basing on the schema from the previous step:

```json
{
    "productType": "BASIC",
    "published": true,
    "id": "mobile-15-pro-blue-1",
    "code": "mobile-15-pro-blue-1",
    "name": {
        "de": "Mobile Phone 15 Pro Blue",
        "ar": "Mobile Phone 15 Pro Blue",
        "en": "Mobile Phone 15 Pro Blue",
        "fr": "Mobile Phone 15 Pro Blue"
    },
    "description": {
        "de": "",
        "ar": "",
        "en": "Mobile 15 Pro. Titanium becomes Pro.\n\nThe Mobile 15 Pro. Forged from titanium, with the all-changing A17 Pro chip, a customizable action button and an even more versatile camera system.\n\nFORGED FROM TITANIUM - The Mobile 15 Pro has a durable and lightweight space-age titanium design with a textured matte glass back. It also has a Ceramic Shield front that can withstand more than any smartphone glass. And it'\''s protected from water and dust.\n\nADVANCED DISPLAY - The 6.1\" Super Retina XDR Display2 with ProMotion boosts the refresh rate to 120 Hz when you need extra graphics power. Dynamic Island brings notifications and live activity to the front. And with Always On Display, the lock screen always shows your most important info without you having to tap it.\n\nEVERYTHING CHANGING A17 PRO CHIP - A Pro GPU makes gaming an immersive experience, with detailed environments and realistic characters. The A17 Pro is incredibly efficient and helps ensure you have battery power for the whole day.\n\nPOWERFUL PRO CAMERA SYSTEM - Incredible framing flexibility as if you had 7 Pro lenses. Take super high-resolution photos with more colour and detail with the 48 MP main camera. And with the 3x telephoto camera in Mobile 15 Pro, you'\''ll get razor-sharp close-ups from further away.\n\nADJUSTABLE ACTION BUTTON - The Action Button takes you straight to your favourite feature. Just set it to silent mode, camera, voice memo, shortcut or any other feature. Then all you have to do is press and hold the Action Button to start it.\n\nPRO CONNECTIVITY - With the new USB C port, you can charge your Mac or iPad with the same cable as your Mobile 15 Pro. With USB 3, you get a huge leap in data transfer. And you can charge files up to 2x faster with Wi-Fi 6E.\n\nIMPORTANT SAFETY FEATURES - If you need to contact emergency services but have no network or Wi-Fi, you can use Emergency SOS via satellite. With Accident Detection, Mobile can detect a serious car accident and call for help if you can'\''t.\n\nMADE TO MAKE A DIFFERENCE - Mobile comes with privacy features that ensure you stay in control of your data. It'\''s made from more recycled materials to minimise its environmental impact. And it has built-in features that make Mobile more accessible to everyone.\n\nCOMES WITH APPLECARE WARRANTY - Every Mobile comes with a one-year manufacturer'\''s warranty and up to 90 days of free technical support. Get AppleCare+ or AppleCare+ with theft and loss to extend your protection.\n\nMobile 15, Mobile 15 Plus, Mobile 15 Pro and Mobile 15 Pro Max are protected from water and dust and have been tested under controlled laboratory conditions. They are rated IP68 to IEC standard 60529 (up to 6 metres for up to 30 minutes). Protection from water and dust is not permanent and may diminish over time as a result of normal wear and tear. Do not charge a wet Mobile. Cleaning and drying instructions are provided in the user manual. The warranty does not cover damage caused by liquids.",
        "fr": ""
    },
    "mixins": {
        "productCustomAttributes": {
            "inStock": true
        },
        "mixinsExampleAttributes": {
            "storageCapacity": "1000 GB",
            "color": "Blue",
            "memory": "8 GB",
            "displaySize": "6.10",
            "imageResolution": "2556 x 1179 pixels",
            "iOSOperatingSystem": true,
            "capacity": "3274 mAh",
            "itemNumber": 38606712,
            "manufacturerNo": "MTV13ZD/A",
            "releaseDate": "2023-09-22",
            "salesRank": {
                "rank": 2,
                "total": 4405
            },
            "externalLinks": "https://shop.eno.de/de/datasheets/product/view/sku/150728",
            "maxOrderQuantity": 3,
            "contactDetails": "info@example.com",
            "specifications": [
                {
                    "name": "5G (sub‑6 GHz and mmWave)",
                    "summary": "4x4 MIMO",
                    "details": "5G technology supporting sub‑6 GHz and mmWave frequencies with 4x4 MIMO10"
                },
                {
                    "name": "Gigabit LTE",
                    "summary": "4x4 MIMO and LAA",
                    "details": "High-speed LTE technology with 4x4 MIMO and LAA10"
                },
                {
                    "name": "Wi‑Fi 6E (802.11ax)",
                    "summary": "2x2 MIMO",
                    "details": "Wi-Fi 6E technology (802.11ax) supporting 2x2 MIMO11"
                },
                {
                    "name": "Bluetooth 5.3",
                    "summary": "Bluetooth technology",
                    "details": "Version 5.3 of the Bluetooth wireless communication standard"
                },
                {
                    "name": "NFC with reader mode",
                    "summary": "NFC technology",
                    "details": "Near Field Communication technology with reader mode"
                }
            ]
        }
    },
    "metadata": {
        "mixins": {
            "productCustomAttributes": "https://res.cloudinary.com/saas-ag/raw/upload/schemata/productCustomAttributesMixIn.v29.json",
            "mixinsExampleAttributes": "https://res.cloudinary.com/saas-ag/raw/upload/powerzone/mixins/emporix_mixins_testing_jsonschema_v1.json"
        }
    }
}
```
 
## How to control access to custom instances

Decide which custom instances the employees or customers of a user group can view and manage. First choose the scopes, which give access to all custom instances of a type or only to the user's own ones. If this is not precise enough, add a restriction, which limits the group to custom instances with certain attribute values.

In this example, invoice approvers work with custom instances of the `PO_INVOICE` type. They can view and manage only the invoices of the companies `0101` and `0102`, and the invoices that they approve.

### Create a custom entity type

Create the `PO_INVOICE` type by sending a request to the [Creating a custom schema type](https://developer.emporix.io/api-documentation/api-guides/utilities/schema/api-reference/custom-schema-type#post-schema-tenant-custom-entities) endpoint. The request requires the `schema.schema_manage` scope. If the type already exists in your tenant, skip this step.

{% include "../../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X POST \
  'https://api.emporix.io/schema/{tenant}/custom-entities' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: en' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "PO_INVOICE",
    "name": {
      "en": "Purchase order invoice"
    }
  }'
```

The platform automatically creates the scopes for the type. Their names contain the type in lowercase, for example `custom.po_invoice_read`. You cannot add these scopes to an access control before the type exists. Such a request is rejected with `400`, and the error message lists the scopes that do not exist.

The restriction in this example also needs a `poInvoice` mixin on the custom instances of this type, with the `TEXT` attributes `companyCode` and `approverId`. The `approverId` attribute stores the user identifier of the approver.

### Choose the scopes

Choose the scopes according to the custom instances that the group needs:

| Access to | Scope for viewing | Scope for managing |
| --- | --- | --- |
| Custom instances of all types | `schema.custominstance_read` | `schema.custominstance_manage` |
| All custom instances of one type | `custom.{lowerCaseType}_read` | `custom.{lowerCaseType}_manage` |
| The user's own custom instances of one type | `custom.{lowerCaseType}_read_own` | `custom.{lowerCaseType}_manage_own` |

The `owner` object of a custom instance shows who owns it. By default, the owner is the user who created the custom instance. A user with a scope for managing all custom instances can set a different owner when creating it. The owner cannot be changed later. The object contains the following fields:

* `type` – `CUSTOMER`, `EMPLOYEE`, or `SERVICE`
* `userId` – identifier of the owner. For a service, it is the client identifier.
* `legalEntityId` – identifier of the legal entity, present only for customers

### Add the scopes to an access control

A group gets scopes through access controls. Create an access control with the chosen scopes by sending a request to the [Upserting an access control](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/access-controls#put-iam-tenant-access-controls-accesscontrolid) endpoint. The request requires the `iam.access_manage` scope.

{% include "../../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X PUT \
  'https://api.emporix.io/iam/{tenant}/access-controls/po-invoice-manage' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: en' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": {
      "en": "Invoice management"
    },
    "scopes": [
      "custom.po_invoice_read",
      "custom.po_invoice_manage"
    ]
  }'
```

{% hint style="info" %}
To learn about the end-to-end IAM and Schema flow, see [Scopes for custom entities](../../quickstart/authentication-and-authorization/tokens-and-scopes.md#scopes-for-custom-entities) in the Tokens and Scopes guide.
{% endhint %}

### Restrict a group to selected custom instances

Create a group with the access control and a restriction by sending a request to the [Creating a new group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#post-iam-tenant-groups) endpoint. The request requires the `iam.group_manage` scope.

Define the restriction in the `customInstanceRestrictions` field. Add one entry for each custom entity type. An entry consists of the following elements:

* `anyOf` contains alternative sets of conditions. A custom instance must match at least one set.
* `allOf` contains the conditions of one set. A custom instance must match all of them.
* Each condition compares the text attribute in `field` with fixed values in `in`, or with a dynamic value in `is`. The dynamic value is `CURRENT_USER` or `THIS_GROUP`.

{% include "../../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X POST \
  'https://api.emporix.io/iam/{tenant}/groups' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: en' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": {
      "en": "Invoice approvers"
    },
    "userType": "EMPLOYEE",
    "accessControls": [
      "po-invoice-manage"
    ],
    "customInstanceRestrictions": [
      {
        "type": "PO_INVOICE",
        "anyOf": [
          {
            "allOf": [
              {
                "field": "mixins.poInvoice.companyCode",
                "in": ["0101", "0102"]
              }
            ]
          },
          {
            "allOf": [
              {
                "field": "mixins.poInvoice.approverId",
                "is": "CURRENT_USER"
              }
            ]
          }
        ]
      }
    ]
  }'
```

The response contains the `id` of the new group. You need it to assign users to the group.

You cannot set restrictions on predefined groups or on groups with `b2b.legalEntityId`. Conditions match only text values, and the comparison is case-insensitive.

The service does not check whether the type and the attributes exist. If the attribute name is wrong, the condition never matches, and the members cannot access the custom instances through it.

{% hint style="info" %}
To add, change, or remove the restrictions of an existing group, see [Upserting a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#put-iam-tenant-groups-groupid).
{% endhint %}

### Assign a user to the group

The scopes and the restriction apply only to the members of the group.

To find the identifier of an employee, send a request to the [Retrieving a list of users](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/management-dashboard-users#get-iam-tenant-users) endpoint. The request requires the `iam.user_read` scope. Copy the `id` of the employee from the response.

{% include "../../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X GET \
  'https://api.emporix.io/iam/{tenant}/users' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

Assign the employee to the group by sending a request to the [Adding a user to a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/group-assignments#post-iam-tenant-groups-groupid-users) endpoint. The request requires the `iam.assignment_manage` scope. Use the `id` of the new group as `groupId`, and the `id` of the employee as `userId`:

```bash
curl -i -X POST \
  'https://api.emporix.io/iam/{tenant}/groups/{groupId}/users' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "userId": "00u4ukqvzlEP31sCk417",
    "userType": "EMPLOYEE"
  }'
```

### Combine restrictions of several groups

If a user belongs to several groups, the widest access applies. It is determined for each custom entity type, and separately for viewing and managing. A group can give the following access for viewing:

* `schema.custominstance_read` or `custom.{lowerCaseType}_read` without a restriction: all custom instances of the type.
* `schema.custominstance_read` or `custom.{lowerCaseType}_read` with a restriction: the custom instances that match the restriction.
* `custom.{lowerCaseType}_read_own` without a restriction: all custom instances that the user owns.
* `custom.{lowerCaseType}_read_own` with a restriction: the custom instances that the user owns and that match the restriction.

The same applies to managing with the `schema.custominstance_manage`, `custom.{lowerCaseType}_manage`, and `custom.{lowerCaseType}_manage_own` scopes. If several groups give the same level of access with restrictions, the user can access the custom instances that match at least one of them.

The following rules apply:

* A restriction applies to a user only if every group that gives them the same access to the type restricts it. If one of these groups has no restriction on the type, the restrictions of the other groups do not limit this access. Groups that do not give access to the type have no effect.
* A group that gives access only to own custom instances never cancels the restriction of a group that gives access to the custom instances of all owners. For example, group A has the `custom.po_invoice_read` scope and a restriction to the company code `0101`. Group B has the `custom.po_invoice_read_own` scope and no restriction. A member of both groups can view only the invoices with the company code `0101`. They cannot view their own invoices with other company codes.
* Viewing and managing are checked separately. A restriction that limits what a user can view also limits what the user can manage.

### Handle responses for restricted custom instances

Lists and search results contain only the custom instances that the restrictions allow the user to view. Other requests return the following status codes:

* `404` – the user cannot view the custom instance that the request retrieves, creates, updates, or deletes.
* `403` – the user can view the custom instance but cannot create, update, or delete it.
* `503` – the restrictions cannot be checked at the moment. Send the request again later.

Requests with a service access token are not limited by these restrictions.

### Check which restrictions apply to a user

The following table shows how a second group changes the access of a user. The first group has the `custom.po_invoice_read` and `custom.po_invoice_manage` scopes and a restriction to the company code `0101`. The second group has no restriction.

| Scopes of the second group | Invoices the user can view | Invoices the user can manage |
| --- | --- | --- |
| `custom.po_invoice_read` and `custom.po_invoice_manage` | All | All |
| `schema.custominstance_read` | All | Only `0101` |
| `custom.po_invoice_read_own` and `custom.po_invoice_manage_own` | Only `0101` | Only `0101` |
| No scopes for invoices, for example only `media.asset_read` | Only `0101` | Only `0101` |

To check which restrictions apply to a specific user, for example the employee that you assigned to the group:

1. Retrieve the groups of the user with their `customInstanceRestrictions` by sending a request to the [Retrieving all groups to which a user is assigned](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/users#get-iam-tenant-users-userid-groups) endpoint.
2. Retrieve the access controls of each group by sending a request to the [Retrieving all access controls assigned to a group](https://developer.emporix.io/api-documentation/api-guides/users-and-permissions/iam/api-reference/groups#get-iam-tenant-groups-groupid-access-controls) endpoint. The `scopes` field shows which access the group gives to the type.
3. Compare the groups that give access to the type, separately for viewing and managing. If at least one group gives access to the custom instances of all owners, ignore the groups that give access only to own custom instances. If one of the remaining groups has no restriction on the type, no restrictions limit this access.
