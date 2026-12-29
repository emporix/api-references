---
seo:
  title: Price Service Tutorials
  description: price, prices, price list, price lists, price personalization,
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

# Price Tutorials

## How to set up your first price

Take a look at the relationships between prices and other resources in the Emporix Commerce Engine.

```mermaid
---
config:
  layout: fixed
  theme: base
  look: classic
  themeVariables:
    background: transparent
    lineColor: "#9CBBE3"
    arrowheadColor: "#9CBBE3"
    edgeLabelBackground: "#FFC128"
    edgeLabelTextColor: "#4C5359"
---
classDiagram
    class Product {
        _id : String
        ...
    }

    class Currency {
        _code : String
        name : LocalizedMap
    }

    class Country {
        _code : String
        ...
    }

    class Price {
        _id : String
        itemid.itemType : PRODUCT/SKU
        itemid.id : String
        currency : String
        location.country : String
        salePrice.discountAmount : Double
        salePrice.discountRate : Double
        priceModelId : String
        restrictions.validity.from : Date
        restrictions.validity.to : Date
        restrictions.siteCodes : String[]
        restrictions.principals[].type : CUSTOMER
        restrictions.principals[].id : String
        tierValues[].id : String
        tierValues[].priceValue : BigDecimal
    }

    class PriceModel {
        _id : String
        name : LocalizedMap
        description : LocalizedMap
        includesTax : Boolean
        includesMarkup : Boolean
        measurementUnit.quantity : Double
        measurementUnit.unitCode : String
        tierDefinition.tierType : BASIC/TIER/VOLUME
        tierDefinition.tier[].id : String
        tierDefinition.tier[].minQuantity.quantity : Double
        tierDefinition.tier[].minQuantity.unitCode : String
    }

    class MeasurementUnit {
        _code : String
        ...
    }

    Product --> Price : itemid.id
    Currency --> Price : currency
    Country --> Price : location.country
    PriceModel --> Price : priceModelId
    PriceModel --> Price : tierValues[].id
    MeasurementUnit --> PriceModel : measurementUnit.unitCode
    MeasurementUnit --> PriceModel : minQuantity.quantity

    style Product fill:#F2F6FA, stroke:#4C5359
    style Currency fill:#F2F6FA, stroke:#4C5359
    style Country fill:#F2F6FA, stroke:#4C5359
    style Price fill:#F2F6FA, stroke:#4C5359
    style PriceModel fill:#F2F6FA, stroke:#4C5359
    style MeasurementUnit fill:#F2F6FA, stroke:#4C5359
```

This tutorial will walk you through the following steps:

