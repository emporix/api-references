---
seo:
  title: Customer Service events
  description: Webhooks, customer events
icon: webhook
description: Webhook events related to the creation, update and deletion of a customer, customer sign-up, sending a request to reset a customer's password and resending an account activation link to a customer.
---

# Events - Customer

## Available events

<table><thead><tr><th>Event type</th><th>Event schema</th></tr></thead><tbody><tr><td>customer.created</td><td><pre class="language-json"><code class="lang-json">{
  "customerNumber": "String",
  "id": "String",
  "title": "String",
  "firstName": "String",
  "lastName": "String",
  "middleName": "String",
  "company": "String",
  "preferredSite": "String",
  "preferredCurrency": "String",
  "preferredLanguage": "String",
  "accounts": ["String"],
  "contactPhone": "String",
  "contactEmail": "String",
  "active": "Boolean",
  "onHold": "Boolean",
  "b2b": {
    "companyRegistrationId": "String"
  },
  "type": "String",
  "restriction": "String",
  "siteCode": "String",
  "metadata": "Object",
  "mixins": "Map",
  "tenant": "String"
}
</code></pre></td></tr><tr><td>customer.updated</td><td><pre class="language-json"><code class="lang-json">{
  "updatedBy": "String",
  "customerNumber": "String",
  "id": "String",
  "title": "String",
  "firstName": "String",
  "lastName": "String",
  "middleName": "String",
  "company": "String",
  "preferredSite": "String",
  "preferredCurrency": "String",
  "preferredLanguage": "String",
  "accounts": ["String"],
  "contactPhone": "String",
  "contactEmail": "String",
  "active": "Boolean",
  "onHold": "Boolean",
  "b2b": {
    "companyRegistrationId": "String"
  },
  "type": "String",
  "restriction": "String",
  "siteCode": "String",
  "defaultAddress": "Object",
  "addresses": ["Object"],
  "metadata": "Object",
  "mixins": "Map",
  "tenant": "String"
}
</code></pre></td></tr><tr><td>customer.deleted</td><td><pre class="language-json"><code class="lang-json">{
  "customerNumber": "String",
  "email": "String",
  "triggeredBy": "String",
  "tenant": "String"
}
</code></pre></td></tr><tr><td>customer.password-reset</td><td><pre class="language-json"><code class="lang-json">{
  "email": "String",
  "token": "String",
  "site": "String"
}
</code></pre></td></tr><tr><td>customer.refresh-token</td><td><pre class="language-json"><code class="lang-json">{
  "email": "String",
  "tenant": "String"
}
</code></pre></td></tr><tr><td>customer.opt-in</td><td><pre class="language-json"><code class="lang-json">{
  "customerNumber": "String",
  "activateAccountUrl": "String",
  "token": "String"
}
</code></pre></td></tr><tr><td>customer.logged.in</td><td><pre class="language-json"><code class="lang-json">{
  "tenant": "String",
  "sessionId": "String",
  "customerId": "String"
}
</code></pre></td></tr><tr><td>customer.email-change</td><td><pre class="language-json"><code class="lang-json">{
  "tenant": "String",
  "customerId": "String",
  "token": "String",
  "email": "String",
  "newEmail": "String"
}
</code></pre></td></tr><tr><td>customer.email-change-request</td><td><pre class="language-json"><code class="lang-json">{
  "tenant": "String",
  "customerId": "String",
  "token": "String",
  "email": "String",
  "newEmail": "String"
}
</code></pre></td></tr><tr><td>customer.sign-up</td><td><pre class="language-json"><code class="lang-json">{
  "tenant": "String",
  "email": "String",
  "providerId": "String",
  "providerAccountId": "String",
  "customerNumber": "String",
  "createdBySeller": "Boolean",
  "createdBy": "String",
  "siteCode": "String"
}
</code></pre></td></tr></tbody></table>

## Site-scoped customers

When the tenant's `customerAccountScope` is `SITE`, each new customer gets an owning site. For more information, see [Customer account scope](../configuration/configuration-service/configuration-service-tutorial.md#customer-account-scope). The following event fields depend on the owning site:

* `siteCode` – the owning site of the customer. The `customer.created`, `customer.updated`, and `customer.sign-up` events contain it. The value is `null` for a customer without an owning site. The `customer.deleted` event does not report the owning site.
* `activateAccountUrl` – the account activation link in the `customer.opt-in` event. For a customer with an owning site, the link uses the `redirectUrl` of the `customerOptIn.{siteCode}` configuration when it exists, and of `customerOptIn` otherwise.

In every tenant, the `customer.sign-up` event sent when a customer confirms the account through double opt-in includes `email` and `siteCode`, and has `createdBySeller` set to `false`.
 
