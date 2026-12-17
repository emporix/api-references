---
seo:
  title: Quote Service Tutorials
  description: Quote Management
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

# Quote Tutorial

The Quote Service allows you to send email notifications to customers every time a new quote is created or updated by the customers themselves or by an employee on their behalf.

## Quote statuses

The Quote Service supports the following status values:

| Status                 | Description                               | Set By            | When Used                                           |
| ---------------------- | ----------------------------------------- | ----------------- | --------------------------------------------------- |
| `CREATING`             | Quote is being created (temporary state)  | System            | During quote creation process                       |
| `AWAITING`             | Quote is ready for employee review        | System            | After quote is created by a customer                |
| `OPEN`                 | Quote is ready for customer review        | Merchant/Employee | When employee sends the quote for customer approval |
| `IN_PROGRESS`          | Active negotiation/changes are being made | Employee/Customer | When employee is modifying the quote, or customer requests changes |
| `ACCEPTED`             | Customer accepted the quote               | Customer          | Customer agrees to terms, triggers order creation   |
| `DECLINED`             | Customer rejected the quote               | Customer          | Customer doesn't want to proceed                    |
| `DECLINED_BY_MERCHANT` | Employee/merchant rejected the quote      | Employee          | Merchant cannot fulfill the request                 |
| `EXPIRED`              | Quote validity period has passed          | System            | When `validTo` date is exceeded                     |

Possible status transitions:

* `AWAITING` -> `OPEN`
* `AWAITING` -> `DECLINED_BY_MERCHANT`
* `CREATING` -> `OPEN`
* `CREATING` -> `IN_PROGRESS` (employee only)
* `EXPIRED` -> `OPEN`
* `IN_PROGRESS` -> `OPEN`
* `IN_PROGRESS` -> `DECLINED_BY_MERCHANT`
* `OPEN` -> `DECLINED`
* `OPEN` -> `ACCEPTED`
* `OPEN` -> `IN_PROGRESS`

{% hint style="info" %}
When an employee creates a quote, its status is `CREATING`.

When a customer creates a quote, its status is `AWAITING`.
{% endhint %}

The whole quote flow and status representations is visible in the diagram:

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
    actorBorder: '#4C5359'
---
graph TD
    CUSTOMER1(CUSTOMER)
    PRODUCTS(PRODUCTS)

    CUSTOMER1 -->|Browses for products| PRODUCTS

    PRODUCTS -->|Adds to cart| CART(CART)
    PRODUCTS -->|Contacts employee| EMPLOYEE1(EMPLOYEE)

    EMPLOYEE1 -->|Creates quote| CREATING(QUOTE: CREATING)
    CART -->|Requests quote| QUOTE_REQUEST(QUOTE: AWAITING)

    QUOTE_REQUEST -->|Notifies| EMPLOYEE2(EMPLOYEE)

    CREATING --> COMPLETE{Prices and addresses complete?}
    COMPLETE -->|Yes - employee sends the quote, complete data required| OPEN(QUOTE: OPEN)
    COMPLETE -->|No - employee starts work| IN_PROGRESS(QUOTE: IN PROGRESS)

    IN_PROGRESS --> EMPLOYEE3(EMPLOYEE)
    EMPLOYEE3 -->|Sends quote - complete data required| OPEN
    EMPLOYEE3 -->|Declines| DECLINED_MERCHANT

    EMPLOYEE2 -->|Declines| DECLINED_MERCHANT(QUOTE: DECLINED_BY_MERCHANT)
    EMPLOYEE2 -->|Approves - complete data required| OPEN

    DECLINED_MERCHANT -->|Notifies| CUSTOMER3(CUSTOMER)

    CUSTOMER2 -->|Validity expired| EXPIRED(QUOTE: EXPIRED)
    EXPIRED --> EMPLOYEE5(EMPLOYEE)
    EMPLOYEE5 -->|Sends quote again - complete data required| OPEN

    OPEN -->|Sent to customer| CUSTOMER2(CUSTOMER)
    OPEN --> EMPLOYEE4(EMPLOYEE)
    EMPLOYEE4 -->|Starts negotiation - optional CHANGE reason and comment| IN_PROGRESS

    CUSTOMER2 -->|Approves - complete data required, approval check if enabled| ACCEPTED(QUOTE: ACCEPTED)
    CUSTOMER2 -->|Rejects| DECLINED(QUOTE: DECLINED)
    CUSTOMER2 -->|Requests changes| IN_PROGRESS

    ACCEPTED -->|Triggers| ORDER(Order Created)

    style CREATING fill:#F2FAFE, stroke:#4C5359
    style OPEN fill:#F2FAFE, stroke:#4C5359
    style IN_PROGRESS fill:#F2FAFE, stroke:#4C5359
    style ACCEPTED fill:#F2FAFE, stroke:#4C5359
    style DECLINED fill:#F2FAFE, stroke:#4C5359
    style DECLINED_MERCHANT fill:#F2FAFE, stroke:#4C5359
    style EXPIRED fill:#F2FAFE, stroke:#4C5359
    style COMPLETE fill:#FFFFFF, stroke:#4C5359

    style CUSTOMER1 fill:#A1BDDC, stroke:#4C5359
    style CUSTOMER2 fill:#A1BDDC, stroke:#4C5359
    style CUSTOMER3 fill:#A1BDDC, stroke:#4C5359
    style EMPLOYEE1 fill:#99ACBC, stroke:#4C5359
    style EMPLOYEE2 fill:#99ACBC, stroke:#4C5359
    style EMPLOYEE3 fill:#99ACBC, stroke:#4C5359
    style EMPLOYEE4 fill:#99ACBC, stroke:#4C5359
    style EMPLOYEE5 fill:#99ACBC, stroke:#4C5359
    style CART fill:#DDE6EE, stroke:#4C5359
    style PRODUCTS fill:#DDE6EE, stroke:#4C5359
    style QUOTE_REQUEST fill:#F2FAFE, stroke:#4C5359
    style ORDER fill:#DDE6EE, stroke:#4C5359
