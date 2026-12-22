---
seo:
  title: Language Configuration Tutorials
  description: language, languages
icon: graduation-cap
layout:
  width: wide
---

# Language Tutorials

While the Emporix e-commerce system is designed in English, you can specify languages in which your business communicates with suppliers and customers. Languages are used when generating the following resources:

* Business reports
* Emails
* Invoices
* Packlists
* Picklists
* Shipping notes

### Supported languages

The Emporix e-commerce system supports a broad choice of languages, including regional language variants such as American English or Swiss German. By default, both your Emporix tenant and its main site have their language set to English.

{% hint style="warning" %}
Currently, the Emporix e-commerce system does not offer translation services.

To learn how to localize and translate your business's resources, check out the developer guides for particular services.
{% endhint %}

### Language configurations

Languages are configured both tenant-wide and independently for particular sites.

{% hint style="warning" %}
_What's the difference between a tenant's language configuration and a site's language configuration?_

Languages configured for a particular site need to be a subset of languages configured for the whole tenant. In other words, your tenant's language configuration must include all languages configured for all of the sites.
{% endhint %}

Language codes defined in language configurations must be compliant with the [IETF BCP-47 standard](https://en.wikipedia.org/wiki/IETF_language_tag).

Codes are checked for their format, not against a list of registered languages, so you can define the regional variants that your business needs, such as `en-NL` or `en-SG`. A code must start with a language code of 2 or 3 letters, optionally followed by region, script, or variant subtags of 2 to 8 letters or digits, each separated by a hyphen, for example `es-419` or `zh-Hant`. Extension and private-use subtags, such as `-u-` or `-x-`, are not supported. Codes are accepted in any letter case. We recommend an ISO 639 language code combined with an ISO 3166 country code, such as `en-NL`, written with the language in lowercase, the region in uppercase, and the script in title case. The Product Service, Brand Service, Label Service, and Site Settings Service match language codes ignoring letter case. For details, see [Translations](../../standard-practices/translations.md).

Your tenant's language configuration is stored under the `project_lang` key in the [Emporix API Configuration Service](./). Check out the following language configuration example:

```json
{
  "key": "project_lang",
  "value": "[{\"id\":\"en\",\"label\":\"English\",\"default\":false,\"required\":false},{\"id\":\"de\",\"label\":\"German\",\"default\":true,\"required\":true},{\"id\":\"fr\",\"label\":\"French\",\"default\":false,\"required\":false}]"
}
```

Site-specific language configuration is stored in the `defaultLanguage` and `languages` fields, inside the `Site` object.

```json

{
  "defaultLanguage": "de",
  "languages": [
    "de",
    "en",
    "fr-ca"
  ]
}
```

{% hint style="warning" %}
For more information on the `Site` object, check out the [_Site Settings Service guide_](../site-settings-service/).
{% endhint %}

### Managing language configurations through Emporix API

Check out the following tutorials to learn more about language configuration with Emporix API.

### How to check which languages are configured for your tenant

To retrieve your tenant's language configuration, send a request to the [Retrieving a configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/tenant-configurations#get-configuration-tenant-configurations-propertykey) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../configuration-service/api-reference/" %}
[api-reference](../configuration-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --url 'https://api.emporix.io/configuration/{tenant}/configurations/{propertyKey}' \
  --header 'Accept: */*'
```

### How to change your tenant language configuration

To change your tenant language configuration, send a request to the [Updating a configuration](https://developer.emporix.io/api-documentation/api-guides/configuration/configuration-service/api-reference/tenant-configurations#put-configuration-tenant-configurations-propertykey) endpoint with updated language information in the request body.

{% hint style="warning" %}
Language IDs in the request body must be compliant with the [IETF BCP-47 standard](https://en.wikipedia.org/wiki/IETF_language_tag).
{% endhint %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../configuration-service/api-reference/" %}
[api-reference](../configuration-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request PUT \
  --url 'https://api.emporix.io/configuration/{tenant}/configurations/project_lang' \
  --header 'Content-Type: application/json' \
  --data '{
    "key": "project_lang",
    "secured": false,
    "value": "[{\"id\":\"en\",\"label\":\"English\",\"default\":true,\"required\":true},{\"id\":\"de\",\"label\":\"German\",\"default\":false,\"required\":false},{\"id\":\"fr-ca\",\"label\":\"French (Canada)\",\"default\":false,\"required\":false}]",
    "version": 1
  }'
```

### How to check which languages are configured for a particular site

To retrieve a particular site's language configuration, send a request to the [Retrieving a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#get-site-tenant-sites-sitecode) endpoint. The language configuration will be returned in the `defaultLanguage` and `languages` fields in the response body.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../site-settings-service/api-reference/" %}
[api-reference](../site-settings-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --url 'https://api.emporix.io/site/{tenant}/sites/{siteCode}' \
  --header 'Accept: */*'
```

### How to change a particular site's language configuration

To change a particular site's language configuration, call the [Partially updating a site](https://developer.emporix.io/api-documentation/api-guides/configuration/site-settings-service/api-reference/site-settings#patch-site-tenant-sites-sitecode) endpoint with language configuration of your choice in the request body.

{% hint style="warning" %}
Language codes must be compliant with the [IETF BCP-47 standard](https://en.wikipedia.org/wiki/IETF_language_tag).
{% endhint %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../site-settings-service/api-reference/" %}
[api-reference](../site-settings-service/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/site/{tenant}/sites/{siteCode}' \
  --header 'Content-Type: application/json' \
  --data '{
    "defaultLanguage": "fr-ca",
    "languages": [
      "en",
      "fr-ca"
    ]
  }'
```
 