1. [Specifying accepted currencies](price.md#specify-accepted-currencies).
2. [Creating a price model](price.md#create-a-price-model).
3. [Retrieving a tier ID](price.md#retrieve-a-tier-id).
4. [Defining a price](price.md#define-the-price).

{% hint style="warning" %}
The tutorial skips the step of creating a new measurement unit as your Emporix tenant is configured with the most commonly used measurement units out-of-the-box.

To learn more about measurement units in the Emporix Commerce Engine, check out the [Measurement units guide](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/core-commerce/unit-handling).
{% endhint %}

### Specify accepted currencies

Each currency accepted by your business is stored as a separate object that can be managed through the Emporix API [Currency Service](../../configuration/currency-service/).

To add a new entry to your configuration of currencies, you need to send a request to the [Creating a new currency](https://developer.emporix.io/api-documentation/api-guides/configuration/currency-service/api-reference/currencies#post-currency-tenant-currencies) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../configuration/currency-service/api-reference/" %}
[api-reference](../../configuration/currency-service/api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/currency/{tenant}/currencies' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: *' \
  -H 'Content-Type: application/json' \
  -d '{
  "code": "EUR",
  "name": {
    "en": "Euro",
    "pl": "Euro"
  }
}'
```

### Create a price model

A price model defines a repeatable way to sell products. You can create separate price models depending on measurement units for which prices are expressed or depending on products' pricing strategies.

{% hint style="warning" %}
To learn more about price models in the Emporix Commerce Engine, check out the [Pricing guide](https://app.gitbook.com/o/z8MNPigQv25NZe33g3AV/s/bTY7EwZtYYQYC6GOcdTj/core-commerce/pricing/pricing-v2#price-models).
{% endhint %}

To create a new price model, you need to send a request to the [Creating a new price model](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-models#post-price-tenant-pricemodels) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/priceModels' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: *' \
  -H 'Content-Type: application/json' \
  -d '{
      "includesTax": true,
      "includesMarkup": false,
      "name": {
        "en": "Price model - per piece",
        "de": "Preismodell - pro Stück"
      },
      "description": {
        "en": "Price model for goods sold by the piece.",
        "de": "Preismodell für stückweise verkaufte Ware."
      },
      "tierDefinition": {
        "tierType": "BASIC",
        "tiers": [
          {
            "minQuantity": {
              "quantity": 0,
              "unitCode": "pc"
            }
          }
        ]
      },
      "measurementUnit": {
        "quantity": 1,
        "unitCode": "pc"
      }
    }'
```

### Retrieve a tier ID

When specifying a price for a product, you need to reference two values from a corresponding price model:

* ID of the price model
* ID of the model's relevant pricing tier

Price models that use the basic pricing strategy have one tier. To retrieve its ID, you need to send a request to the [Retrieving a price model](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-models#get-price-tenant-pricemodels-pricemodelid) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X GET \
  'https://api.emporix.io/price/{tenant}/priceModels/{priceModelId}' \
  -H 'Accept-Language: *' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

The ID can be found in the `tierDefinition.tiers.id` field.

### Define the price

To define a new price for a product, you need to send a request to the [Creating a new price](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices#post-price-tenant-prices) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/prices' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "6245aa0a78a8576e338fa9c4",
    "itemId": {
      "itemType": "PRODUCT",
      "id": " "
    },
    "currency": "EUR",
    "location": {
      "countryCode": "DE"
    },
    "priceModelId": " ",
    "restrictions": {
      "siteCodes": [
        "main"
      ]
    },
    "tierValues": [
      {
        "priceValue": 15.99
      }
    ]
  }'
```

***

## How to implement different pricing strategies

{% hint style="warning" %}
To learn more about pricing strategies available in the Emporix Commerce Engine, check out the [Pricing guide](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/core-commerce/pricing/pricing-v2#price-models).
{% endhint %}

Implementing any pricing strategy is a process made up of three steps:

1. Creating a `PriceModel` object through the [Creating a price model](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-models#post-price-tenant-pricemodels) endpoint.
2. Retrieving IDs of the model's pricing tiers through the [Retrieving a price model](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-models#get-price-tenant-pricemodels-pricemodelid) endpoint.
3. Creating a `Price` object through the [Creating a price](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices#post-price-tenant-prices) endpoint.

### Before you start

Make sure you have already finished the [How to set up your first price](price.md#how-to-set-up-your-first-price) tutorial.

### Basic pricing

To define basic pricing in a `PriceModel` object, you need to perform the following actions:

* Set the `tierDefinition.tierType` field to `"BASIC"`.
* Add a single tier to the `tiers` array and set its `quantity` field to `0`.

Here's an example of a request body for a basic price model:

```json
{
  "name": "Basic pricing - per piece.",
  "description": "Basic price model for goods sold by the piece.",
  "includesTax": true,
  "includesMarkup": false,
  "measurementUnit": {
    "quantity": 1,
    "unitCode": "pc"
  },
  "tierDefinition": {
    "tierType": "BASIC",
    "tiers": [
      {
        "minQuantity": {
          "quantity": 0,
          "unitCode": "pc"
        }
      }
    ]
  }
}
```

To create a `Price` object for basic pricing, you need to perform the following actions:

* Set the `priceModelId` field to the basic price model's ID.
* Retrieve the price model's `tierDefinition.tiers.id` value.
* Add a single object to the `tierValues` array.

Here's an example of a request body for a basic price:

```json
{
  "itemId": {
    "itemType": "PRODUCT",
    "id": "624c3a5c3c4f072b9460bb7a"
  },
  "currency": "EUR",
  "location": {
    "countryCode": "DE"
  },
  "priceModelId": "624c28503406122baacc7e92",
  "restrictions": {
    "validity": {
      "from": "2022-04-01T00:00:00Z"
    },
    "siteCodes": [
      "main"
    ]
  },
  "tierValues": [
    {
      "id": "425e4055-1720-4933-a789-6076a455f255",
      "priceValue": "629.00"
    }
  ]
}
```

### Tiered and volume pricing

To create a price model for tiered or volume pricing, you need to perform the following actions:

* Set the `tierDefinition.tierType` field to `"TIERED"` or `"VOLUME"`, respectively.
* Define quantities for pricing tiers in the `tiers` array.

{% hint style="danger" %}
When defining pricing tiers, be aware of the following restrictions to the `PriceModel` object:

* Each `minQuantity.quantity` field must contain a unique value.
* The tiers must be defined in an ascending order based on their `quantity` value.
* The `quantity` field in the first tier must be set to `0`.
* All `unitCode` fields must contain the same value.
{% endhint %}

Here are examples of request bodies for tiered and volume price model:

```json
{
  "name": "Tiered pricing - per kilogram",
  "description": "Tiered price model for goods sold by the kilogram.",
  "includesTax": true,
  "includesMarkup": false,
  "measurementUnit": {
    "quantity": 1,
    "unitCode": "kg"
  },
  "tierDefinition": {
    "tierType": "TIERED",
    "tiers": [
      {
        "minQuantity": {
          "quantity": 0,
          "unitCode": "kg"
        }
      },
      {
        "minQuantity": {
          "quantity": 5,
          "unitCode": "kg"
        }
      },
      {
        "minQuantity": {
          "quantity": 10,
          "unitCode": "kg"
        }
      }
    ]
  }
}
```

```json
{
  "name": "Volume pricing - per 100 gram",
  "description": "Volume price model for goods sold by 100 gram.",
  "includesTax": true,
  "includesMarkup": false,
  "measurementUnit": {
    "quantity": 100,
    "unitCode": "g"
  },
  "tierDefinition": {
    "tierType": "VOLUME",
    "tiers": [
      {
        "minQuantity": {
          "quantity": 0,
          "unitCode": "g"
        }
      },
      {
        "minQuantity": {
          "quantity": 500,
          "unitCode": "g"
        }
      },
      {
        "minQuantity": {
          "quantity": 1000,
          "unitCode": "g"
        }
      }
    ]
  }
}
```

To create a `Price` object for tiered or volume pricing, you need to perform the following actions:

* Set the `priceModelId` field to the corresponding price model's ID.
* Retrieve the price model's `tierDefinition.tiers.id` values.
* Add an object for each tier to the `tierValues` array.

Here's an example of a request body for a tiered and volume-based price:

```json
{
  "itemId": {
    "itemType": "PRODUCT",
    "id": "624c3a5c3c4f072b9460bb7a"
  },
  "currency": "EUR",
  "location": {
    "countryCode": "DE"
  },
  "restrictions": {
    "validity": {
      "from": "2022-04-01T00:00:00.000Z"
    },
    "siteCodes": [
      "main"
    ]
  },
  "priceModelId": "624ec1b03406122baacc7e94",
  "tierValues": [
    {
      "id": "bad42e2f-37d1-49df-8ad9-1045e4c09e9b",
      "priceValue": "3.00"
    },
    {
      "id": "474fb617-02f7-47d2-91a6-a4a602b73518",
      "priceValue": "2.00"
    },
    {
      "id": "7b819c35-2dc6-4a27-ae1d-2a4d7dc1d5b1",
      "priceValue": "1.00"
    }
  ]
}
```

***

## How to personalize prices

Take a look at the relationship between prices and customers in the Emporix Commerce Engine:

```mermaid
---
config:
  layout: fixed
  theme: base
  look: classic
  themeVariables:
    background: transparent
    lineColor: "#9CBBE3"
    arrowheadColor: "#9CBBE3"
    edgeLabelBackground: "#FFC128"
    edgeLabelTextColor: "#4C5359"
---
classDiagram
    class Price {
        _id : String
        itemid.itemType : PRODUCT/SKU
        itemid.id : String
        currency : String
        location.countryCode : String
        salePrice.discountAmount : Double
        salePrice.discountRate : Double
        salePrice.description : String
        priceModelId : String
        restrictions.validity.from : Date
        restrictions.validity.to : Date
        restrictions.siteCodes : String[]
        restrictions.principals[].type : CUSTOMER
        restrictions.principals[].id : String
        tierValues[].id : String
        tierValues[].priceValue : Double
    }

    class Customer {
        _id : String
        ...
    }

    Customer --> Price : restrictions.principals[].id

    style Price fill:#F2F6FA, stroke:#4C5359
    style Customer fill:#F2F6FA, stroke:#4C5359
```

To make a price valid only for specific customers, you need to add their IDs to the `principals` array inside an applicable `Price` object.

{% hint style="warning" %}
`Customer` objects are managed through the Emporix API [Customer Service](../../companies-and-customers/client-management/).
{% endhint %}

Here's an example of a customer-restricted price:

```json
{
    "itemId": {
        "itemType": "PRODUCT",
        "id": "5f5a1fe55bac380024b936ad"
    },
    "currency": "EUR",
    "location" : {
        "countryCode": "DE"
    },
    "priceModelId": "624db246d2730b6011dbfd74",
    "restrictions": {
        "principals": [
            {
                "type": "CUSTOMER",
                "id": "71842741" // customer's ID generated by the Customer Service
            }
        ],
        "siteCodes": [
            "main"
        ]
    },
    "tierValues": [
        {
            "id": "7b819c35-2dc6-4a27-ae1d-2a4d7dc1d5b1",
            "priceValue": "2.34"
        }
    ]
}
```

***

## How to configure a price list

Price lists allow you to create personalized sets of prices for selected products. You can manage price lists and their prices through the Emporix API Price Service.

Take a look at the relationships between price lists and other resources in the Emporix Commerce Engine.

```mermaid
---
config:
  layout: fixed
  theme: base
  look: classic
  themeVariables:
    background: transparent
    lineColor: "#9CBBE3"
    arrowheadColor: "#9CBBE3"
    edgeLabelBackground: "#FFC128"
    edgeLabelTextColor: "#4C5359"
---
classDiagram
    class Currency {
        _code : String
        ...
    }

    class Country {
        _code : String
        name : LocalizedMap
        regions : String[]
        active : Boolean
    }

    class Region {
        _code : String
        name : LocalizedMap
    }

    class PriceList {
        _id : String
        siteCode : String
        name : LocalizedMap
        currency : String
        countries : String[]
        regions : String[]
        customerGroups* : String[]
        validity.from : Date
        validity.to : Date
    }

    class PriceListPrice {
        _id : String
        itemid.itemType : PRODUCT/SKU#42;
        itemid.id : String
        priceListId : String
        priceModelId : String
        tierValues[].id : String
        tierValues[].priceValue : BigDecimal
    }

    class Product {
        _id : String
        ...
    }

    class PriceModel {
        _id : String
        ...
    }

    Currency --> PriceList : currency
    Country --> PriceList : countries
    Region --> PriceList : regions
    Region --> Country : regions
    PriceList --> PriceListPrice : priceListId
    Product --> PriceListPrice : itemid.id
    PriceModel --> PriceListPrice : priceModelId

    style Currency fill:#F2F6FA, stroke:#4C5359
    style Country fill:#F2F6FA, stroke:#4C5359
    style Region fill:#F2F6FA, stroke:#4C5359
    style PriceList fill:#F2F6FA, stroke:#4C5359
    style PriceListPrice fill:#F2F6FA, stroke:#4C5359
    style Product fill:#F2F6FA, stroke:#4C5359
    style PriceModel fill:#F2F6FA, stroke:#4C5359
```

{% hint style="warning" %}
Countries and regions are predefined in the Emporix API Country Service. You can check which countries and regions are available by sending requests to the following endpoints:

* [Retrieving all countries](https://developer.emporix.io/api-documentation/api-guides/configuration/country-service/api-reference/countries#get-country-tenant-countries)
* [Retrieving all regions](https://developer.emporix.io/api-documentation/api-guides/configuration/country-service/api-reference/regions)
{% endhint %}

### Before you start

Make sure you have already finished the [How to set up your first price](price.md#how-to-set-up-your-first-price) tutorial.

### Create a price list

Price lists are site-specific. You can restrict a price list to particular groups of customers with the `countries`, `regions`, and `customerGroups` fields, and make the list time-limited with the `validity` field.

Prices in a list can be expressed in a different currency than originally defined for the list's products.

To create a new price list with a customer group assigned, send a request to the [Creating a new price list](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-lists#post-price-tenant-price-lists) endpoint.

{% hint style="danger" %}
Make sure to set a value for the `currency` field in the request body. Otherwise, the endpoint will respond with a `400` error.
{% endhint %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/price-lists' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: *' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": {
      "en": "Germany price list"
    },
    "currency": "EUR",
    "countries": [
      "DE"
    ],
    "customerGroups": [
      " "
    ],
    "siteCode": "main",
    "validity": {
      "from": "2022-05-01T00:00:00.000Z",
      "to": "2025-05-01T00:00:00.000Z"
    }
  }'
```

Price lists can also be assigned to specific legal entities. When a price list is assigned to a legal entity, it automatically applies to all its subsidiaries as well. You can do the assignment using the `legalEntityId` attribute in the request.

{% hint style="warning" %}
If a price list is assigned to a legal entity, it cannot use the customer groups.
{% endhint %}

To create a new price list with a legal entity, send a request to the [Creating a new price list](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-lists#post-price-tenant-price-lists) endpoint.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/price/{tenant}/price-lists' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": {
      "en": "Price List Legal Entity"
    },
    "currency": "EUR",
    "legalEntityId": "legal-entity-1",
    "siteCode": "example-site-1",
    "validity": {
      "from": "2022-05-01T00:00:00.000Z",
      "to": "2025-05-01T00:00:00.000Z"
    }
  }'
```

When several price lists match a price matching request, the price matching algorithm ranks them and uses only the highest-ranked price lists that contain a price for the product. To learn how customer groups, legal entities, countries, and regions affect the ranking, see [Influence of price lists on price matching](price.md#influence-of-price-lists-on-price-matching).

### Create a price in the list

Prices in lists are structured differently from catalog prices. Catalog prices are the ones defined for products in `Price` objects, as opposed to `PriceListPrice` objects. While each catalog price can be personalized on its own, the validity of all prices in a list is determined by the list's restrictions. A price in a price list needs to reference a relevant product, price model, and pricing tiers.

{% hint style="danger" %}
A single price list can be associated with multiple regions or countries. For this reason, all prices within a list are treated as net values, regardless of the `includesTax` value in their indicated price models.
{% endhint %}

To create a new list-specific price, you need to send a request to the [Adding a new price to a price list](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices-assigned-to-price-lists#post-price-tenant-price-lists-pricelistid-prices) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/price-lists/{priceListId}/prices' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
  "itemId": {
    "itemType": "PRODUCT",
    "id": " "
  },
  "priceModelId": " ",
  "tierValues": [
    {
      "priceValue": "16.99",
      "id": " "
    },
    {
      "priceValue": "15.99",
      "id": " "
    },
    {
      "priceValue": "14.99",
      "id": " "
    }
  ]
}'
```

{% hint style="warning" %}
Bulk price creation

You can add multiple prices to a list at once by sending a request to the [Creating multiple prices for a price list](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices-assigned-to-price-lists#post-price-tenant-price-lists-pricelistid-prices-bulk) endpoint.
{% endhint %}

***

## How to use the price matching functionality

The price matching functionality compares all prices defined for specified products and retrieves the best ones based on a set of criteria. The criteria include:

* `targetCurrency` — Currency in which the prices should be returned.

{% hint style="danger" %}
If you want the price matching functionality to compare prices expressed in multiple currencies, you need to define exchange rates between these currencies and the `targetCurrency` through the [Creating a new exchange rate](https://developer.emporix.io/api-documentation/api-guides/configuration/currency-service/api-reference/currency-exchange#post-currency-tenant-exchanges) endpoint.
{% endhint %}

* `siteCode` — Site for which the prices will be matched. The price matching functionality will only compare prices assigned to this site.
* `targetLocation` — Country for which the prices should be returned.
* `items` — List of products (and their quantities) for which the prices should be compared.
* `principal` — Customer or customer group to whom the prices should apply. When specified, the price matching functionality compares non-personalized prices and the prices offered exclusively to the specified customer. For the `CUSTOMER` type, price lists assigned to any of the customer's groups also match. For the `GROUP` type, price lists assigned to that group match.
* `legalEntityId` — Legal entity the customer buys for. It isn't derived from the `principal`, so send it in the request. When specified, price lists assigned to this legal entity or to one of its parent legal entities match. When not specified, price lists assigned to a legal entity don't match. The `legalEntityId` doesn't affect catalog prices.
* `useFallback` — If no price that matches the criteria is found for the specified site, the price matching functionality will try to find the best price for the main site. To enable this option, this field needs to be set to `true`.

Prices are stored in the system as defined in the price model, with no initial net or gross calculations. Calculations occur during the PriceMatch and PriceSearch algorithms. However, PriceSearch is related to catalog prices only.

The `includesTax` setting, defined at the site or price model level, determines if the algorithm returns net or gross prices. The tax service then manages specific cases:

* Gross to Net: Returns a net price from a gross price for a specific country.
* Net to Gross: Converts a net price to a gross price using a country's specific tax class.
* Gross to Gross: Adjusts a gross price between countries by first converting to net, then applying the destination country's tax class.

{% hint style="warning" %}
The process shown in the flowchart is repeated for each product indicated in the request.
{% endhint %}

To find out how the price matching functionality works in detail, check out the flowchart.

**Version A: one diagram**

```mermaid
---
config:
  layout: fixed
  theme: base
  look: classic
  themeVariables:
    background: transparent
    lineColor: "#9CBBE3"
    arrowheadColor: "#9CBBE3"
    edgeLabelBackground: "#FFC128"
    edgeLabelTextColor: "#4C5359"
---
flowchart TD
    START(["Start"]) --> REQUEST("Match price request")
    REQUEST -.- REQUEST_NOTE("Contains a list of items and quantities")
    REQUEST --> SESSION("Get session context")
    SESSION -.- SESSION_NOTE("Returns data based on sessionId:<br/>customerId, siteCode, currency,<br/>cartId, targetLocation, context")
    SESSION --> FIND_LISTS

    subgraph LISTS ["`**MATCH PRICE LISTS**`"]
        FIND_LISTS("Find all price lists that match:<br/>- siteCode<br/>- currency<br/>- country and region (if provided)<br/>- customer group<br/>- effective date")
        FIND_LISTS --> BEST("For each product:<br/>Find the best price for the product")
        BEST --> FOUND_LIST{"Found a price?"}
        FOUND_LIST -->|Yes| ADD_LIST[/"Add the price to the response"/]
    end

    FOUND_LIST -->|No| FIND_PRICES

    subgraph CATALOG ["`**MATCH CATALOG PRICE**`"]
        FIND_PRICES("For each product without a price list price,<br/>find all prices that match:<br/>- siteCode<br/>- productId<br/>- principal (a customer)<br/>- effective date")
        FIND_PRICES --> LOWEST("Find the lowest price for the product")
        LOWEST --> FOUND_CATALOG{"Found a price?"}
        FOUND_CATALOG -->|Yes| ADD_CATALOG[/"Add the price to the response"/]
        FOUND_CATALOG -->|No| FALLBACK{"Is fallback enabled?"}
        FALLBACK -->|Yes| SET_MAIN("Set siteCode to main")
        SET_MAIN -->|Repeat for this product| FIND_PRICES
        FALLBACK -->|No| NO_PRICE[/"Do not add any price for the product"/]
    end

    ADD_LIST --> COLLECT[/"Collect price for each requested product"/]
    ADD_CATALOG --> COLLECT
    COLLECT --> RESPONSE(["Return response"])

    BEST -.- SITE
    LOWEST -.- SITE

    subgraph CALCULATOR ["`**PRICE CALCULATOR**`"]
        SITE("<b>SiteSettingPopulator</b><br/>Fetches the includesTax property from site settings")
        SITE --> BASE("<b>BaseFieldPopulator</b><br/>Prepares the price object for further processing and returning:<br/>- itemId, metadata, priceId, tierValues, salePrice, currency, location, mixins (from price)<br/>- quantity (from request)<br/>- includesTax (from price model)")
        BASE --> TIER_BASE("<b>TierBasePopulator</b><br/>Only if priceModel.tierType is BASIC.<br/>Assigns priceValue from the price to originalValue")
        TIER_BASE --> TIER_VOLUME("<b>TierVolumePopulator</b><br/>Only if priceModel.tierType is VOLUME.<br/>Finds the appropriate tier and assigns its priceValue to originalValue")
        TIER_VOLUME --> TIER_TIERED("<b>TierTieredPopulator</b><br/>Only if priceModel.tierType is TIERED.<br/>Calculates an average price based on the tiers and assigns it to originalValue")
        TIER_TIERED --> EFFECTIVE("<b>EffectiveValuePopulator</b><br/>If price.salePrice is defined, calculates the discounted price<br/>(based on discount rate or discount amount) and assigns it to effectiveValue.<br/>Otherwise, copies originalValue to effectiveValue")
        EFFECTIVE --> CURRENCY("<b>CurrencyPopulator</b><br/>If request.currency is the same as price.currency, does nothing.<br/>Otherwise, recalculates originalValue and effectiveValue based on the exchangeRate<br/>from the currency service. If the exchangeRate is not defined, rejects the price")
        CURRENCY --> TAX("<b>TaxPopulator</b><br/>Fetches the product with its tax configuration (Country to TaxClass)<br/>and calculates taxes for originalValue and effectiveValue.<br/>Tax calculation request:<br/>- sourceTax class from price.location.countryCode<br/>- targetTax from request.targetLocation<br/>- includesTax from priceModel.includesTax<br/>The tax service returns the net and gross values.<br/>If the target includesTax is true (siteSettings.includesTax, or priceModel.includesTax if not defined),<br/>uses the gross value for originalValue and effectiveValue. Otherwise, uses the net value.<br/>If a tax class or tax rate is not defined, or any tax calculation error occurs, rejects the price")
        TAX --> TOTAL("<b>TotalValuePopulator</b><br/>Gets request.quantity and priceModel.measurementUnit<br/>and converts the unit if needed (for example, kilograms to grams).<br/>totalValue = effectiveValue * requestQuantity / priceQuantity<br/>Example: effectiveValue 1.99, requestQuantity 1.2 kg, priceQuantity 100 g<br/>1.99 * 1200 / 100 = 23.88")
    end

    classDef terminal fill:#A1BDDC,stroke:#4C5359,color:#4C5359
    classDef step fill:#F2F6FA,stroke:#4C5359,color:#4C5359
    classDef search fill:#DDE6EE,stroke:#4C5359,color:#4C5359
    classDef decision fill:#FFC128,stroke:#4C5359,color:#4C5359
    classDef result fill:#FFFFFF,stroke:#3B73BB,stroke-width:2px,color:#4C5359
    classDef rejected fill:#FFFFFF,stroke:#E86C07,stroke-width:2px,color:#4C5359
    classDef calculation fill:#3B73BB,stroke:#4C5359,color:#FFFFFF
    classDef note fill:#FFFFFF,stroke:#99ACBC,stroke-dasharray:5,color:#4C5359
    classDef group fill:#F2FAFE,stroke:#A1BDDC,color:#4C5359
    class START,RESPONSE terminal
    class REQUEST,SESSION,SET_MAIN,SITE,BASE step
    class FIND_LISTS,BEST,FIND_PRICES,LOWEST search
    class FOUND_LIST,FOUND_CATALOG,FALLBACK decision
    class ADD_LIST,ADD_CATALOG,COLLECT result
    class NO_PRICE rejected
    class TIER_BASE,TIER_VOLUME,TIER_TIERED,EFFECTIVE,CURRENCY,TAX,TOTAL calculation
    class REQUEST_NOTE,SESSION_NOTE note
    class LISTS,CATALOG,CALCULATOR group
```

**Version B: two diagrams**

The following flowchart shows the price matching flow:

```mermaid
---
config:
  layout: fixed
  theme: base
  look: classic
  themeVariables:
    background: transparent
    lineColor: "#9CBBE3"
    arrowheadColor: "#9CBBE3"
    edgeLabelBackground: "#FFC128"
    edgeLabelTextColor: "#4C5359"
---
flowchart TD
    START(["Start"]) --> REQUEST("Match price request")
    REQUEST --> SESSION("Get session context")
    SESSION --> FIND_LISTS
    REQUEST -.- REQUEST_NOTE("Contains a list of items and quantities")
    SESSION -.- SESSION_NOTE("Returns data based on sessionId:<br/>customerId, siteCode, currency,<br/>cartId, targetLocation, context")

    subgraph LISTS ["`**MATCH PRICE LISTS**`"]
        FIND_LISTS("Find matching price lists")
        FIND_LISTS --> BEST("Find the best price for the product")
        BEST --> FOUND_LIST("Found a price?")
        FOUND_LIST -->|Yes| ADD_LIST("Add the price to the response")
    end

    FOUND_LIST -->|No| FIND_PRICES

    subgraph CATALOG ["`**MATCH CATALOG PRICE**`"]
        FIND_PRICES("Find matching catalog prices")
        FIND_PRICES --> LOWEST("Find the lowest price for the product")
        LOWEST --> FOUND_CATALOG("Found a price?")
        FOUND_CATALOG -->|Yes| ADD_CATALOG("Add the price to the response")
        FOUND_CATALOG -->|No| FALLBACK("Is fallback enabled?")
        FALLBACK -->|Yes| SET_MAIN("Set siteCode to main")
        SET_MAIN -->|Repeat for this product| FIND_PRICES
        FALLBACK -->|No| NO_PRICE("Do not add any price for the product")
    end

    ADD_LIST --> COLLECT("Collect price for each requested product")
    ADD_CATALOG --> COLLECT
    COLLECT --> RESPONSE(["Return response"])

    CALCULATOR("`**PRICE CALCULATOR**`")
    BEST -.- CALCULATOR
    LOWEST -.- CALCULATOR

    classDef terminal fill:#A1BDDC,stroke:#4C5359,color:#4C5359
    classDef step fill:#F2F6FA,stroke:#4C5359,color:#4C5359
    classDef search fill:#DDE6EE,stroke:#4C5359,color:#4C5359
    classDef decision fill:#FFC128,stroke:#4C5359,color:#4C5359
    classDef result fill:#FFFFFF,stroke:#3B73BB,stroke-width:2px,color:#4C5359
    classDef rejected fill:#FFFFFF,stroke:#E86C07,stroke-width:2px,color:#4C5359
    classDef calculation fill:#3B73BB,stroke:#4C5359,color:#FFFFFF
    classDef note fill:#FFFFFF,stroke:#99ACBC,stroke-dasharray:5,color:#4C5359
    classDef group fill:#F2FAFE,stroke:#A1BDDC,color:#4C5359
    class START,RESPONSE terminal
    class REQUEST,SESSION,SET_MAIN step
    class FIND_LISTS,BEST,FIND_PRICES,LOWEST search
    class FOUND_LIST,FOUND_CATALOG,FALLBACK decision
    class ADD_LIST,ADD_CATALOG,COLLECT result
    class NO_PRICE rejected
    class CALCULATOR calculation
    class REQUEST_NOTE,SESSION_NOTE note
    class LISTS,CATALOG group
```

The algorithm uses the following matching criteria:

* Price lists: `siteCode`, currency, country and region (if provided), customer group, and effective date.
* Catalog prices: `siteCode`, `productId`, principal (a customer), and effective date. The algorithm checks catalog prices only for products without a price list price.

Both price searches use the price calculator. The following flowchart shows its steps:

```mermaid
---
config:
  layout: fixed
  theme: base
  look: classic
  themeVariables:
    background: transparent
    lineColor: "#9CBBE3"
    arrowheadColor: "#9CBBE3"
    edgeLabelBackground: "#FFC128"
    edgeLabelTextColor: "#4C5359"
---
flowchart TD
    subgraph CALCULATOR ["`**PRICE CALCULATOR**`"]
        direction TB
        SITE("<b>SiteSettingPopulator</b><br/>Fetch the site tax setting")
        SITE --> BASE("<b>BaseFieldPopulator</b><br/>Prepare the price object")
        BASE --> TYPE("Tier type?")
        TYPE -->|BASIC| TIER_BASE("<b>TierBasePopulator</b><br/>Use the price value")
        TYPE -->|VOLUME| TIER_VOLUME("<b>TierVolumePopulator</b><br/>Use the matching tier's value")
        TYPE -->|TIERED| TIER_TIERED("<b>TierTieredPopulator</b><br/>Calculate the average price")
        TIER_BASE --> EFFECTIVE("<b>EffectiveValuePopulator</b><br/>Apply the discount")
        TIER_VOLUME --> EFFECTIVE
        TIER_TIERED --> EFFECTIVE
        EFFECTIVE --> CURRENCY("<b>CurrencyPopulator</b><br/>Convert the currency")
        CURRENCY --> TAX("<b>TaxPopulator</b><br/>Calculate taxes")
        TAX --> TOTAL("<b>TotalValuePopulator</b><br/>Calculate the total value")
        CURRENCY -->|No exchange rate| REJECT(["Reject the price"])
        TAX -->|Tax error| REJECT
    end

    classDef step fill:#F2F6FA,stroke:#4C5359,color:#4C5359
    classDef decision fill:#FFC128,stroke:#4C5359,color:#4C5359
    classDef calculation fill:#FFFFFF,stroke:#3B73BB,stroke-width:2px,color:#4C5359
    classDef rejected fill:#FFFFFF,stroke:#E86C07,stroke-width:2px,color:#4C5359
    classDef group fill:#F2FAFE,stroke:#3B73BB,color:#4C5359
    class SITE,BASE step
    class TYPE decision
    class TIER_BASE,TIER_VOLUME,TIER_TIERED,EFFECTIVE,CURRENCY,TAX,TOTAL calculation
    class REJECT rejected
    class CALCULATOR group
```

The following table describes the steps in detail:

| Step | Description |
| ---- | ----------- |
| `SiteSettingPopulator` | Fetches the `includesTax` property from site settings. |
| `BaseFieldPopulator` | Prepares the price object for further processing and returning. It takes `itemId`, `metadata`, `priceId`, `tierValues`, `salePrice`, `currency`, `location`, and `mixins` from the price, `quantity` from the request, and `includesTax` from the price model. |
| `TierBasePopulator` | Runs only if `priceModel.tierType` is `BASIC`. Assigns `priceValue` from the price to `originalValue`. |
| `TierVolumePopulator` | Runs only if `priceModel.tierType` is `VOLUME`. Finds the appropriate tier and assigns its `priceValue` to `originalValue`. |
| `TierTieredPopulator` | Runs only if `priceModel.tierType` is `TIERED`. Calculates an average price based on the tiers and assigns it to `originalValue`. |
| `EffectiveValuePopulator` | If `price.salePrice` is defined, calculates the discounted price based on the discount rate or discount amount, and assigns it to `effectiveValue`. Otherwise, copies `originalValue` to `effectiveValue`. |
| `CurrencyPopulator` | If `request.currency` is the same as `price.currency`, does nothing. Otherwise, checks in the currency service if an `exchangeRate` is defined between the currencies, and recalculates `originalValue` and `effectiveValue` based on it. If the `exchangeRate` is not defined, rejects the price from further processing. |
| `TaxPopulator` | <p>Fetches the product, which contains a tax configuration (country to tax class), and calculates taxes for <code>originalValue</code> and <code>effectiveValue</code>.</p><p>In the tax calculation request, the <code>sourceTax</code> class is taken from <code>price.location.countryCode</code>, <code>targetTax</code> from <code>request.targetLocation</code>, and <code>includesTax</code> from <code>priceModel.includesTax</code>. The tax service returns the net and gross values.</p><p>If the target <code>includesTax</code> is <code>true</code>, uses the gross value for <code>originalValue</code> and <code>effectiveValue</code>. Otherwise, uses the net value. The target <code>includesTax</code> is <code>siteSettings.includesTax</code> or, if not defined, <code>priceModel.includesTax</code>.</p><p>Rejects the price if any of the tax classes is not defined, or if any error occurs during tax calculation, for example, when the tax rate is not defined.</p> |
| `TotalValuePopulator` | <p>Gets <code>request.quantity</code> and <code>priceModel.measurementUnit</code>, and converts the unit if needed, for example, kilograms to grams.</p><p>Calculates <code>totalValue</code> as <code>effectiveValue * requestQuantity / priceQuantity</code>. For example, for an <code>effectiveValue</code> of 1.99, a <code>requestQuantity</code> of 1.2 kg, and a <code>priceQuantity</code> of 100 g, the result is 1.99 * 1200 / 100 = 23.88.</p> |

{% hint style="warning" %}
To check out the flowchart for the _Look for the best price in price lists_ subprocess, check out the [Influence of price lists on price matching](price.md#influence-of-price-lists-on-price-matching) section.
{% endhint %}

### Influence of price lists on price matching

Price lists take precedence over catalog prices. Catalog prices are the ones defined for products in `Price` objects, as opposed to `PriceListPrice` objects. If there are price lists that match the request criteria, the price matching algorithm checks whether these lists contain prices for requested products before searching through catalog prices.

A price list matches the request when all of the following conditions are met:

* The price list is assigned to the requested site or to no site.
* The price list currency is the `targetCurrency`. Price lists in other currencies are not converted and don't match.
* The price list is assigned to the target country, to one of the country's regions, or to no countries or regions.
* The price list has no customer groups, or at least one of its customer groups matches the `principal`: one of the customer's groups for the `CUSTOMER` type, or the group itself for the `GROUP` type.
* The price list has no legal entity, or its legal entity is the `legalEntityId` or one of its parent legal entities.
* The price list is valid at the time of the request.

The price matching algorithm ranks the matching price lists by the following criteria, in this order. Each criterion only decides between price lists that are equal in the criteria before it:

1. The price list matches the customer. It is assigned to at least one of the customer groups of the `principal`, or to the `legalEntityId` or one of its parent legal entities. These price lists rank above the ones that don't match the customer. The number of matched customer groups doesn't change the rank, and customer group, legal entity, and parent legal entity price lists rank the same.
2. The price list is assigned to the target country. These price lists rank above the ones assigned only to regions or to no countries or regions.
3. The price list is assigned to more of the target country's regions. Price lists with more matched regions rank higher.

Price lists that are equal in all three criteria share a rank. A price list without customer groups, a legal entity, countries, or regions has the lowest rank.

For each product, the price matching algorithm checks the ranks from the highest to the lowest and stops at the first rank that contains a price for the product. From this rank, it returns the price with the lowest `effectiveValue`. The algorithm doesn't compare prices from the ranks below, even if they are lower. If no rank contains a price for the product, the algorithm searches through catalog prices.

The algorithm also searches through catalog prices when the rank it stops at contains prices for the product, but none of these prices can be calculated for the request. For example, the requested quantity can't be converted to the unit of the price model, or the product has no tax class. In this case, the algorithm doesn't move on to the ranks below.

{% hint style="warning" %}
The country and regions still decide between price lists that match the customer. For example, a customer group price list assigned to the target country ranks above a legal entity price list assigned to no countries, even if the legal entity price is lower. To make the algorithm compare the prices of such price lists, assign them to the same countries and regions.
{% endhint %}

The following flowchart shows the _Look for the best price in price lists_ subprocess for each product:

```mermaid
---
config:
  layout: fixed
  theme: base
  look: classic
  themeVariables:
    background: transparent
    lineColor: "#9CBBE3"
    arrowheadColor: "#9CBBE3"
    edgeLabelBackground: "#FFC128"
    edgeLabelTextColor: "#4C5359"
---
flowchart TD
    START(["Product from the request"]) --> FIND("Find matching price lists")
    FIND --> ANY{"Any matching price lists?"}
    ANY -->|No| CATALOG(["Search through catalog prices"])
    ANY -->|Yes| RANK("Rank the price lists:<br/>1. Match the customer<br/>2. Match the country<br/>3. Match more regions")
    RANK --> TOP("Take the highest rank")
    TOP --> HAS{"Price for the product in this rank?"}
    HAS -->|Yes| CALC{"Can any of these prices be calculated?"}
    CALC -->|Yes| LOWEST(["Return the lowest price in this rank"])
    CALC -->|No| CATALOG
    HAS -->|No| MORE{"Is there a lower rank?"}
    MORE -->|Yes| NEXT("Take the next rank")
    NEXT --> HAS
    MORE -->|No| CATALOG

    classDef terminal fill:#A1BDDC,stroke:#4C5359,color:#4C5359
    classDef step fill:#F2F6FA,stroke:#4C5359,color:#4C5359
    classDef search fill:#DDE6EE,stroke:#4C5359,color:#4C5359
    classDef decision fill:#FFC128,stroke:#4C5359,color:#4C5359
    class START,LOWEST,CATALOG terminal
    class RANK,TOP,NEXT step
    class FIND search
    class ANY,HAS,CALC,MORE decision
```

For example, a customer belongs to customer groups A and B and buys for the legal entity L. The price matching request contains the customer as the `principal` with the `CUSTOMER` type, `L` as the `legalEntityId`, and `DE` as the target country. All of the following price lists are assigned to the `main` site and the `DE` country, use the `EUR` currency, and contain a price for the requested product:

| Price list assigned to | Matches the customer | Price |
| -------------- | -------------------- | ----- |
| Customer groups A and B | Yes | 20 EUR |
| Customer group A | Yes | 18 EUR |
| Legal entity L | Yes | 15 EUR |
| No customer groups and no legal entity | No | 12 EUR |

The first three price lists share the highest rank, so the price matching algorithm returns 15 EUR from the legal entity price list. The algorithm stops at the highest rank, so it doesn't compare the 12 EUR price from the lower-ranked price list. If none of the first three price lists contained a price for the product, the algorithm would return 12 EUR.

### Before you start

Make sure you have already finished the [How to set up your first price](price.md#how-to-set-up-your-first-price) tutorial.

### Create a product

Create a sample product through the [Creating a new product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products) endpoint. For this tutorial, we've chosen bananas as an example:

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../products-labels-and-brands/product-service/api-reference/" %}
[api-reference](../../products-labels-and-brands/product-service/api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/product/{tenant}/products?skipVariantGeneration=false&doIndex=true' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: *' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": {
      "en": "Bananas"
    },
    "code": "BANANAS_KG",
    "description": {
      "en": "Fresh bananas. Yum!"
    },
    "published": true,
    "taxClasses": {
      "DE": "STANDARD"
    },
    "productType": "BASIC",
    "mixins": {
      "salePricesData": {
        "salePrices": [
          {
            "salePriceStart": "2021-07-20T22:00:00.000Z",
            "salePriceAmount": 6.7,
            "salePriceEnd": "2021-07-25T21:59:59.000Z",
            "enabled": false
          }
        ]
      },
      "productCustomAttributes": {
        "pricingMeasurePrice": 13,
        "unitPricingMeasure": {
          "value": 133,
          "unitCode": "GRM"
        },
        "unitPricingBaseMeasure": {
          "value": 100,
          "unitCode": "GRM"
        },
        "pricingMeasure": {
          "value": 100,
          "unitCode": "GRM"
        },
        "orderUnit": "H87",
        "minOrderQuantity": 2,
        "maxOrderQuantity": 10,
        "defaultOrderQuantity": 5
      }
    },
    "metadata": {
      "mixins": {
        "productCustomAttributes": "https://res.cloudinary.com/saas-ag/raw/upload/schemata/productCustomAttributesMixIn.v29.json",
        "salePricesData": "https://res.cloudinary.com/saas-ag/raw/upload/schemata/salePriceData.json"
      }
    }
  }'
```

### Define multiple prices

Now, define a couple of prices that the price matching functionality will be able to compare.

Start with defining a price model with [Creating a price model](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-models#post-price-tenant-pricemodels) endpoint where the bananas' price per kilogram is constant regardless of the ordered quantity:

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/priceModels' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: *' \
  -H 'Content-Type: application/json' \
  -d '{
    "includesTax": true,
    "includesMarkup": false,
    "name": {
      "en": "Bananas - basic pricing",
      "de": " "
    },
    "description": {
      "en": "Basic price model for bananas.",
      "de": " "
    },
    "tierDefinition": {
      "tierType": "BASIC",
      "tiers": [
        {
          "minQuantity": {
            "quantity": 0,
            "unitCode": "kg"
          }
        }
      ]
    },
    "measurementUnit": {
      "quantity": 1,
      "unitCode": "kg"
    }
  }'
```

Now, retrieve the automatically-generated ID of the pricing tier, use the [Retrieve a price model](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-models#get-price-tenant-pricemodels-pricemodelid) endpoint

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X GET \
  'https://api.emporix.io/price/{tenant}/priceModels/{priceModelId}' \
  -H 'Accept-Language: *' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

Once you know the tier ID, define a price for the bananas, use the [Creating a new price](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices#post-price-tenant-prices) endpoint:

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/prices' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "6245aa0a78a8576e338fa9c4",
    "itemId": {
      "itemType": "PRODUCT",
      "id": " "
    },
    "currency": "EUR",
    "location": {
      "countryCode": "DE"
    },
    "priceModelId": " ",
    "restrictions": {
      "siteCodes": [
        "main"
      ]
    },
    "tierValues": [
      {
        "priceValue": "1.50",
        "id": " "
      }
    ]
  }'
```

Then, define a price model where the price per kilogram changes based on the ordered quantity:

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/priceModels' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: *' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": {
      "en": "Bananas - volume pricing"
    },
    "description": {
      "en": "Volume price model for bananas."
    },
    "includesTax": true,
    "includesMarkup": false,
    "measurementUnit": {
      "quantity": 1,
      "unitCode": "kg"
    },
    "tierDefinition": {
      "tierType": "VOLUME",
      "tiers": [
        {
          "minQuantity": {
            "quantity": 0,
            "unitCode": "kg"
          }
        },
        {
          "minQuantity": {
            "quantity": 5,
            "unitCode": "kg"
          }
        },
        {
          "minQuantity": {
            "quantity": 10,
            "unitCode": "kg"
          }
        }
      ]
    }
  }'
```

Now, retrieve the automatically-generated IDs of the pricing tiers, use the [Retrieve a price model](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-models#get-price-tenant-pricemodels-pricemodelid) endpoint

```bash
curl -i -X GET \
  'https://api.emporix.io/price/{tenant}/priceModels/{priceModelId}' \
  -H 'Accept-Language: *' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

Once you know the tier IDs, define another price for the bananas, use the [Creating a new price](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices#post-price-tenant-prices) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/prices' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "6245aa0a78a8576e338fa9c4",
    "itemId": {
      "itemType": "PRODUCT",
      "id": " "
    },
    "currency": "EUR",
    "location": {
      "countryCode": "DE"
    },
    "priceModelId": "6245a8f578a8576e338fa9c3",
    "restrictions": {
      "siteCodes": [
        "main"
      ]
    },
    "tierValues": [
      {
        "priceValue": "1.50",
        "id": " "
      },
      {
        "priceValue": "1.25",
        "id": " "
      },
      {
        "priceValue": "1.00",
        "id": " "
      }
    ]
  }'
```

### Find the best price

Now that you have defined multiple prices for the bananas, you can send a request to the [Matching prices for specific attributes](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-matching#post-price-tenant-match-prices) endpoint to find which price is the lowest.

Check the best price for both one kilogram and ten kilograms of bananas:

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/match-prices' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "targetCurrency": "EUR",
    "siteCode": "main",
    "targetLocation": {
      "countryCode": "DE"
    },
    "items": [
      {
        "itemId": {
          "itemType": "PRODUCT",
          "id": " "
        },
        "quantity": {
          "quantity": 1,
          "unitCode": "kg"
        }
      },
      {
        "itemId": {
          "itemType": "PRODUCT",
          "id": " "
        },
        "quantity": {
          "quantity": 10,
          "unitCode": "kg"
        }
      }
    ]
  }'
```

The lowest prices are returned in the `priceId` fields. The total price for defined quantities is returned in the `totalValue` fields.

***

## How to calculate gross prices between countries

You can calculate gross prices between countries through the [Matching prices for specific attributes](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-matching#post-price-tenant-match-prices) endpoint.

{% hint style="warning" %}
This tutorial presents how to calculate gross prices between countries based on `Price` objects.

To learn how to calculate gross prices between countries based on specific values, check out [_How to calculate gross values between countries_](../tax-service/tax.md#how-to-calculate-gross-values-between-countries) in the Tax Service tutorial.
{% endhint %}

### Before you start

Make sure you have already finished the [How to set up your first price](price.md#how-to-set-up-your-first-price) tutorial.

### Define sales tax rates for the desired country

Gross prices between countries are calculated based on these countries' sales tax rates.

Define sales tax rates for the desired country by sending a request to the [Creating a new tax configuration](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/tax-service/api-reference/taxes#post-tax-tenant-taxes) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../tax-service/api-reference/" %}
[api-reference](../tax-service/api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/tax/{tenant}/taxes' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: *' \
  -H 'Content-Type: application/json' \
  -d '{
  "location": {
    "countryCode": "AT"
  },
  "taxClasses": [
    {
      "code": "STANDARD",
      "name": {
        "en": "Standard"
      },
      "order": 0,
      "rate": 20,
      "isDefault": true
    },
    {
      "code": "REDUCED_13",
      "name": {
        "en": "Reduced - 13%"
      },
      "order": 0,
      "rate": 13
    },
    {
      "code": "REDUCED_10",
      "name": {
        "en": "Reduced - 10%"
      },
      "order": 0,
      "rate": 10
    },
    {
      "code": "ZERO",
      "name": {
        "en": "Zero"
      },
      "order": 0,
      "rate": 0
    }
  ]
}'
```

### Update the product's tax classes

When calculating a gross price for another country, the price matching functionality checks tax classes assigned to the product that the original price is defined for.

To update a product with applicable tax classes, send a request to the [Partially updating a product](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#patch-product-tenant-products-productid) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../products-labels-and-brands/product-service/api-reference/" %}
[api-reference](../../products-labels-and-brands/product-service/api-reference/)
{% endcontent-ref %}

```bash
curl -i -X PATCH \
  'https://api.emporix.io/product/{tenant}/products/{productId}?skipVariantGeneration=false&doIndex=true' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
   "published": true,
   "taxClasses": {
    "DE": "STANDARD",
    "AT": "STANDARD"
  },
  "metadata": {}
}'
```

### Calculate the price for the desired country

To calculate a gross price between countries, send a request to the [Matching prices for specific attributes](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-matching) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/match-prices' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "targetCurrency": "EUR",
    "siteCode": "main",
    "targetLocation": {
      "countryCode": "AT"
    },
    "items": [
      {
        "itemId": {
          "itemType": "PRICE",
          "id": " "
        },
        "quantity": {
          "quantity": 1,
          "unitCode": "pc"
        }
      }
    ]
}'
```

The gross price calculated for the specified country is returned in the `totalValue` field.

***

## How to retrieve a price in another currency

You can calculate a price's value in another currency through the [Matching prices for specific attributes](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-matching) endpoint.

### Before you start

Make sure you have already finished the [How to set up your first price](price.md#how-to-set-up-your-first-price) tutorial.

### Add a new currency

Add the currency in which the price will be retrieved to your configuration of currencies by sending a request to the [Creating a new currency](https://developer.emporix.io/api-documentation/api-guides/configuration/currency-service/api-reference/currencies#post-currency-tenant-currencies) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../configuration/currency-service/api-reference/" %}
[api-reference](../../configuration/currency-service/api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/currency/{tenant}/currencies' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: de' \
  -H 'Content-Type: application/json' \
  -d '{
  "code": "USD",
  "name": {
    "en": "United States Dollar",
    "pl": "Dolar amerykański",
    "de": "US-Dollar"
  }
}'
```

### Define a currency exchange rate

When calculating a price in another currency, the price matching functionality checks the defined exchange rate between the desired currency and the one in which price is originally expressed.

{% hint style="danger" %}
Important

Currently, the exchange rates are defined statically and are not influenced by actual currency exchange rates. If you want the statically defined exchange rates to reflect the actual rates more closely, you will need to manually update these on a regular basis.
{% endhint %}

To define a new exchange rate, send a request to the [Creating a new exchange rate](https://developer.emporix.io/api-documentation/api-guides/configuration/currency-service/api-reference/currency-exchange#post-currency-tenant-exchanges) endpoint:

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../configuration/currency-service/api-reference/" %}
[api-reference](../../configuration/currency-service/api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/currency/{tenant}/exchanges' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "sourceCurrency": "EUR",
    "targetCurrency": "USD",
    "rate": "1.00"
  }'
```

### Retrieve a price in the desired currency

To retrieve a price in the desired currency, send a request to the [Matching prices for specific attributes](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-matching) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/match-prices' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "targetCurrency": "USD",
    "siteCode": "main",
    "targetLocation": {
      "countryCode": "DE"
    },
    "items": [
      {
        "itemId": {
          "itemType": "PRICE",
          "id": " "
        },
        "quantity": {
          "quantity": 1,
          "unitCode": "pc"
        }
      }
    ]
  }'
```

The price calculated in the specified currency is returned in the `totalValue` field.

***

## How to configure a site to express all prices as net values

When you retrieve prices through the [Retrieving all prices](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices) endpoint, their values will be gross or net based on the `includesTax` value specified in these prices' models.

To retrieve prices as gross or net based on their sites' settings, you need to retrieve them with the [price matching functionality](price.md#how-to-use-the-price-matching-functionality).

To always retrieve prices for a particular site as net values, you need to set that site's `includesTax` field to `false`.

{% hint style="warning" %}
If you don't specify a site's `includesTax` value, the price matching functionality will return a price as gross or net based on the `includesTax` value specified in the price's model.
{% endhint %}

You can manage your sites through the Emporix API [Site Settings Service](../../configuration/site-settings-service/).

### Update your site's `includesTax` field

To add or update the `includesTax` field in your site's settings, you need to send a request to the [Partially updating a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#patch-site-tenant-sites-sitecode) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../configuration/site-settings-service/api-reference/" %}
[api-reference](../../configuration/site-settings-service/api-reference/)
{% endcontent-ref %}

```bash
curl -i -X PATCH \
  'https://api.emporix.io/site/{tenant}/sites/{siteCode}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
  "defaultLanguage": "en",
  "includesTax": true
}'
```
 