```

## Quote decision reasons

A quote reason is required when a customer changes the quote status from `OPEN` to `DECLINED` or `IN_PROGRESS`, and when an employee changes the quote status from `AWAITING` or `IN_PROGRESS` to `DECLINED_BY_MERCHANT`. When an employee changes the status from `OPEN` or `CREATING` to `IN_PROGRESS`, the reason is optional. Other status changes do not accept a reason.

There are four default reasons that your customers and employees can select for the `DECLINED` or `IN_PROGRESS` quote statuses:

| Quote status | Reason code                                                                                              |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| **DECLINE**  | <ul><li>PRICE_TOO_HIGH</li><li>NO_LONGER_NEEDED</li><li>DELIVERY_TIME_LATE</li><li>OTHER</li></ul>       |
| **CHANGE**   | <ul><li>WRONG_MATERIAL</li><li>PROVIDED_PRICE_TO_HIGH</li><li>DELIVERY_TIME_LATE</li><li>OTHER</li></ul> |

{% hint style="warning" %}
The quote reason of the `DECLINE` type can only be used for the `DECLINED` or `DECLINED_BY_MERCHANT` actions, while the `CHANGE` type can only be used for the `IN_PROGRESS` change of status.
{% endhint %}

If you need custom quote status change reasons, create them by sending a request to the [Creating a reason for changing the quote status](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-reason#post-quote-tenant-quote-reasons) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/quote/{tenant}/quote-reasons' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: de' \
  -H 'Content-Type: application/json' \
  -d '{
    "code": "WRONG_SIZE",
    "type": "Change",
    "message": {
      "en": "The size is wrong",
    }
  }'
```

## How to configure the quote service

The following merchant information is necessary for the pdf file with quote to be generated:

* `merchantName`
* `merchantAddress`
  * `merchantCity`
  * `merchantStreet`
  * `merchantStreetNo`
  * `merchantZipCode`

{% hint style="warning" %}
- The pdf with quote is sent to the customer in the notification email upon the quote creation or change. It's also available for the customer on the storefront.
- If no employee is specified in a quote request, a default employee configured in the tenant settings is used.
{% endhint %}

