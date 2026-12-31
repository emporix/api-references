---
seo:
  title: Site Settings Service Tutorials
  description: site settings, site, sites
icon: graduation-cap
layout:
  width: wide
---

# Site Settings Tutorial

## How to create a new site

To create a new site, you need to send a request to the [Creating a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#post-site-tenant-sites) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../site-settings-service/api-reference/" %}
[api-reference](../site-settings-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/site/{tenant}/sites' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "code": "example",
    "name": "ExampleName",
    "active": false,
    "default": false,
    "defaultLanguage": "en",
    "languages": [
      "en"
    ],
    "currency": "GBP",
    "homeBase": {
      "address": {
        "country": "GB",
        "zipCode": "12345"
      },
      "timezone": "Europe/London"
    },
    "shipToCountries": [
      "GB"
    ],
    "mixins": {},
    "metadata": {}
  }'
```

## How to set a list of countries to which a site ships products

Countries that a site ships products to are stored as [ISO 3166-1 alpha-2 codes](https://www.iso.org/obp/ui/#iso:pub:PUB500001:en) in the `shipToCountries` list.

To update the `shipToCountries` list, you need to send a request to the [Partially updating a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#patch-site-tenant-sites-sitecode) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../site-settings-service/api-reference/" %}
[api-reference](../site-settings-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/site/{tenant}/sites/{siteCode}' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "shipToCountries": [
      "AT",
      "CH",
      "DE"
    ]
  }'
```

## How to enable payment methods

A payment method is a payment mode that you configure in the Payment Gateway Service. Payment modes belong to the tenant. To offer a payment mode on a particular site, add it to the `payment` list in the settings of that site.

{% hint style="info" %}
You can also enable payment methods in the Management Dashboard. Go to **Settings** > **Site Settings**, open the site, and select the modes in **Payment Methods**. See the [Sites](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/management-dashboard/settings/sites) guide.
{% endhint %}

{% hint style="warning" %}
The `paymentSettings`, `paymentSettingsB2B`, and `paymentSettingsB2C` flags in the `orderProcessSettings` mixin, such as `paymentByInvoice`, do not enable or disable payment methods. If your site still has these flags, use the `payment` list instead.
{% endhint %}

### Before you start

Make sure that your access token has the following scopes:

* `payment-gateway.paymentmodes_read` to retrieve payment modes
* `payment-gateway.paymentmodes_manage` to create payment modes
* `site.site_manage` to update the site

### Get the payment mode

Check which payment modes your tenant already has by sending a request to the [Retrieving a list of payment modes](https://developer.emporix.io/api-documentation/api-guides/checkout/payment-gateway/api-reference/payment-mode#get-payment-gateway-tenant-paymentmodes-config) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../checkout/payment-gateway/api-reference/" %}
[api-reference](../../checkout/payment-gateway/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --url 'https://api.emporix.io/payment-gateway/{tenant}/paymentmodes/config' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

If the payment mode doesn't exist yet, create it by sending a request to the [Creating a single payment mode entity](https://developer.emporix.io/api-documentation/api-guides/checkout/payment-gateway/api-reference/payment-mode#post-payment-gateway-tenant-paymentmodes-config) endpoint. The following example creates an invoice payment mode, which doesn't need any provider credentials.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/payment-gateway/{tenant}/paymentmodes/config' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "code": "invoice",
    "active": true,
    "provider": "INVOICE",
    "configuration": {}
  }'
```

Copy the `id`, `code`, and `provider` of the payment mode. You need them to add the mode to the site.

{% hint style="info" %}
To configure payment modes that use an external payment provider, see the [Payment Systems](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/extensibility-and-integrations/payments) guides.
{% endhint %}

### Check the current payment methods of the site

Retrieve the site with the `expand=payment:all` query parameter by sending a request to the [Retrieving a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#get-site-tenant-sites-sitecode) endpoint. Without the parameter, the response contains only the active entries of the `payment` list.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../site-settings-service/api-reference/" %}
[api-reference](../site-settings-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --url 'https://api.emporix.io/site/{tenant}/sites/{siteCode}?expand=payment:all' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: application/json'
```

### Add the payment mode to the site

Update the `payment` list by sending a request to the [Partially updating a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#patch-site-tenant-sites-sitecode) endpoint.

{% hint style="warning" %}
The list that you send replaces the whole `payment` list of the site. Include all the entries that you want to keep, exactly as you retrieved them in the previous step, together with the new one.
{% endhint %}

Fill in each entry with the values of the payment mode:

| Site `payment` entry | Value |
| --- | --- |
| `id` | The `id` of the payment mode. Required. |
| `name` | The `code` of the payment mode, for example `invoice`. |
| `serviceType` | The `provider` of the payment mode, for example `INVOICE`. Required. |
| `serviceUrl` | An empty string. Required. |
| `active` | `true` to offer the payment method on the site, `false` to keep it on the list without offering it. The default value is `true`. |

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../site-settings-service/api-reference/" %}
[api-reference](../site-settings-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/site/{tenant}/sites/{siteCode}' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "payment": [
      {
        "id": "92d77b2b-9385-43ad-a859-55176fbcbd36",
        "name": "credit_card",
        "serviceType": "SPREEDLY",
        "serviceUrl": "",
        "active": true
      },
      {
        "id": "46a76ccc-4a20-471e-9219-e92bba8067e9",
        "name": "invoice",
        "serviceType": "INVOICE",
        "serviceUrl": "",
        "active": true
      }
    ]
  }'
```

To stop offering a payment method on the site, set `active` to `false` in its entry or remove the entry from the list.

### Display the payment methods on the storefront

In your storefront, show only the payment modes that are returned by both of these requests:

* [Retrieving all the payment modes](https://developer.emporix.io/api-documentation/api-guides/checkout/payment-gateway/api-reference/payment-mode-frontend#get-payment-gateway-tenant-paymentmodes-frontend) returns the active payment modes of the tenant.
* [Retrieving a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#get-site-tenant-sites-sitecode) returns the active `payment` entries of the site.

Match the two lists by `id`.

{% hint style="warning" %}
Checkout Service doesn't check the `payment` list of the site. If your storefront doesn't filter the payment modes, customers can pay with any active payment mode of the tenant.
{% endhint %}

## How to add custom attributes to a site

Custom site attributes are stored in a site's `mixins`.

{% hint style="warning" %}
To learn more about mixins in the Emporix Commerce Engine, check out the [Standard Practices in the Emporix API](../../standard-practices/mixins.md).
{% endhint %}

### Define a JSON schema

To be able to apply mixins to your site's settings, you first need to define your custom attributes in the form of a JSON schema.

```json
{
  "name": "customerSettings",
  "description": "Mixin schema for site-specific customer settings.",
  "properties": {
    "regExSettings": {
      "type": "object",
      "description": "Regular expressions for input validation.",
      "properties": {
        "bic": {
          "type": "string"
        },
        "mail": {
          "type": "string"
        },
        "accountOwner": {
          "type": "string"
        },
        "phone": {
          "type": "string"
        },
        "password": {
          "type": "string"
        }
      }
    }
  },
  "type": "object",
  "$schema": "http://json-schema.org/draft-04/schema#"
}
```

Next, upload your schema to a hosting service and save its URL.

### Apply custom attributes to a site

Once your schema is ready, send a request to the [Creating a site mixin](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/mixins#post-site-tenant-sites-sitecode-mixins) endpoint with the site's custom attributes in the request body. The request body can contain only one mixin. To add more mixins, send a separate request for each of them.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../site-settings-service/api-reference/" %}
[api-reference](../site-settings-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/site/{tenant}/sites/{siteCode}/mixins' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
  "customerSettings": {
    "regExSettings": {
      "mail": "^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\\.[a-zA-Z0-9-.]+$",
      "phone": "^[0-9\\+][0-9]{7,}$",
      "password": ".{6,}",
      "bic": "^((.{8})|(.{11}))$",
      "accountOwner": "^[a-zA-Z0-9'\'':?,()\\-. +/ÄäÜüÖöß&]{0,70}$"
    },
    "metadata": {
      "schema": "{schemaURL}"
    }
  }
}'
```

### Add or modify mixins when updating a site

You can also add or modify mixins when partially updating a site by sending a request to the [Partially updating a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#patch-site-tenant-sites-sitecode) endpoint. This approach allows you to update both the mixin schema reference in `metadata.mixins` and the mixin data in `mixins` in a single request.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../site-settings-service/api-reference/" %}
[api-reference](../site-settings-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/site/{tenant}/sites/{siteCode}' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "metadata": {
      "mixins": {
        "exampleMixin": "https://res.cloudinary.com/saas-ag/raw/upload/v1764338354/emporix-docs/test3_v1.json"
      }
    },
    "mixins": {
      "exampleMixin": {
        "field3": "value3"
      }
    }
  }'
```
 
