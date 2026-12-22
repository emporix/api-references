---
seo:
  title: Delivery and Shipping Service Tutorials
  description: >-
    delivery, deliveries, shipping, delivery time, delivery times, delivery
    zone, delivery zones, delivery method, delivery methods
toc:
  enable: true
tocMaxDepth: 2
editPage:
  disable: true
label: Tutorials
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

# Delivery and Shipping Tutorial

{% hint style="warning" %}
Names and/or descriptions of shipping zones, methods, and groups are localized. When creating a new shipping zone, method, or group, you can specify its name and/or description in one or multiple languages.

Looking for more info on localization? Check out [Standard practices](../standard-practices/translations.md).
{% endhint %}

## How does Delivery Cycle work?

A Delivery Cycle defines the structured schedule and availability of delivery options within the shipping domain of the Emporix Commerce platform. It is a core concept that governs how delivery times and delivery slots are organized, managed, and exposed through APIs to facilitate precise control over shipping logistics.

* Delivery Times: Configurable time ranges (for example days of the week, business hours) during which deliveries are operationally feasible. These are scoped according to shipping zones or regions and form the upper-level availability constraints.
* Delivery Slots: Smaller time intervals nested within Delivery Times, representing granular windows customers can select for order fulfillment. Slots enable scheduling precision and enhance customer choice.
* Delivery Windows: Combinations of delivery times and slots filtered dynamically based on factors such as postal code, cart contents, and business rules – used on the cart to refine the shipping estimate.

{% hint style="success" %}
To see how Delivery Cycle Management works in practice, check the [Delivery Cycle Management](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/core-commerce/delivery-cycle-management) user guides.
{% endhint %}

## How to calculate shipping cost on the cart and at checkout

Shipping Service prices a shipment in two moments. On the cart, Cart Service requests an estimate: the cheapest matching fee, or the fee for a delivery slot. No shipping method is selected. At checkout, the storefront lists methods with `POST /quote`, the customer chooses a method and zone, and Checkout Service re-prices that choice as the amount that is charged.

Do not write `methodId`, `zoneId`, or a shipping amount to the cart. Send the selected method in the checkout request.