{% hint style="info" %}
To customize the quote emails or turn them off, see [Quote emails](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/integrations/communication-integration/mailjet#quote-emails).
{% endhint %}

{% stepper %}
{% step %}
##### Retrieve your site's mixins

First, you need to check the current site mixin configuration for the `merchantInfo` parameter by sending a request to the [Retrieving site mixins](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/mixins#get-site-tenant-sites-sitecode-mixins-mixinname) endpoint.

{% hint style="warning" %}
The following scope is required:

`site.site_manage`
{% endhint %}

```bash
curl -i -X GET \
  'https://api.emporix.io/site/{tenant}/sites/{siteCode}/mixins' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```
{% endstep %}

{% step %}
##### Update merchant information

Update the merchant information for your tenant's site by sending a request to the [Partially updating a site mixin](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/mixins#patch-site-tenant-sites-sitecode-mixins-mixinname) endpoint.

{% hint style="warning" %}
The following scope is required:

`site.site_manage`
{% endhint %}

```bash
curl -i -X PATCH \
  'https://api.emporix.io/site/{tenant}/sites/{siteCode}/mixins/{mixinName}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "active": true
  }'
```
{% endstep %}

{% step %}
##### Update available quote status change reasons

There are four default reasons that your customers and employees can select for the `DECLINED` or `IN_PROGRESS` quote statuses, as mentioned in [Quote decision reasons](quote.md#quote-decision-reasons).

You can create new quote status change reasons, by sending a request to the [Creating a reason for changing the quote status](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-reason#post-quote-tenant-quote-reasons) endpoint.

```bash
curl -i -X POST \
  'https://api.emporix.io/quote/{tenant}/quote-reasons' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: de' \
  -H 'Content-Type: application/json' \
  -d '{
    "code": "PRICE_TOO_HIGH",
    "type": "CHANGE",
    "message": {
      "en": "The price is too high",
      "de": "Der Preis ist zu hoch"
    }
  }'
```
{% endstep %}
{% endstepper %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

Site Settings:

{% content-ref url="../../configuration/site-settings-service/api-reference/" %}
[api-reference](../../configuration/site-settings-service/api-reference/)
{% endcontent-ref %}

Quote:

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

## How to manage quote requests

A quote request can be created both by a customer directly on your business' storefront, or by an employee on behalf of a customer.

### Creating a quote by a customer

On the storefront, a customer adds selected products to cart. At checkout, they can proceed to purchasing the items, or requesting a quote. If a customer places a quote request, the [Creating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes) endpoint is called.

{% hint style="warning" %}
The following scope is granted to a customer group:

`quote.quote_manage_own`
{% endhint %}

The customer can place a quote request on the storefront only if they have created a cart with the requested items beforehand.

```bash
curl -i -X POST \
  'https://api.emporix.io/quote/{tenant}/quotes' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "cartId": "4472v8d2309b06d46d3cf19fe",
    "shipping": {
          "value": 10,
          "methodId": "dhl",
          "zoneId": "Zone1",
          "shippingTaxCode": "STANDARD"
      },
      "shippingAddressId": "642c7f7d7fd3eb46339e80c4",
      "billingAddressId": "642c7f7d7fd3eb46339e80c4"
  }'
```

{% hint style="warning" %}
The initial status of a quote request created by a customer is always set to `AWAITING`.
{% endhint %}

{% hint style="info" %}
When a quote is created from a cart, the cart `status` is automatically changed to `CLOSED` and the `quoteId` is set on that cart. This ensures proper traceability between carts and their corresponding quotes.
{% endhint %}

### Creating a quote on behalf of a customer

To create a quote request on behalf of a customer, send a request to the [Creating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes) endpoint.

{% hint style="warning" %}
The following scope is required:

`quote.quote_manage`
{% endhint %}

Use `legalEntityId` to link the quote to a company. When the quote has a billing address, the legal entity must be assigned to it, and the company name is populated from that legal entity. When you set `legalEntityId`, you can omit `billingAddressId` and `shippingAddressId`, or send them empty or as `null`. Send both or neither. A quote without addresses is calculated as net only, without tax and gross values. The quote cannot be set to `OPEN` or `ACCEPTED` until both addresses are set. The `companyName` field is deprecated.

Requests made with a B2B customer token work only with quotes linked to the legal entity from that token. Approval checks use the same legal entity.

```bash
curl -i -X POST \
  'https://api.emporix.io/quote/{tenant}/quotes' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "customerId": "9tt954309b06d46d3cf19fe",
    "employeeId": "7ytw5533f0mo335mfr0l3336",
    "billingAddressId": "64672a8f9939d331699cbe6e",
    "shippingAddressId": "64672a8f943440ft63j995yh",
    "legalEntityId": "le-1",
    "siteCode": "main",
    "currency": "USD",
    "validTo": "2022-04-01T04:37:04.301Z",
    "shipping": {
      "value": 10,
      "methodId": "fedex-2dayground",
      "zoneId": "63440460ceeaa26d794fcbbb",
      "shippingTaxCode": "STANDARD"
    },
    "items": [
      {
        "quantity": {
          "quantity": 1,
          "unitCode": "piece"
        },
        "price": {
          "priceId": "6245aa0a78a8576e338fa9c4",
          "unitPrice": 13,
          "totalNetValue": 13,
          "tax": {
            "taxClass": "STANDARD",
            "taxRate": 20
          }
        },
        "product": {
          "productId": "7i98542309b06d46d3cf19fe"
        }
      }
    ],
    "mixins": {
      "customAttributes": {
        "attribute": {
          "value": 1,
          "unit": "kg"
        }
      }
    },
    "metadata": {
      "mixins": {
        "customAttributes": "https://res.cloudinary.com/saas-ag/raw/upload/emporix-docs/695297f5b3fd5d378296ae41_customAttributes_v2.json"
      }
    }
  }'
```

{% hint style="warning" %}
The initial status of a quote request being created by an employee is always set to `CREATING`, and, subsequently, to `OPEN` when the quote is created.
{% endhint %}

### Updating a quote by an employee

There are two scenarios when an employee may need to update a quote:

* A customer can contact your Customer Service so that an employee updates the quote request on their behalf
* Employee updates the quote request with new information for the customer to review, such as price or status change

To achieve that, the employee needs to send a request to the [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) endpoint.

{% hint style="warning" %}
The following scope is required:

`quote.quote_manage`
{% endhint %}

In this example, an employee updates multiple fields:

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/quote/{tenant}/quotes/{quoteId}' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "ADD",
      "path": "/items",
      "value": {
        "itemId": "2298854309b06d4c6d3cf1zfe",
        "quantity": {
          "quantity": 1,
          "unitCode": "H87"
        },
        "price": {
          "priceId": "14551d2309b06sd46d3cf19bq",
          "unitPrice": 13,
          "totalNetValue": 13,
          "tax": {
            "taxClass": "STANDARD",
            "taxRate": 20
          }
        },
        "product": {
          "productId": "74698542309b06dc46d3cf19fe"
        }
      }
    },
    {
      "op": "REPLACE",
      "path": "/status",
      "value": {
        "value": "OPEN",
        "comment": "new comment"
      }
    },
    {
      "op": "REPLACE",
      "path": "/items/22988s54309b06d46d3acf19fe",
      "value": {
        "quantity": {
          "quantity": 1,
          "unitCode": "H87"
        },
        "price": {
          "priceId": "14551d2309b06sd46d3cf19bq",
          "unitPrice": 13,
          "totalNetValue": 13,
          "tax": {
            "taxClass": "STANDARD",
            "taxRate": 20
          }
        },
        "product": {
          "productId": "74698542309b06dc46d3cf19fe"
        }
      }
    },
    {
      "op": "REMOVE",
      "path": "/items/124dfa82410fas824kfa"
    }
  ]'
```

In the following example, an employee updates only the price of requested item:

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/quote/{tenant}/quotes/{quoteId}' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '[
    {
      "op": "REPLACE",
      "path": "/items/124dfa8241sd0fas824kfa/price",
      "value": {
        "totalNetValue": 13
      }
    }
  ]'
```

### Changing the customer or company of a quote

To change the customer or the company of a quote, send a request to the [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) endpoint with the `/customerId` or `/legalEntityId` path.

{% hint style="warning" %}
The following scope is required:

`quote.quote_manage`
{% endhint %}

In this example, an employee links the quote to a company:

```bash
curl -i -X PATCH \
  'https://api.emporix.io/quote/{tenant}/quotes/{quoteId}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '[
    {
      "op": "REPLACE",
      "path": "/legalEntityId",
      "value": "le-1"
    }
  ]'
```

#### Customer

A customer has an owning site when the customer's `siteCode` is set. Such a customer can be assigned only to a quote for that site. If the owning site differs from the `siteCode` of the quote, the request fails with the `400` status code and the quote keeps its customer.

#### Company

The legal entity must be assigned to the billing address of the quote. Otherwise, the request fails with the `400` status code. The company name is filled from the legal entity.

A legal entity without locations is an exception. You can link it to a quote that has addresses, but the same request cannot contain an address. Otherwise, the request fails with the `400` status code. Linking such a legal entity has the following effects:

* The quote is linked to the company and becomes B2B.
* The billing and shipping addresses of the quote are removed.
* The quote is calculated as net only, and it cannot be `OPEN` or `ACCEPTED` until both addresses are set again.

To unlink the company, send the `REMOVE` operation on the `/legalEntityId` path, or on the deprecated `/companyName` path. Both the company and `legalEntityId` are cleared, and the quote becomes B2C.

### Approving a quote by an employee

When an employee accepts a quote, they approve it to be sent to the customer. Depending on the flow, the quote status changes from 'AWAITING', 'CREATING' or "IN\_PROGRESS" to 'OPEN"'.

{% hint style="warning" %}
The following scope is required:

`quote.quote_manage`
{% endhint %}

```bash
curl -i -X PATCH \
  'https://api.emporix.io/quote/{tenant}/quotes/{quoteId}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "op": "replace",
    "path": "/status",
    "value": {
      "value": "OPEN",
      "comment": "new comment"
    }
  }'
```

The quote must be complete before it can be `OPEN` or `ACCEPTED`. Otherwise, the request fails with the `400` status code and an `errorCode`.

{% hint style="info" %}
For the requirements and error codes, see [Quote completeness](quote.md#quote-completeness).
{% endhint %}

### Starting a negotiation by an employee

An employee can move a quote from the `CREATING` or `OPEN` status to `IN_PROGRESS`, for example to offer the customer a new price. The quote reason is optional. If you send one, it must be of the `CHANGE` type. After the changes, the employee sets the quote to `OPEN` again, as described in [Approving a quote by an employee](quote.md#approving-a-quote-by-an-employee), and the customer gets the notification email with the updated PDF.

{% hint style="warning" %}
The following scope is required:

`quote.quote_manage`
{% endhint %}

```bash
curl -i -X PATCH \
  'https://api.emporix.io/quote/{tenant}/quotes/{quoteId}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '[
    {
      "op": "REPLACE",
      "path": "/status",
      "value": {
        "value": "IN_PROGRESS",
        "comment": "Volume discount offered"
      }
    }
  ]'
```

### Sending a pending quote to the customer

An employee can send a quote that is in the `IN_PROGRESS` status to the customer in the notification email, with the quote PDF attached. The status of the quote does not change. This is useful when the quote cannot be `OPEN` yet, for example when it has no addresses or some items have no price. The quote is sent as it is and does not have to be complete. For details, see [Sending a quote to the customer](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#post-quote-tenant-quotes-quoteid-send).

{% hint style="warning" %}
The following scope is required:

`quote.quote_manage`
{% endhint %}

```bash
curl -i -X POST \
  'https://api.emporix.io/quote/{tenant}/quotes/{quoteId}/send' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```

The request fails with the `400` status code when the quote is not in the `IN_PROGRESS` status.

### Accepting a quote by a customer

When a customer accepts a quote on the storefront, or accepts a quote as an approver, the following endpoint is called: [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid).

{% hint style="warning" %}
The following scope is required:

`quote.quote_manage_own`
{% endhint %}

```bash

curl -i -X PATCH \
  'https://api.emporix.io/quote/{tenant}/quotes/{quoteId}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "op": "replace",
    "path": "/status",
    "value": {
      "value": "ACCEPTED",
      "comment": "new comment"
    }
  }'
```

### Declining a quote by a customer

A quote reason is required when a customer changes the quote status from `OPEN` to `DECLINED` or `IN_PROGRESS`, and when an employee changes the quote status from `AWAITING` or `IN_PROGRESS` to `DECLINED_BY_MERCHANT`. When an employee changes the status from `OPEN` or `CREATING` to `IN_PROGRESS`, the reason is optional. For details, see [Quote decision reasons](quote.md#quote-decision-reasons). On the storefront, when a customer declines the quote, a request to the following endpoint is sent: [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid).

{% hint style="warning" %}
The following scope is granted to the customer group:

`quote.quote_manage_own`
{% endhint %}

If the customer wants to provide a reason for declining a quote, they can choose one of the provided reasons from a list of available reasons and/or add comments.

In this example, a customer receives a quote and decides to decline it because the proposed price is too high. They also add a comment to negotiate the price.

```bash
curl -i -X PATCH \
  'https://api.emporix.io/quote/{tenant}/quotes/{quoteId}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "op": "replace",
    "path": "/status",
    "value": {
      "value": "DECLINED",
      "comment": "Can you make the price 50$ cheaper?",
      "quoteReasonId": "6437ed5dc0dc2925289a5bbd"
    }
  }'
```

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="api-reference/" %}
[api-reference](api-reference/)
{% endcontent-ref %}

### Adding a message to a quote in progress

While a quote is in the `IN_PROGRESS` status, the merchant prepares the quote. To respond to the merchant, the customer adds a message. An employee can add a message in the same way, for example to answer the customer.

{% hint style="warning" %}
A customer request that changes the status of a quote in the `IN_PROGRESS` status with the `REPLACE` operation on the `/status` path is deprecated. Do not use it. To respond to the merchant, add a message with the `ADD` operation on the `/message` path instead.

Until the deprecated behavior is disabled, a change to `IN_PROGRESS` succeeds with the `204` status code and overwrites the status comment and the quote reason that the employee set. A change to `ACCEPTED` or `DECLINED` fails with the `400` status code and no error code.

The deprecated behavior will be disabled soon. After that, a customer request to change the status of such a quote to `ACCEPTED`, `DECLINED`, or `IN_PROGRESS` fails with the `400` status code and the `QUOTE_NOT_OPEN_FOR_CUSTOMER` error code.
{% endhint %}

To add a message, send a request to the [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) endpoint with the `ADD` operation on the `/message` path.

The following table compares the operations that store a message or a comment:

| Operation | Path | Effect | Available to |
| --------- | ---- | ------ | ------------ |
| `ADD` | `/message` | Adds a message to the quote history and overwrites nothing. | Customers and employees |
| `REPLACE` | `/comment` | Overwrites the employee comment of the quote. | Employees |
| `REPLACE` | `/customerComment` | Overwrites the customer comment of the quote. | Customers and employees |
| `REPLACE` | `/status` | Changes the status and overwrites its comment and reason. | Customers for a quote in the `OPEN` status (deprecated for a quote in the `IN_PROGRESS` status, see the warning above) and employees |

{% hint style="warning" %}
One of the following scopes is required:

* `quote.quote_manage_own` for customers
* `quote.quote_manage` for employees
{% endhint %}

In this example, a customer asks about the delivery date. The message cannot be blank and cannot be longer than 500 characters. Send the `ADD` operation on the `/message` path as the only operation of the request.

```bash
curl -i -X PATCH \
  'https://api.emporix.io/quote/{tenant}/quotes/{quoteId}' \
  -H 'Authorization: Bearer {{CUSTOMER_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '[
    {
      "op": "ADD",
      "path": "/message",
      "value": {
        "value": "Could you deliver the order before Friday?"
      }
    }
  ]'
```

The quote status and the content of the quote stay the same. Only the `metadata.version` and `metadata.modifiedAt` properties are updated. The message is added to the quote history as an entry with the `ADD` operation and the `/comment` path, and its text is in `newValue.employeeComment`. To get the message, send a request to the [Retrieving quote history](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-history#get-quote-tenant-quotes-quoteid-history) endpoint. The `quote.updated` event is also published.

The other party receives an email notification: the employee assigned to the quote when a customer adds a message, and the customer when an employee adds a message. Without an assigned employee, no notification is sent.

The request fails with the `400` status code when the quote is not in the `IN_PROGRESS` status, when the message is blank or longer than 500 characters, or when the request contains another operation. A customer who is not the customer of the quote, and is not an approver permitted by the approval service, gets the `403` status code. When the customer token is linked to a different company than the quote, the request fails with the `404` status code. A quote without a company is not restricted this way.

After the deprecated status change is disabled, a customer request that changes the status of a quote in the `IN_PROGRESS` status with the `REPLACE` operation on the `/status` path returns the following response:

```json
{
  "code": 400,
  "status": "Bad Request",
  "errorCode": "QUOTE_NOT_OPEN_FOR_CUSTOMER",
  "message": "The quote in status 'IN_PROGRESS' waits for the merchant, the customer cannot change its status. Add a message instead."
}
```

The email notifications use their own templates, and you can turn each email off for your tenant. If your tenant uses its own Mailjet account, prepare the templates in Mailjet and add their template IDs to the `emailTemplates` configuration in the Configuration Service.

{% hint style="info" %}
For the template names, the variables, and the setup, see [Quote emails](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/integrations/communication-integration/mailjet#quote-emails).
{% endhint %}

## External prices and products support

External pricing allows you to supply your own price data directly in quote items, instead of relying on predefined internal price lists in the Emporix system.\
This is useful when pricing is managed by an external system (for example, ERP) and you want to inject those values into quotes.

By default, all products and prices in Emporix are **internal**, they reference the entities that are stored in Emporix catalog and price lists.\
However, Quote Service supports **external prices** and **external products** as well, giving you full control over the pricing data you send.

Each price object includes a `type` field that defines whether the object is an internal one, or from an external source.

* `INTERNAL` - Default behavior, the system looks up for price information using `priceId`.
* `EXTERNAL` - Allows you to provide your own price details directly in the quote request.

When using `EXTERNAL` pricing, you can send complete price details (for example, `unitPrice`, `totalNetValue`, and `tax`) without storing them in Emporix.

To use external prices, either the `quote.quote_manage_external_prices` scope or the `cart.cart_manage_external_prices` scope is necessary. Without one of them, quote creation or updates containing external price data are rejected with the `403` status code. The scope is also required to replace or remove a stored external price.

Example of an item in a quote request using an external price, where:

* The product is internal - from your Emporix catalog.
* The price is external - supplied directly in the request.
* No `priceId` is required, because you are providing all the necessary price details.

```json
{
  "product": {
    "type": "INTERNAL",
    "productId": "12345"
  },
  "price": {
    "type": "EXTERNAL",
    "unitPrice": 50.00,
    "totalNetValue": 100.00,
    "tax": {
      "taxClass": "STANDARD",
      "taxRate": 20
    }
  },
  "quantity": {
    "quantity": 2,
    "unitCode": "piece"
  }
}
```

Example of an item in a quote request using an external product and price, where both the product and price are external.

```json
{
  "product": {
    "type": "EXTERNAL",
    "name": {
      "en": "Custom Demo Service"
    },
    "media": [
      {
        "id": "img001",
        "contentType": "image/png",
        "url": "https://example.com/demo.png"
      }
    ]
  },
  "price": {
    "type": "EXTERNAL",
    "unitPrice": 420.00,
    "totalNetValue": 420.00,
    "tax": {
      "taxClass": "STANDARD",
      "taxRate": 20
    }
  },
  "quantity": {
    "quantity": 1,
    "unitCode": "piece"
  }
}
```

### Items without a price

You can add an item to a quote without a price. In the response, such an item has the `MISSING` price status and no `price` object, and the quote has `incompletePricing` set to `true`. The total values of the quote include only the items with a price.

To add a price to such an item, send a `replace` operation on the `/items/{itemId}` path of the [Partially updating a quote](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-management#patch-quote-tenant-quotes-quoteid) endpoint with a price, for example of the `EXTERNAL` type. Use the same operation to change the tax class of an item.

To change only the net value of an existing price of any type, use the `/items/{itemId}/price` path. It changes `price.totalNetValue` and keeps the price ID, list price, tax class, and type. For an item without a price, this path fails with the `400` status code.

The quote cannot be `OPEN` or `ACCEPTED` while it has an item without a price, as described in [Quote completeness](quote.md#quote-completeness).

### Quote completeness

A quote must be complete before its status can change to `OPEN` or `ACCEPTED`. A change that would leave an `OPEN` quote incomplete is also rejected. In both cases, the request fails with the `400` status code and one of the following error codes in the `errorCode` field:

| Error code | Cause |
| ---------- | ----- |
| `QUOTE_ITEMS_WITHOUT_PRICE` | An item has no price. |
| `QUOTE_ADDRESS_MISSING` | The quote has no billing or shipping address. |
| `QUOTE_ITEMS_WITHOUT_TAX_CLASS` | An item with an external price or product has no tax class. |

You cannot remove an address by sending an empty or `null` value for `/billingAddressId` or `/shippingAddressId`. Such a request fails with the `400` status code and without an `errorCode`.

### Support for mixins and metadata

Mixins and metadata can be added to:

* Quote level itself
* Quote items
* Products within quote items

PATCH operations support adding, replacing, and removing mixin values at all these levels.

## Quote pdf generation

To generate a quote pdf, send a request to the [Creating a quote PDF](https://developer.emporix.io/api-documentation/api-guides/quotes/quote/api-reference/quote-pdf) endpoint. The request does not require any body, you only need a tenant name and quote ID.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/quote/{tenant}/quotes/{quoteId}/pdf' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: */*'
```
 
