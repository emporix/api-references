---
layout:
  width: wide
icon: square-binary
description: Implement token exchange as a way to authenticate your customers on the storefront.
---

# SSO with Token Exchange

The **Token Exchange** flow extends the existing Single Sign-On (SSO) solution to allow an alternative way to authenticate your end-customers. The standard SSO implementation (authorization code flow) offered at Emporix allows you to cover the whole authentication flow from start to end using your preferred identity provider in the middle, while Emporix manages the entire authentication code exchange.
However, at enterprises with complex enterprise ecosystems, where businesses need to use their own identity tokens across multiple platforms, it is crucial to maintain full ownership of the initial authentication process. In such a case, token exchange is a solution that allows you to unify Emporix authentication within your existing system network.

## Token exchange approach

{% hint style="success" %}
The flow adheres to the [OAuth 2.0 Token Exchange RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html) pattern. 
{% endhint %}

In the token exchange approach, the client maintains full ownership and control over the SSO flow with the OpenID Provider. This means the client application or system handles the entire authentication sequence, including redirecting users to the identity provider and managing the authentication callback.

The client authenticates the user directly with the OpenID Provider and obtains an access token within its own system infrastructure. This token is issued by the external identity provider and represents a successful authentication event in the client's domain.

Once the client has obtained the externally issued access token, it initiates the token exchange process by calling the Emporix Token Exchange endpoint. The client passes the externally issued token as part of the exchange request, along with any required metadata or context information.

Emporix receives the external token and performs validation against the configured OpenID Provider to verify its authenticity and validity. Upon successful validation, Emporix exchanges the external token for an Emporix-specific OAuth access token, which the client can then use to authenticate all subsequent API requests to Emporix services.


## Example token exchange flow

{% stepper %}
{% step %}
##### External authentication
Authenticate a customer within your external authentication solution through the usual customer login process. Extract the access token which results from this process. 
{% endstep %}

{% step %}
##### Exchange of the authentication code for the authentication token
Call the Emporix Token Exchange endpoint using the `POST https://api.emporix.io/customer/{tenant}/exchangeauthtoken`, which takes care of changing the external access token into the Emporix authentication `access_token`. Provide the following parameters:

* `subjectAccessToken` - The token received from the external IDP.
* `config` - The relevant configuration key; typically it corresponds to the site configuration (for example `Site_DE`).
* `siteCode` - The site of the customer account when the tenant's `customerAccountScope` is `SITE`. Required when the selected configuration entry has no `site_code`, for example an entry that serves several sites. Otherwise, omit it. For more information, see [Site-scoped customer accounts](#site-scoped-customer-accounts).

{% endstep %}

{% step %}
##### Token validation
Emporix runs validation of the received token to authenticate a customer and allow store's frontend access. There are two validation modes possible, depending on what you provide: online verification or offline verification methods.

