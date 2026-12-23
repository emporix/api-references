---
seo:
  title: Checkout Service Tutorials
  description: checkout setup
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

# Checkout Tutorial

As the checkout functionality is the core of your commerce operations, make sure it works properly in your online store.

The checkout service validates data that comes from different points in the system: cart, order, payment, delivery zone, shipping method, tax, and customer. Therefore, you need proper configuration of these services to make checkout work as expected.\
This tutorial guides you through the basic setup of the checkout service.

## How to configure the Checkout Service

Gather information about a customer's session on the storefront - you need details about the customer's access and session tokens as these details influence the checkout process.

{% stepper %}
{% step %}
##### Anonymous session start

When a user enters your storefront, before they choose to log in, an anonymous user session is created.

Get an anonymous access token by sending a request to the [Requesting an anonymous token](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#get-customerlogin-auth-anonymous-login) endpoint.

```bash
curl -i -X GET \
  'https://api.emporix.io/customerlogin/auth/anonymous/login?tenant={tenant}&client_id={client_id}'
```
{% endstep %}

{% step %}
##### Log the customer in

Send an authorization request to the [Logging in a customer](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-login) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/customer/{tenant}/login' \
  -H 'Authorization: string' \
  -H 'Content-Type: application/json' \
  -d '{
    "email": "customer@emporix.com",
    "password": "Qwurmdch673;'\''"
  }'
```

{% hint style="warning" %}
You can skip this step and continue with the checkout process as a guest customer without the need to log in.
{% endhint %}

This operation returns the customer's access token and Saas token, which convey information about the customer and their activities on the storefront. You might need these details in subsequent steps to get a proper authorization when a customer is logged in.
{% endstep %}
{% endstepper %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../companies-and-customers/customer-service/api-reference/" %}
[api-reference](../../companies-and-customers/customer-service/api-reference/)
{% endcontent-ref %}

### Add tax configuration

Each country that you operate in may have different tax rules for different products and services. Add relevant configuration to calculate taxes accordingly.

{% stepper %}
{% step %}
##### Add tax configuration

Send a request to the [Creating a new tax configuration](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/tax-service/api-reference/taxes#post-tax-tenant-taxes) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/tax/{tenant}/taxes' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: *' \
  -H 'Content-Type: application/json' \
  -d '{
    "location": {
      "countryCode": "DE"
    },
    "taxClasses": [
      {
        "code": "STANDARD",
        "name": {
          "en": "Standard"
        },
        "order": 0,
        "rate": 19,
        "isDefault": true
      },
      {
        "code": "REDUCED",
        "name": {
          "en": "Reduced"
        },
        "order": 1,
        "rate": 7
      },
      {
        "code": "ZERO",
        "name": {
          "en": "Zero"
        },
        "order": 2,
        "rate": 0
      }
    ]
  }'
```
{% endstep %}
{% endstepper %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../prices-and-taxes/tax-service/api-reference/" %}
[api-reference](../../prices-and-taxes/tax-service/api-reference/)
{% endcontent-ref %}

### Define the delivery zone, method, and time

Delivery zone is the area where you ship your goods to. You can define a country, or a zip code that you operate within. Delivery method is dependant on a specific site and delivery zone.

{% stepper %}
{% step %}
##### Define the delivery zone

Send a request to the [Creating a shipping zone](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/shipping-zones#post-shipping-tenant-site-zones) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/shipping/{tenant}/{site}/zones' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: fr' \
  -H 'Content-Type: application/json' \
  -d '{
    "shipTo": [
      {
        "country": "DE",
        "postalCode": "70190"
      }
    ],
    "name": "Zone 1",
    "id": "zone1",
    "default": true
  }'
```
{% endstep %}

{% step %}
##### Specify how the goods can be shipped to a customer

Send a request to the [Creating a shipping method](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/shipping-methods#post-shipping-tenant-site-zones-zoneid-methods) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/shipping/{tenant}/{site}/zones/{zoneId}/methods' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: fr' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "fedex-2dayground",
    "name": "FedEx 2Day",
    "active": true,
    "maxOrderValue": {
      "amount": 5000,
      "currency": "EUR"
    },
    "fees": [
      {
        "minOrderValue": {
          "amount": 0,
          "currency": "EUR"
        },
        "cost": {
          "amount": 10,
          "currency": "EUR"
        }
      },
      {
        "minOrderValue": {
          "amount": 50,
          "currency": "EUR"
        },
        "cost": {
          "amount": 9,
          "currency": "EUR"
        },
        "shippingGroupId": "group1"
      },
      {
        "minOrderValue": {
          "amount": 200,
          "currency": "EUR"
        },
        "cost": {
          "amount": 8,
          "currency": "EUR"
        },
        "shippingGroupId": "group2"
      }
    ]
  }'
```
{% endstep %}

{% step %}
##### Define the delivery time

The delivery time is matched with the delivery method and zone by sending the request to the [Creating a delivery time](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/delivery-times-management#post-shipping-tenant-delivery-times) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/shipping/{tenant}/delivery-times?validateOverlap=true' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "siteCode": "main",
    "name": "deliverytime1",
    "isDeliveryDay": true,
    "zoneId": "zone1",
    "day": {
      "weekday": "FRIDAY"
    },
    "isForAllZones": false,
    "timeZoneId": "Europe/Warsaw",
    "deliveryDayShift": 0,
    "slots": [
      {
        "shippingMethod": "method1",
        "deliveryTimeRange": {
          "timeFrom": "10:00",
          "timeTo": "12:00"
        },
        "cutOffTime": {
          "time": "2023-06-12T06:00:00.000Z",
          "deliveryCycleName": "morning"
        },
        "capacity": 100
      }
    ]
  }'
```
{% endstep %}
{% endstepper %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../delivery-and-shipping/shipping/api-reference/" %}
[api-reference](../../delivery-and-shipping/shipping/api-reference/)
{% endcontent-ref %}

### Add products to your store

{% stepper %}
{% step %}
##### Create and add multiple products to your store

Send the request to the [Creating multiple products](https://developer.emporix.io/api-documentation/api-guides/products-labels-and-brands/product-service/api-reference/products#post-product-tenant-products-bulk) endpoint.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/product/{tenant}/products/bulk' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "id": "abc-123",
      "code": "532432412331",
      "name": "Product 1",
      "productType": "BASIC"
    },
    {
      "id": "abc-124",
      "code": "532432412332",
      "name": "Product 2",
      "productType": "BASIC"
    },
    {
      "id": "abc-125",
      "code": "532432412333",
      "name": "Product 3",
      "productType": "BASIC"
    }
  ]'
```
{% endstep %}
{% endstepper %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../products-labels-and-brands/product-service/api-reference/" %}
[api-reference](../../products-labels-and-brands/product-service/api-reference/)
{% endcontent-ref %}

### Create a price model and connect it to products

Price model defines your pricing strategy. You can specify how you want to go about price tiers and selling volumes.

{% stepper %}
{% step %}
##### Define a price model

Send a request to the [Creating a new price model](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-models#post-price-tenant-pricemodels) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/priceModels' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: en' \
  -H 'Content-Type: application/json' \
  -d '{
    "includesTax": true,
    "includesMarkup": true,
    "name": "Piece price model",
    "description": "Sample description",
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
      "quantity": 0,
      "unitCode": "pc"
    }
  }'
```
{% endstep %}

{% step %}
##### Create a price for a specific product

Send a request to the [Creating a new price](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/prices#post-price-tenant-prices) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/prices' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "6245aa0a78a8576e338fa9c4",
    "itemId": {
      "itemType": "PRODUCT",
      "id": "5f5a3a365bac380024b93c45"
    },
    "currency": "EUR",
    "location": {
      "countryCode": "DE"
    },
    "priceModelId": "6245a8f578a8576e338fa9c3",
    "restrictions": {
      "siteCodes": [
        "1111"
      ]
    },
    "tierValues": [
      {
        "id": "{{priceModelId}}",
        "priceValue": 15.99
      },
      {
        "id": "{{priceModelId}}",
        "priceValue": 14.99
      },
      {
        "id": "{{priceModelId}}",
        "priceValue": 13.99
      }
    ]
  }'
```
{% endstep %}

{% step %}
##### Match the price by session context

Allow your customers find the best price based on information retrieved from the session context. Send the request to the [Matching prices for session context](https://developer.emporix.io/api-documentation/api-guides/prices-and-taxes/price-service/api-reference/price-matching#post-price-tenant-match-prices-by-context) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/price/{tenant}/match-prices-by-context' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "items": [
      {
        "itemId": {
          "itemType": "PRODUCT",
          "id": "5f5a39d95bac380024b93c24"
        },
        "quantity": {
          "quantity": 1,
          "unitCode": "kg"
        }
      }
    ]
  }'
```
{% endstep %}
{% endstepper %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../prices-and-taxes/price-service/api-reference/" %}
[api-reference](../../prices-and-taxes/price-service/api-reference/)
{% endcontent-ref %}

### Create a cart

{% hint style="danger" %}
The following requests require using the customer's access token for authorization, either anonymous or logged in, as the response contains the bearer's information.
{% endhint %}

{% stepper %}
{% step %}
##### Enable an option to create a cart on your site while a customer is browsing through your products

Creating a cart takes care of things like gathering customer's session details, even anonymous, or setting up a proper cart's currency for final calculations at checkout. There are two options to create carts using API:

* Create a cart by sending a request to the [Creating a new cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/cart/{tenant}/carts' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -H 'saas-token: eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI2MTQ0MzU2MyIsImV4cCI6MTY5Nzk3MDUyOH0.F0b5jr6KeSoBCj-suTLuasmydaJEudc1ZrESkQXSCGk' \
  -H 'session-id: string' \
  -d '{
    "customerId": "87413250",
    "siteCode": "main",
    "type": "shopping",
    "deliveryWindow": {
      "id": "5b5572a61cf31a000f31eee4",
      "deliveryDate": "2023-06-06T12:00:00.000Z",
      "slotId": "5678-8756-3321-1234"
    },
    "channel": {
      "name": "storefront",
      "source": "https://your-storefront.com/"
    },
    "currency": "EUR"
  }'
```

* Create a cart by sending a `GET` request with `create=true` parameter to the [Retrieving a cart's details by criteria](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#get-cart-tenant-carts) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/cart/{tenant}/carts' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -H 'saas-token: string' \
  -H 'session-id: string' \
  -d '{
    "siteCode": "main",
    "currency": "EUR",
    "type": "shopping",
    "channel": {
      "name": "storefront",
      "source": "https://your-storefront.com/"
    },
    "sessionValidated": true
  }'
```
{% endstep %}

{% step %}
##### Add items to the cart

Send a request to the [Creating a new cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#post-cart-tenant-carts) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/cart/{tenant}/carts/{cartId}/items?siteCode=string' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "itemYrn": "{productYrn}",
    "price": {
      "priceId": "{priceId}",
      "effectiveAmount": 0.3582,
      "originalAmount": 0.3582,
      "currency": "EUR"
    },
    "quantity": 6
  }'
```
{% endstep %}
{% endstepper %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../cart/api-reference/" %}
[api-reference](../cart/api-reference/)
{% endcontent-ref %}

### Define payment methods

{% stepper %}
{% step %}
##### Configure the payment methods

There are several options to configure your payment methods. Check all the available ones in the [Payment Systems](https://developer.emporix.io/api-documentation/api-guides/checkout/payment-gateway) documentation.
{% endstep %}
{% endstepper %}

### Trigger the checkout

{% hint style="warning" %}
To complete the checkout, there are two options:

* The customer has to be logged in to the storefront and then the following request requires using the customer's access token for authorization.
* The customer continues as a guest without logging in - the `customer:guest` field has to be set to `true`.
{% endhint %}

Once a customer places the product in a cart, they can proceed with the checkout process.

Shipping method and zone belong in the checkout request, not on the cart. Checkout Service does not call `/quote/minimum` or `/quote/slot`. A delivery window on the cart is reserved and validated separately; it is not used to pick the shipping fee.

Before you trigger checkout:

* Configure shipping and tax.
* Create a cart with a destination, currency, and an optional `deliveryWindow`.
* Call [Calculating the final shipping cost](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/shipping-cost#post-shipping-tenant-site-quote) (`POST /shipping/{tenant}/{site}/quote`) and present the methods.
* Send the selected method in the checkout request `shipping` object. Map `zone.id`, `methods[].id`, `methods[].name`, and `methods[].fee.amount` to `zoneId`, `methodId`, `methodName`, and `amount`. Include `shippingTaxCode` when the quote returns it.

Prefer a cart address of type `SHIPPING` for the destination. `countryCode` and `zipCode` remain compatible alternatives.

{% hint style="warning" %}
Do not write `methodId`, `zoneId`, or a shipping amount to the cart. The cart model has no field for shipping method selection.
{% endhint %}

A cart can show a shipping estimate from the destination context. Do not reuse that estimate as `shipping.amount` unless the customer selected that same cheapest method.

Checkout Service calls `/quote` again, keeps the method whose `methodId` and `zoneId` match, and rejects the request if the submitted `amount` does not equal the recalculated fee. If a free-shipping discount applies, the recalculated fee must be `0`. If the method or zone does not match exactly one result, checkout fails with invalid shipping information.

Checkout Service validates the data that comes from the customer's session token, the cart, and tiered prices, and then proceeds with the delivery and payment details. Then, it handles the payment and creates an order in the system, closing the cart.

{% stepper %}
{% step %}
##### List available shipping methods

Call [Calculating the final shipping cost](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/shipping-cost#post-shipping-tenant-site-quote) to list methods and fees for the checkout address and cart total.

{% include "../../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X POST \
  'https://api.emporix.io/shipping/{tenant}/{site}/quote' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "customerId": "8765472",
    "cartTotal": {
      "amount": 85.00,
      "currency": "EUR"
    },
    "shipFromAddress": {
      "street": "Fritz-Elsas-Straße",
      "streetNumber": "20",
      "zipCode": "70173",
      "city": "Stuttgart",
      "country": "DE"
    },
    "shipToAddress": {
      "street": "Fritz-Elsas-Straße",
      "streetNumber": "20",
      "zipCode": "70173",
      "city": "Stuttgart",
      "country": "DE"
    }
  }'
```

The response lists matching methods, grouped by zone:

```json
[
  {
    "zone": {
      "id": "zone1",
      "name": "Zone 1"
    },
    "methods": [
      {
        "id": "fedex-2dayground",
        "name": "FedEx 2Day",
        "fee": {
          "amount": 10,
          "currency": "EUR"
        },
        "shippingTaxCode": "STANDARD"
      }
    ]
  }
]
```
{% endstep %}

{% step %}
##### Start the checkout

Send a request to the [Triggering a checkout](https://developer.emporix.io/api-documentation/api-guides/checkout/checkout/api-reference/checkouts) endpoint.

The following example maps that quote to the checkout `shipping` object: `zone.id` to `zoneId`, `methods[].id` to `methodId`, `methods[].name` to `methodName`, and `methods[].fee.amount` to `amount`. It includes `shippingTaxCode` because the quote returned it. The submitted `amount` must match the quotation for that method and zone.

```bash
curl -i -X POST \
  'https://api.emporix.io/checkout/{tenant}/checkouts/order' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -H 'saas-token: eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI2MTQ0MzU2MyIsImV4cCI6MTY5Nzk3MDUyOH0.F0b5jr6KeSoBCj-suTLuasmydaJEudc1ZrESkQXSCGk' \
  -d '{
    "cartId": "9b36757a-5ea1-4689-9ed3-fb630eb5048c",
    "paymentMethods": [
      {
        "provider": "payment-gateway",
        "customAttributes": {
          "customer": "635544345",
          "modeId": "9a33c7a5-9535-42af-a936-2fa6ece27579"
        },
        "method": "invoice"
      }
    ],
    "currency": "EUR",
    "shipping": {
      "methodId": "fedex-2dayground",
      "zoneId": "zone1",
      "methodName": "FedEx 2Day",
      "amount": 10,
      "shippingTaxCode": "STANDARD"
    },
    "addresses": [
      {
        "contactName": "John Doe",
        "companyName": "Emporix",
        "street": "Fritz-Elsaas",
        "streetNumber": "20",
        "streetAppendix": "",
        "zipCode": "70173",
        "city": "Stuttgart",
        "country": "DE",
        "state": "",
        "contactPhone": "123456789",
        "type": "SHIPPING",
        "metadata": {
          "mixins": {}
        },
        "mixins": {}
      },
      {
        "contactName": "John Doe",
        "companyName": "Emporix",
        "street": "Fritz-Elsaas",
        "streetNumber": "20",
        "streetAppendix": "",
        "zipCode": "70173",
        "city": "Stuttgart",
        "country": "DE",
        "state": "",
        "contactPhone": "123456789",
        "type": "BILLING",
        "metadata": {
          "mixins": {}
        },
        "mixins": {}
      }
    ],
    "customer": {
      "id": "8765472",
      "title": "MR",
      "firstName": "John",
      "middleName": "",
      "lastName": "Doe",
      "contactPhone": "56432245",
      "email": "test@doc.com",
      "company": "Emporix",
      "metadata": {
        "mixins": {}
      },
      "mixins": {}
    }
  }'
```

{% hint style="info" %}
A customer has an owning site when the customer's `siteCode` is set. Customers created while the tenant's `customerAccountScope` configuration is set to `SITE` get an owning site, which cannot be changed. To learn how a customer gets an owning site, see the [Customer Service (Customer Managed) Tutorial](../../companies-and-customers/customer-management/customer-management-tutorial.md#how-to-manage-site-scoped-customer-accounts).

If the customer's access token has a site, the cart must be on that site. In a checkout of a quote from the Quote Service, the quote must be on that site. Otherwise, the checkout is rejected with `403`.

If the `allowAnonymousCheckoutWithExistingCustomerEmail` tenant configuration is `false`, a guest checkout is rejected with `400` when the guest's email address belongs to a customer. The value of `customerAccountScope` decides which customers are checked. If it is set to `TENANT`, these are customers without an owning site. If it is set to `SITE`, these are customers whose owning site is the site of the cart.
{% endhint %}
{% endstep %}
{% endstepper %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}
 