* Cart estimate – [How to calculate shipping cost at cart level](../checkout/cart/cart.md#how-to-calculate-shipping-cost-at-cart-level) in the [Cart Tutorial](../checkout/cart/cart.md)
* Checkout quote – [Trigger the checkout](../checkout/checkout/checkout.md#trigger-the-checkout) in the [Checkout Tutorial](../checkout/checkout/checkout.md)

## How to configure delivery and shipping settings

To allow customers to place orders, you need to configure delivery and shipping settings by following the process below.

### Prerequisite

Ensure that you have created at least one customer.


{% hint style="warning" %}
A customer account can be created by the employee themselves or from your Emporix tenant's side. For more information, check out the following endpoints in the Emporix API Reference:

* [Creating a new customer (customer-managed)](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-signup)
* [Creating a new customer (tenant-managed)](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-service/api-reference/account-and-profile#post-customer-tenant-customers)
{% endhint %}

{% stepper %}
{% step %}
##### Create a shipping zone

Shipping zones are countries that your business delivers products to. You can create a shipping zone by calling the [Creating a shipping zone](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/shipping-zones#post-shipping-tenant-site-zones) endpoint.

{% include "../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="shipping/api-reference/" %}
[api-reference](shipping/api-reference/)
{% endcontent-ref %}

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
##### Create a shipping group

You can set up shipping groups for customers and define different shipping methods and costs for these groups. To create a shipping group, you need to call the [Creating a shipping group](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/shipping-groups#post-shipping-tenant-site-groups) endpoint.

{% include "../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X POST \
  'https://api.emporix.io/shipping/{tenant}/{site}/groups' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Language: fr' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": "group1",
    "description": {
      "en": "This is the description for the group group1.",
      "de": "Dies ist die Beschreibung für die Gruppe group1."
    }
  }'
```
{% endstep %}

{% step %}
##### Assign customers to shipping groups

By adding customers to shipping groups, you can offer them different shipping methods and costs. Assign customers to shipping groups by calling the [Creating a customer-group relation](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/customer-group-relations#post-shipping-tenant-site-cgrelations) endpoint.

{% include "../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="shipping/api-reference/" %}
[api-reference](shipping/api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/shipping/{tenant}/{site}/cgrelations' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "customerId": "C001",
    "groupId": "group1"
  }'
```
{% endstep %}

{% step %}
##### Add shipping methods and define fees

Add shipping methods and configure shipping fees by calling the [Creating a shipping method](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/shipping-methods#post-shipping-tenant-site-zones-zoneid-methods) endpoint.

{% include "../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="shipping/api-reference/" %}
[api-reference](shipping/api-reference/)
{% endcontent-ref %}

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
##### Add delivery times

Delivery times specify days of the week and hours of the day on which orders can be delivered. They are defined for particular shipping zones.

Add delivery times by calling the [Creating a delivery time](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/delivery-times-management#post-shipping-tenant-delivery-times) endpoint.

{% include "../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="shipping/api-reference/" %}
[api-reference](shipping/api-reference/)
{% endcontent-ref %}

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
##### Add delivery slots

Delivery slots specify periods during the day, when the delivery can take place. You can create multiple slots for every day.

Add delivery time slots by calling the [Creating a delivery time slot](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/delivery-times-slots-management#post-shipping-tenant-delivery-times-deliverytimeid-slots) endpoint.

{% include "../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="shipping/api-reference/" %}
[api-reference](shipping/api-reference/)
{% endcontent-ref %}

```bash
curl -i -X POST \
  'https://api.emporix.io/shipping/{tenant}/delivery-times/{deliveryTimeId}/slots?validateOverlap=true' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "shippingMethod": "method2",
    "deliveryTimeRange": {
      "timeFrom": "10:00",
      "timeTo": "12:00"
    },
    "cutOffTime": {
      "time": "2023-06-12T06:00:00.000Z",
      "cutOffDayShift": 1,
      "deliveryCycleName": "evening"
    },
    "capacity": 100
  }'
```
{% endstep %}
{% endstepper %}

{% content-ref url="shipping/api-reference/" %}
[api-reference](shipping/api-reference/)
{% endcontent-ref %}

## How to manage delivery and shipping information upon checkout

Delivery windows on the cart refine the shipping **estimate**. Method and zone belong in the checkout request.

* Put the destination and an optional `deliveryWindow` on the cart. Cart Service then uses [Calculating the shipping cost for a given slot](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/shipping-cost#post-shipping-tenant-site-quote-slot) (`POST /shipping/{tenant}/{site}/quote/slot`) when a window and slot are set, or [Calculating the minimum shipping cost](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/shipping-cost#post-shipping-tenant-site-quote-minimum) (`POST /shipping/{tenant}/{site}/quote/minimum`) otherwise.
* At checkout, the storefront lists methods with [Calculating the final shipping cost](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/shipping-cost#post-shipping-tenant-site-quote) (`POST /shipping/{tenant}/{site}/quote`), then sends the selected `methodId`, `zoneId`, `methodName`, and `amount` in the checkout request. Include `shippingTaxCode` when the quote returns it. Checkout Service re-prices that method and rejects a mismatched `amount`. See [Checkout Tutorial](../checkout/checkout/checkout.md).
* Do not write `methodId`, `zoneId`, or a shipping amount to the cart.

1. [Retrieve available delivery windows](shipping.md#retrieve-available-delivery-windows-for-a-particular-postal-code-and-cart)
2. [Add delivery information to the customer's cart](shipping.md#update-the-cart-with-delivery-information)
3. [List methods and trigger checkout](../checkout/checkout/checkout.md#trigger-the-checkout)

{% hint style="success" %}
**Before you start**

1. Ensure that you have already finished the [How to configure delivery and shipping settings](shipping.md#how-to-configure-delivery-and-shipping-settings) tutorial.
2. Ensure that you have created at least one customer.
3. Ensure that you have configured payment options. For more information on payments, check out [How to enable payment methods](../configuration/site-settings-service/site-settings.md#how-to-enable-payment-methods).
4. Ensure that the order settings are configured. For more information, check out the [Order Service API Reference](../orders/order/).
{% endhint %}

{% stepper %}
{% step %}
##### Retrieve available delivery windows for a particular postal code and cart

Shipping times for particular postal codes are automatically calculated based on the business' shipping configuration, for example shipping capacity, or cut-off time. Retrieve delivery windows by calling the [Retrieving delivery windows by cart](https://developer.emporix.io/api-documentation/api-guides/delivery-and-shipping/shipping-1/api-reference/delivery-windows#get-shipping-tenant-actualdeliverywindows-cartid) endpoint.

{% include "../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X GET \
  'https://api.emporix.io/shipping/{tenant}/actualDeliveryWindows/{cartId}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}'
```
{% endstep %}

{% step %}
##### Update the cart with delivery information

Add the destination and optional `deliveryWindow` to the cart by calling the [Updating a cart](https://developer.emporix.io/api-documentation/api-guides/checkout/cart/api-reference/carts#put-cart-tenant-carts-cartid) endpoint.

{% hint style="warning" %}
Do not write `methodId`, `zoneId`, or a shipping amount to the cart. Send the selected method and zone in the checkout request `shipping` object. See [Checkout Tutorial](../checkout/checkout/checkout.md).
{% endhint %}

{% include "../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X PUT \
  'https://api.emporix.io/cart/{tenant}/carts/{cartId}' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '{
    "customerId": "87413250",
    "currency": "EUR",
    "type": "shopping",
    "zipCode": "10115",
    "countryCode": "DE",
    "status": "OPEN",
    "deliveryWindow": {
      "id": "5b5572a61cf31a000f31eee4",
      "deliveryDate": "2023-06-06T12:00:00.000Z",
      "slotId": "5678-8756-3321-1234"
    },
    "channel": {
      "name": "storefront",
      "source": "https://your-storefront.com/"
    },
    "metadata": {
      "mixins": {
        "generalAttributes": "https://res.cloudinary.com/saas-ag/raw/upload/schemata/orderGeneralAttributesMixIn.v9.json",
        "deliveryTime": "https://res.cloudinary.com/saas-ag/raw/upload/schemata/deliveryTimeMixIn.v2.json"
      }
    },
    "mixins": {
      "deliveryTime": {
        "deliveryDate": "2021-06-08T12:00:00.000Z",
        "deliveryTimeId": "5f5a3da02d48b9000d39798c"
      }
    }
  }'
```
{% endstep %}
{% endstepper %}

{% content-ref url="shipping/api-reference/" %}
[api-reference](shipping/api-reference/)
{% endcontent-ref %}
 