{% hint style="info" %}
Find out more about the token validation in the [Token validation](#token-validation) section.
{% endhint %}
{% endstep %} 

{% step %}
##### Token issuance
If the token is proved valid, Emporix generates and returns an Emporix-specific access token, refresh token and Saas token, which are passed to the store's frontend and can be further used.

The response returns JSON object containing `access_token`, `refresh_token`, `saas_token`, `expires_in`, and `scope`.
{% endstep %}
{% endstepper %}

**Token exchange authentication**

```mermaid
---
config:
  layout: fixed
  theme: base
  themeVariables:
    primaryColor: '#DDE6EE'
    primaryBorderColor: '#4C5359'
    actorBkg: '#DDE6EE'
    actorBorder: '#4C5359'
    actorLineColor: '#4C5359'
    signalColor: '#E86C07'
    signalTextColor: '#7B8B99'
    background: transparent 
---
sequenceDiagram
    participant BFF as Frontend / BFF
    participant AuthSvc as Emporix Authentication Service
    participant ConfigSvc as Configuration Service
    participant IdP as External OpenID Provider
    participant CustSvc as Emporix Customer Service

    BFF->>AuthSvc: POST /customer/{tenant}/exchangeauthtoken

    AuthSvc->>ConfigSvc: Fetch token exchange configuration
    ConfigSvc-->>AuthSvc: Token exchange config (issuer, audience, introspection endpoint)

    AuthSvc->>IdP: POST /introspect<br/>Authorization: Basic (clientId:secret)<br/>token=subjectAccessToken
    IdP-->>AuthSvc: Introspection response (active=true + claims fidelity)

    alt Token inactive or invalid
        AuthSvc-->>BFF: 401 Unauthorized
    else Token valid
        AuthSvc->>AuthSvc: Validate issuer (iss)
        AuthSvc->>AuthSvc: Validate audience (aud)
        AuthSvc->>AuthSvc: Validate expiration (exp)
        AuthSvc->>AuthSvc: Validate authorized client (client_id)

        AuthSvc->>CustSvc: resolve or create customer
        CustSvc-->>AuthSvc: Customer identifier

        AuthSvc->>AuthSvc: Generate Emporix access token
        AuthSvc-->>BFF: Emporix access token
    end
```

<!-- <figure><img src="../../.gitbook/assets/tokenexchange.svg" alt="Token exchange authentication"><figcaption>Token exchange authentication</figcaption></figure> -->

## Token validation

Token validation happens after the customer's information is passed to Emporix on the token exchange endpoint. The Emporix Authentication Service fetches the token exchange configuration from the Configuration Service and, based on the `config` in the request, chooses the relevant configuration for validation. 

Emporix verifies the token using one of two methods:

* Online verification - Uses the token introspection results.
* Offline verification - Uses JWKS (JSON Web Key Sets) if introspection is not possible.

**The validation checks:**

* Token must be active (`active: true`).
* `iss` - The token **Issuer** must match configuration.
* `aud` - The token **Audience** must match configuration.
* `azp` - The **Authorized Party** must match the `config.token_client_id`.

### Online verification

Based on the selected configuration entry (the default one when the request has no `config` parameter), the Authentication Service runs the token introspection to receive the token details. **Online verification** uses the token introspection results.

{% hint style="success" %}
Online verification is the recommended approach because it ensures the highest security level as it actively checks if a token has been explicitly invalidated before its expiration time.
{% endhint %}

### Offline verification

If your setup cannot expose an introspection endpoint (for example, where there is VPN proxy), you can use **offline verification**. Emporix then verifies the signature and the expiration time of the token with the public signing keys of your identity provider. The external access token must be a signed JSON Web Token (JWT). Opaque access tokens require online verification.

The following options are available to provide the signing keys:

* `jwks_uri` – The address where your identity provider publishes its current keys. The address must be publicly available, so that Emporix can load the keys. For offline verification, this is the recommended option, because a key rotation at the identity provider does not require a configuration change.
* `jwks` – A static JSON Web Key Set object stored in your configuration. Use this option when the address of the keys is not publicly available. The object contains an array of keys. Each key typically includes attributes like the key ID (`kid`), key type (`kty`), algorithm (`alg`), and certificate chain (`x5c`). After each key rotation, the object must be updated. Otherwise, tokens signed with a new key are rejected.

Emporix caches the keys from `jwks_uri` for about 5 minutes. A token signed with a new key can be rejected until the cache expires.

Emporix reads the customer data from the claims of the token. When customers are identified by `EMAIL`, the token must contain the `email` claim.

{% hint style="info" %}
To learn how customers are identified, see [Customer autoprovisioning and identification](#customer-autoprovisioning-and-identification).
{% endhint %}

{% hint style="warning" %}
Offline verification does not check whether a token has been revoked. A revoked token is accepted until it expires.
{% endhint %}

## Configuration

To configure whether Emporix uses online or offline token verification, you need to adjust your tenant's `tokenExchange` configuration object. 

{% hint style="info" %}
The selected configuration entry decides which validation method is used:

1. If the entry contains `jwks_uri`, offline verification runs with the keys from that address.
2. If the entry contains `jwks` and no `jwks_uri`, offline verification runs with the static keys.
3. If the entry contains neither, online verification runs through the token introspection.

When verification with `jwks_uri` fails, Emporix does not try another method.
{% endhint %}

The configuration is stored at the tenant level under the `tokenExchange` document. You can define a default configuration, as well as site-specific overrides (such as `Site_DE` or `Site_PL`).

{% hint style="success" %}
If you want to use the token exchange flow within your authentication process, contact our [Emporix Support Team](mailto:support@emporix.com) and provide the following data required for configuration of proper token verification on Emporix end. Choose either online or offline verification method. 
{% endhint %}

{% tabs %}
{% tab title="Online verification" %}

Provide the following information to use **online verification**:

* `domain` - The base URL of your identity provider.
* `token_introspect_endpoint` - The path to the introspection endpoint.
* `client_id` - The credentials for a client that has the appropriate rights to perform token introspection. For example, `my-backend-service`.
* `client_secret` - The credentials for a client that has the appropriate rights to perform token introspection.
* `token_client_id` - Optional. Used to validate the `azp` (Authorized Party) claim. It recognizes if the token has been issued for the specific client, especially when a token has multiple potential recipients. For example, `my-backend-service`.
* `audience` - Optional. Used to validate the `aud` claim. It recognizes the dedicated recipient of the token, such as a system, API or a service that accepts the token. For example, `https://your-api-url.some-domain.io`, `product-service`, `commerce-system`. It secures the token authorized usage.
* `issuer` - Optional. Used to validate the `iss` claim. It represents the authentication server that issued the token. 
* `storefront_client_id` - Optional. Your storefront Client ID credential, can be checked in the [Developer Portal](https://app.gitbook.com/s/6GTRpjfleJymwcc6AX3v/getting-started/developer-portal/manage-apikeys).
* `storefront_client_secret` - Optional. Your storefront Client Secret credential, can be checked in the [Developer Portal](https://app.gitbook.com/s/6GTRpjfleJymwcc6AX3v/getting-started/developer-portal/manage-apikeys).

{% hint style="warning" %}
The `token_client_id`, `audience`, and `issuer` fields are optional but recommended. When provided, Emporix validates their conformity; if not, the validation for these fields is skipped. For security reasons, Emporix recommends to always provide these parameters.
{% endhint %}

{% endtab %}

{% tab title="Offline verification" %}

Provide the following information to use **offline verification**:

* `token_client_id` - Optional. Used to validate the `azp` (Authorized Party) claim. It recognizes if the token has been issued for the specific client, especially when a token has multiple potential recipients. For example, `my-backend-service`.
* `audience` - Required with `jwks_uri`, optional with `jwks`. With `jwks_uri`, provide a single value as a string. Used to validate the `aud` claim. It recognizes the dedicated recipient of the token, such as a system, API or a service that accepts the token. For example, `https://your-api-url.some-domain.io`, `product-service`, `commerce-system`. It secures the token authorized usage.
* `issuer` - Required with `jwks_uri`, optional with `jwks`. Used to validate the `iss` claim. It represents the authentication server that issued the token.
* `jwks_uri` - The HTTPS address of the identity provider's JSON Web Key Set. Provide either `jwks_uri` or `jwks`.
* `jwks` - The object with the array of necessary keys. Provide it only if you cannot use `jwks_uri`.
* `storefront_client_id` - Your storefront Client ID credential, can be checked in the [Developer Portal](https://app.gitbook.com/s/6GTRpjfleJymwcc6AX3v/getting-started/developer-portal/manage-apikeys). Emporix uses it to issue and refresh the customer token.
* `storefront_client_secret` - Your storefront Client Secret credential, can be checked in the [Developer Portal](https://app.gitbook.com/s/6GTRpjfleJymwcc6AX3v/getting-started/developer-portal/manage-apikeys). Emporix uses it to issue and refresh the customer token.

{% hint style="warning" %}
With `jwks_uri`, a configuration entry without `issuer` or `audience` is invalid, and the token exchange request returns `400`. With `jwks`, Emporix skips the validation of `issuer` and `audience` when they are not provided. The validation of `token_client_id` is skipped for both options when the field is not provided. For security reasons, Emporix recommends always providing all three fields.
{% endhint %}

The tokens must be signed with one of the following algorithms: `RS256`, `RS384`, `RS512`, `PS256`, `PS384`, or `PS512`.

{% endtab %}
{% endtabs %}

### Example: Microsoft Entra ID

The following fields of a `tokenExchange` configuration entry set up offline verification of access tokens from Microsoft Entra ID. The storefront credentials are not shown:

```json
{
  "jwks_uri": "https://login.microsoftonline.com/{tenant_id}/discovery/v2.0/keys",
  "issuer": "https://login.microsoftonline.com/{tenant_id}/v2.0",
  "audience": "{api_client_id}",
  "token_client_id": "{requesting_app_client_id}"
}
```

Replace the placeholders with the following values:

* `{tenant_id}` – The ID of your Microsoft Entra tenant.
* `{api_client_id}` – The client ID of the app registration that the token is issued for. In v2.0 tokens, the `aud` claim always contains this ID.
* `{requesting_app_client_id}` – The client ID of the application that requests the token. The `azp` claim contains this ID.

The access token must meet the following requirements:

* The token is a v2.0 access token. Set `requestedAccessTokenVersion` to `2` in the manifest of the app registration that the token is issued for. The `azp` claim exists only in v2.0 tokens.
* The token is issued for your own app registration. Access tokens for Microsoft Graph cannot be verified.
* The token contains the `email` claim when Emporix identifies customers by `EMAIL`. Microsoft Entra ID does not include the claim by default for users managed in your tenant, so add it as an optional claim of the access token.

{% hint style="info" %}
To learn how to set the token version and the claims in Microsoft Entra ID, see [Access tokens](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens) and [Optional claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims-reference).
{% endhint %}

### Example: Switch edu-ID

Switch edu-ID issues opaque access tokens by default. To use offline verification, configure your client in the Switch edu-ID Resource Registry to obtain access tokens as JWT. Without this setting, use online verification.

The following fields of a `tokenExchange` configuration entry set up offline verification of JWT access tokens from Switch edu-ID. The storefront credentials are not shown:

```json
{
  "jwks_uri": "https://login.eduid.ch/idp/profile/oidc/keyset",
  "issuer": "https://login.eduid.ch/",
  "audience": "{audience}"
}
```

Replace `{audience}` with the value of the `aud` claim in your access tokens. If the tokens contain the `azp` claim, also provide its value in `token_client_id`.

{% hint style="info" %}
To learn more about the token formats, see [Switch edu-ID tokens](https://help.switch.ch/eduid/service/oidc/tokens/).
{% endhint %}

## Error responses

The token exchange endpoint returns the following responses when the exchange fails because of the configuration or the token:

| Status | Reason | Solution |
| --- | --- | --- |
| `400` | The configuration entry does not exist or is invalid. For example, `jwks_uri` is not an HTTPS address, or `issuer` or `audience` is missing next to `jwks_uri`. The status is also returned when the site is missing, unknown, or not allowed. | Check the `config` parameter and the fields of the configuration entry. For the site, see [Site-scoped customer accounts](#site-scoped-customer-accounts). |
| `401` | The external access token is not valid. For example, the token is expired, its signature does not match the keys, or its `iss`, `aud`, or `azp` claim does not match the configuration. | Request a new token from the identity provider. If the error remains, compare the claims of the token with the configuration entry. After a key rotation, wait about 5 minutes when you use `jwks_uri`, or update the static `jwks` object. For offline verification, also check that the token is a JWT signed with a supported algorithm. |
| `502` | The signing keys could not be loaded from `jwks_uri`. The response contains the `token_exchange_keys_unavailable` error code. | Check that the address is publicly available and returns a valid JSON Web Key Set, then retry the request. |

## Customer autoprovisioning and identification

During the login process, once a token has been successfully validated, the Emporix Authentication Service flow calls the Customer Service endpoint that is responsible for either updating the last login date for an existing customer or automatically creating a new customer if they do not already exist in the system.

This automatic creation is controlled by a tenant-level configuration setting called `ssoCustomerAutoprovisioningDisabled`:

* Autoprovisioning enabled (`false`) - This is the default setting. If a user logs in and does not currently exist in the Emporix system, their customer profile is automatically provisioned.
* Autoprovisioning disabled (`true`) - Clients can change this setting to `true` if they pre-synchronize their customer databases and expect all user data to already be in the system before a first-time login. If autoprovisioning is turned off and an unknown customer attempts to log in, the customer account is not created and the system returns a `404` error.

You can also configure how to identify a customer. The `ssoCustomerIdentifierField` setting allows you to specify if customer is identified by either `EMAIL` or `SUBJECT`. Email is the standard identifier, but for the cases when a different identifier is associated with a customer account (such as user name, ID or other), the introspection endpoint returns the `sub` parameter for identifying the `SUBJECT` field. 

{% hint style="info" %}
For more information about configuration settings, see the [System Preferences](https://app.gitbook.com/s/bTY7EwZtYYQYC6GOcdTj/management-dashboard/settings/system-preferences).
{% endhint %}

## Site-scoped customer accounts

The tenant configuration key `customerAccountScope` decides whether one email address identifies one customer in the whole tenant (`TENANT`) or one customer per site (`SITE`). For more information, see [Customer account scope](../../configuration/configuration-service/configuration-service-tutorial.md#customer-account-scope).

When the scope is `SITE`, token exchange and social login find or create the customer account on one site, and the customer access token carries that site. Set the site in the configuration. Give each site its own entry in the `tokenExchange` configuration, or in the `socialLogin` configuration for social login, and add the site code to the entry's `site_code` field. To add `site_code` to a configuration entry, contact [Emporix Support](mailto:support@emporix.com). Token exchange selects the entry with the `config` parameter. Social login selects it with the prefix of the OAuth2 `state` parameter, in the `{configName}--{randomValue}` format. The site comes from the selected entry.

If you use one configuration entry for several sites, send the site in the `siteCode` query parameter instead. A `siteCode` parameter takes precedence over the entry's `site_code`.

When neither source provides a site, or the site does not exist, the request returns `400`. Autoprovisioning creates the new customer on that site.

**Example:** Exchanging a token for a customer account on the `DE` site

Send the request to the [Exchanging an external access token for an Emporix customer token](https://developer.emporix.io/api-documentation/api-guides/companies-and-customers/customer-management/api-reference/authentication-and-authorization#post-customer-tenant-exchangeauthtoken) endpoint with the anonymous access token. The `config` parameter names the `tokenExchange` configuration entry of the `DE` site, which has `site_code` set to `DE`.

```bash
curl -i -X POST \
  'https://api.emporix.io/customer/{tenant}/exchangeauthtoken?subjectAccessToken={subject_access_token}&config=Site_DE' \
  -H 'Authorization: Bearer {{ANONYMOUS_ACCESS_TOKEN}}'
```

When the scope is `TENANT`, leave `site_code` out of the configuration entries, because `TENANT` scope does not use a site. Do not send the `siteCode` parameter either. A request with `siteCode` returns `400` in `TENANT` scope.

For the complete signup and login flow in `SITE` scope, see [How to manage site-scoped customer accounts](../../companies-and-customers/customer-management/customer-management-tutorial.md#how-to-manage-site-scoped-customer-accounts).


