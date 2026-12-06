---
title: Backward-incompatible changes | Commerce PHP Extensions
description: Learn about major changes in Adobe Commerce and Magento Open Source releases that require action to ensure your custom extension continues working.
keywords:
  - Extensions
---

# Backward-incompatible changes highlights

This page highlights backward-incompatible changes between Adobe Commerce and Magento Open Source releases that have a major impact and require detailed explanation and special instructions to ensure third-party modules continue working. High-level reference information for all backward-incompatible changes in each release is documented in the [reference](reference.md) section.

## 2.4.10

The following major backward-incompatible changes were introduced in the 2.4.10 Adobe Commerce and Magento Open Source releases:

* Removed support for Elasticsearch

### Elasticsearch support removed

Adobe Commerce and Magento Open Source 2.4.10 support only OpenSearch as the catalog search engine. Elasticsearch is not supported.

**Impact:**

* The `Magento_Elasticsearch8` module and the `elasticsearch/elasticsearch` PHP client dependency are removed.
* The `Magento_Elasticsearch` module remains a base module that provides shared search adapters, field mapping, and indexing logic for `Magento_OpenSearch`. It no longer registers an Elasticsearch search engine.
* The `--elasticsearch-*` options are removed from the `setup:install` command. Use `--search-engine=opensearch` with the `--opensearch-*` options.
* Custom extensions that depend on `Magento_Elasticsearch8` or on Elasticsearch client classes, and optional Monolog Elasticsearch handlers, must be migrated separately.

**Action required:**

Before upgrading an installation configured for Elasticsearch:

1. Set `catalog/search/engine` to `opensearch` and configure the `catalog/search/opensearch_*` settings for a running OpenSearch service. Check all scopes in `core_config_data`, deployment configuration, environment templates, and CI configuration.
1. Remove `Magento_Elasticsearch8` from the module configuration in `app/etc/config.php`.
1. After upgrading, reindex catalog search and verify storefront search.

See [Migrate from Elasticsearch to OpenSearch](https://experienceleague.adobe.com/en/docs/commerce-operations/upgrade-guide/prepare/opensearch-migration).

The following modules are affected by this change:

* [Magento_Elasticsearch](/module-reference/module-elasticsearch.md)
* Magento_Elasticsearch8
* [Magento_OpenSearch](/module-reference/module-open-search.md)

## 2.4.9

The following major backward-incompatible changes were introduced in the 2.4.9 Adobe Commerce and Magento Open Source releases:

* GraphQL alias limit validation
* GraphQL query length validation
* New 2FA blocks for identity verification
* New Relic migration from REST v2 to NerdGraph
* Symfony 7.4 LTS support
* Valkey 8.x CLI command
* Zend_Cache replaced with symfony/cache

### Admin Password Length Validation

A new Admin configuration setting enables validation of minimum password length for admin users. Administrators can now set this requirement via **Stores > Configuration > Advanced > Admin > Security**. The validation is enforced during admin user create or update operations and configuration saves, with real-time frontend feedback for improved user experience.

**Impact:**

* Only custom or non-standard admin user creation flows are impacted if they do not comply with the new minimum password length requirement
* No impact is expected on normal admin usage if passwords meet the configured minimum length
* The default minimum length can be adjusted in configuration as needed
* A constructor was added to the `Magento\User\Model\UserValidationRules.php` file to support this feature; EAT report shows zero affected modules

**Action required:**

No action is required for typical usage. To adjust the minimum password length, use the system configuration path `admin/security/minimum_password_length` in **Stores > Configuration > Advanced > Admin > Security**. \<!--AC-15249--\>

### GraphQL alias limit validation

Validation was added to limit the number of aliases in GraphQL requests to ten. This limit prevents denial of service or resource degradation from excessive aliases. Previously, there was no limit on the number of aliases in a GraphQL request.\<!--AC-14701--\>

**Impact:**

* Only affects custom or non-standard clients that send a large number of aliases in a single request
* Standard storefront and supported integrations are not expected to be impacted
* The default maximum number of aliases is 10

**Action required:**

Configure the alias limit in the Admin from **Stores** > **Configuration** > **Services** > **Magento Web API** > **GraphQL Input Limits**:

* **Enable Maximum Alias Limit** (Yes/No)
* **Maximum Alias Allowed**

### GraphQL query length validation

A new configuration enables validation of GraphQL query length before processing. Queries exceeding the allowed limit are rejected to prevent denial of service and system crashes from oversized queries.\<!--AC-16203--\>

**Impact:**

* Only custom or non-standard clients using very large GraphQL queries may be impacted
* No impact is expected on normal storefront usage
* The default limit is 1,048,576 characters (~1 MB). Typical Magento GraphQL queries are usually in the range of a few kilobytes
* The limit can be disabled or increased in configuration if needed

**Action required:**

No action is required for typical usage. To adjust the limit, use the system configuration path `webapi/graphql_validation/query_length_limit_enabled` and related options in **Stores** > **Configuration** > **Services** > **Magento Web API** > **GraphQL Input Limits**.

### New 2FA blocks for identity verification

New blocks were added to allow admin users to configure multiple two-factor authentication (2FA) providers by verifying identity with an already configured 2FA method or by validating an email link. This streamlines the 2FA configuration flow.\<!--AC-14709--\>

**Impact:**

* Affects Admin login when 2FA is enabled
* Applicable for all Admin users using 2FA
* No negative impact; the change improves the configuration experience

**Action required:**

No action is required for merchants or partners.

The following module is affected by this change:

* [Magento_TwoFactorAuth](/module-reference/module-two-factor-auth.md)

### New Relic migration from REST v2 to NerdGraph

The New Relic integration was upgraded from REST API v2 to NerdGraph (GraphQL-based API) because REST API v2 is being deprecated by New Relic. NerdGraph offers enhanced deployment tracking, richer metadata, and more secure, granular permissions.\<!--AC-15831--\>

**Impact:**

* Configuration changes in the Admin (new fields added)
* No breaking changes to existing functionality; backward compatibility is maintained during transition
* Deployment marker functionality now uses NerdGraph API alongside REST API v2

**Action required:**

Update New Relic configuration in the Admin:

1. Go to **Stores** > **Configuration** > **General** > **New Relic Reporting**
1. Set **API Mode** to **NerdGraph API**
1. Enter **NerdGraph API URL**: `https://api.newrelic.com/graphql`
1. Get **Entity GUID** from the New Relic dashboard and enter it
1. Update the **User API Key**

The following module is affected by this change:

* [Magento_NewRelicReporting](/module-reference/module-new-relic-reporting.md)

### Symfony 7.4 LTS support

Adobe Commerce 2.4.9 adds support for the latest Symfony 7.4 LTS version. This is a major change in the Semantic Version Checker and affects framework dependencies.\<!--AC-16188--\>

**Impact:**

* Custom classes that extend Symfony core classes must have updated type declarations and method signatures aligned with Symfony 7.4
* Ensures long-term compatibility with PHP 8.x and future framework updates
* No negative impact when custom code is aligned with the new requirements

**Action required:**

Ensure that all custom classes extending Symfony core classes have updated type declarations and method signatures aligned with the latest Symfony requirements before upgrading to Adobe Commerce 2.4.9. This prevents compatibility issues and ensures a smooth transition.

### Valkey 8.x CLI command

A dedicated CLI command was added to configure and enable Valkey 8.x, minimizing confusion between Valkey and Redis and displaying Valkey-specific constants.\<!--AC-14631--\>

**Impact:**

* No feature behavior change; this adds a new CLI option for Valkey configuration
* No negative impact on existing customers

**Action required:**

No action is required for existing customers. Use the new CLI command when configuring Valkey instead of Redis.

```terminal
bin/magento setup:config:set --cache-backend=valkey
```

For details, see [Use Valkey for default cache](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cache/valkey/valkey-pg-cache).

### Zend_Cache replaced with symfony/cache

The deprecated Zend_Cache implementation was replaced with the `symfony/cache` component. Symfony/cache is actively maintained and improves cache management performance, maintainability, and compatibility with PHP 8.x and future framework updates.\<!--AC-16067--\>

**Impact:**

* All cache operations are affected: default cache and full-page cache (FPC) now use Symfony adapters instead of Zend Cache
* Improved tag-based invalidation and cache cleaning across all cache types (config, layout, block_html, collections, EAV, compiled config, and others)
* The change is transparent and backward compatible—existing cache commands (`cache:flush`, `cache:clean`) work identically but run 30–50% faster with reduced Redis load
* Custom code that extended or replaced Zend Cache classes or interfaces may need to be updated to use Symfony cache adapters

**Action required:**

Existing customers can upgrade to Adobe Commerce 2.4.9 without configuration changes. For the Symfony cache implementation, additional parameters (such as igbinary, php-redis) are documented in the cache documentation and are recommended for performance. Extensions that depend on Zend_Cache classes or interfaces must be updated to use the corresponding Symfony cache APIs.

## 2.4.8

The following major backward-incompatible changes were introduced in the 2.4.8 Adobe Commerce and Magento Open Source releases:

* Enhanced security for sales entity comments
* MySQL 8.4 foreign key restrictions
* New 2FA system parameter
* New unique EAV key
* reCAPTCHA for wishlists
* Updated 2FA Duo web SDK
* Updated Braintree blocks
* Updated default collation for MySQL
* Updated default value for 2FA OTP window
* Upgraded `monolog/monolog` dependency
* Upgraded PHP dependency

### Enhanced security for sales entity comments

This change improves security by restricting comment editing permissions for sales entity comments (invoices, shipments, and credit memos) to only the admin user who created them.

**Impact:**

* Only the admin user who created a comment can edit it
* Comments cannot be edited through the REST API by unauthorized users
* Affects sales invoice, shipment, and credit memo entity comment features

**Action Required:**

No action is required for merchants or partners. This is a security enhancement that automatically applies to all installations.

The following module is affected by this change:

* [Magento_Sales](/module-reference/module-sales.md)

### MySQL 8.4 foreign key restrictions

MySQL 8.4 introduces stricter foreign key validation by default. The `restrict_fk_on_non_standard_key` setting is now **On** by default, which restricts the use of non-unique or partial keys as foreign keys. This change affects merchants upgrading from MySQL 8.0 to MySQL 8.4.

**Impact:**

* The use of non-unique or partial keys as foreign keys is now restricted by default.
* This can affect existing database structures that use non-standard foreign key configurations.
* Merchants must explicitly configure this setting to maintain compatibility.

**Action Required:**

Merchants upgrading from MySQL 8.0 to MySQL 8.4 must either:

1. Set the `restrict_fk_on_non_standard_key` parameter to **Off** in the MySQL configuration.
1. Use the `--skip-restrict-fk-on-non-standard-key` server option when starting MySQL.

See the [MySQL documentation](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_restrict_fk_on_non_standard_key) and _[Adobe Commerce Upgrade Guide](https://experienceleague.adobe.com/en/docs/commerce-operations/upgrade-guide/prepare/prerequisites#mysql)_ for more details.

### New 2FA system parameters

New system parameters have been added to enable rate limiting on two-factor authentication (2FA) one-time password (OTP) validation:\<!--AC-11945--\>

```php
...    
    /**
     * Config path for the 2FA Attempts
     */
    private const XML_PATH_2FA_RETRY_ATTEMPTS = 'twofactorauth/general/twofactorauth_retry';

    /**
     * Config path for the 2FA Attempts
     */
    private const XML_PATH_2FA_LOCK_EXPIRE = 'twofactorauth/general/auth_lock_expire';
...
```

These paramters correspond to the following system configuration options in the Admin:

  * **Retry attempt limit for Two-Factor Authentication**
  * **Two-Factor Authentication lockout time (seconds)**

  Adobe advises setting a threshold for 2FA OTP validation to limit the number of retry attempts to mitigate brute-force attacks. See [Security > 2FA](https://experienceleague.adobe.com/en/docs/commerce-admin/config/security/2fa) in the _Configuration Reference Guide_ for more information.

The following module is affected by this change:

* [Magento_TwoFactorAuth](/module-reference/module-two-factor-auth.md)

### New unique EAV key

Added a unique key on the column pair (`option_id`, `store_id`) on the `eav_attribute_option_value` table.\<!--AC-6984--\>

The following module is affected by this change:

* [Magento_EAV](/module-reference/module-eav.md)

### reCaptcha for wishlists

The `Magento_Wishlist` module includes a form for sharing wishlists by email, which is available in both Adobe Commerce and Magento Open Source. This update enables reCAPTCHA for this form.

Previously, reCAPTCHA was included in the Adobe Commerce security package. This update moves the `ReCaptchaMultiwishlist` module from the Adobe Commerce security package to the Magento Open Source security package and renames it to `ReCaptchaWishlist`. As a result, reCAPTCHA is now available for the wishlist sharing form in Magento Open Source as well.

The system configurations remain unchanged, but are now part of the Magento Open Source security package. The configuration path is **Stores** > **Configuration** > **Security** > **Google reCAPTCHA Storefront** > **Storefront** > **Enable for Wishlist Sharing**.

The following modules are affected by this change:

* Magento_RecaptchaWishlist
* Magento_RecaptchaMultipleWishlist

### Updated 2FA Duo web SDK

This change updates the Duo two-factor authentication implementation in Adobe Commerce to use the latest SDK (Web SDK v4). This upgrade enables merchants to seamlessly transition to using Duo Universal Prompt.

**Action Required:**

Merchants must update their configuration in the Admin settings to include a Client ID and Secret.

The following module is affected by this change:

* [Magento_TwoFactor Auth](/module-reference/module-two-factor-auth.md)

### Updated Braintree blocks

Several blocks in the Braintree module were refactored to simplify maintenance of the presentation layer.

**Action Required:**

This change affects custom code and extensions that use the following Braintree blocks:

* `app/code/PayPal/Braintree/Block/PayPal/Button.php`
* `app/code/PayPal/Braintree/Block/PayPal/ProductPage.php`
* `app/code/PayPal/Braintree/Block/Customer/CardRenderer.php`
* `app/code/PayPal/Braintree/Block/Credit/Calculator/Cart.php`
* `app/code/PayPal/Braintree/Block/Credit/Calculator/Product/View.php`
* `app/code/PayPal/Braintree/Block/Credit/Calculator/Adminhtml/Virtual/Form.php`

The following module is affected by this change:

* paypal/module-braintree-core

### Updated GraphQL ProductInterface.gift_message_available type

The GraphQL type for `ProductInterface.gift_message_available` was changed from `String` to a non-nullable boolean (`Boolean!`) to provide a consistent and type-safe representation of whether gift messages are available for a product.

**Impact:**

* GraphQL queries and clients that expect a string value will now receive a boolean.
* Frontend code, integrations, and custom GraphQL clients must handle `true`/`false` instead of string values like `"1"`, `"0"`, `"true"`, or `"false"`.
* Custom GraphQL resolvers and extensions that return or map this field must return a boolean value.
* Unit and integration tests that assert string values for this field will fail until updated.
* REST is not affected.

**Action Required:**

1. Update GraphQL queries and client-side code to expect a boolean for `gift_message_available`.
2. Update any custom resolvers or mappers to cast or convert stored values to boolean, for example:

   ```php
   // Example resolver change in a PHP resolver
   return (bool) $product->getData('gift_message_available');
   ```

### Updated default collation for MySQL

The system now defaults to using `utf8mb4` collation for MySQL, ensuring compatibility with MySQL 8 and future-proofing against the deprecation of `utf8mb3`. Previously, the system defaulted to using the `utf8mb3` collation, which is deprecated in MySQL 8.

No features are affected by this change. This change introduces support for Basic Multilingual Plane (BMP) and supplementary characters and requires a maximum of four bytes per multibyte character.

### Updated default value for 2FA OTP window

The `spomky-labs/otphp` library has changed the way that the one-time password (OTP) window is calculated for two factor authentication (2FA). Previously, it used a "window" multiplier, but now it uses a "leeway" value in seconds. This change ensures that the configuration is up to date with the latest library behavior.\<!--AC-12129--\>

Merchants and customers using the Google Authenticator 2FA provider must reset the configuration value for the OTP window. The command has changed from `bin/magento config:set twofactorauth/google/otp_window VALUE` to `bin/magento config:set twofactorauth/google/leeway VALUE`. This change aligns with the updated `spomky-labs/otphp` library, which uses a default expiration period of 30 seconds.

To set the new default value:

```bash
bin/magento config:set twofactorauth/google/leeway 29
```

The following module is affected by this change:

* [Magento_TwoFactorAuth](/module-reference/module-two-factor-auth.md)

### Upgraded monolog/monolog dependency

The `monolog/monolog` third-party dependency was updated to the latest stable version (3.x) to enhance platform stability and performance.\<!--AC-12689--\>

**Action Required:**

This change affects custom code and extensions that use or overwrite the `protected function write(array $record): void` method for exception logging. The argument type needs to be updated to `LogRecord $record` instead of `array $record`. For example:

```php
protected function write(LogRecord $record): void
```

### Upgraded PHP dependency

After upgrading to PHP 8.4, some Adobe Commerce modules and extensions encountered breaking changes. To ensure compatibility with PHP 8.4, these issues needed to be addressed. Consequently, several modules and extensions within Adobe Commerce have been affected.

PHP 8.4 introduces several new features and improvements, but it also brings breaking changes that can cause issues for modules, extensions, and custom code developed for earlier PHP versions. These changes can impact core functionality, third-party integrations, and can result in errors or unexpected behavior within your Adobe Commerce store.

If custom code or modules are in use, they could need to be modified to comply with [PHP 8.4 changes](https://php.watch/versions/8.4/implicitly-marking-parameter-type-nullable-deprecated). Review and update the custom code to resolve any deprecated functions or features.

## 2.4.7

The following major backward-incompatible changes were introduced in the 2.4.7 Adobe Commerce and Magento Open Source releases:

* API integration: FedEx SOAP
* API integration: UPS SOAP
* Default behavior for `isEmailAvailable` API
* Elasticsearch 7 deprecation
* Fixes to resolve compatibility issues with Symfony
* New block class for subresource integrity verification
* New interface and method for ApplicationServer module
* New method and an optional parameter for multicoupons
* New method in `Config/Type/System`
* New method for encryption key generation
* New SKU validation in inventory source items API
* New system configuration for full-page caching
* New system configuration for limiting coupon generation
* New system configuration for payment information rate limiting
* New system configuration validation for Two Factor Authentication `otp_window` value

### API integration: FedEx SOAP

The Commerce FedEx SOAP API integration has been migrated to the new FedEx REST API. The FedEx Web Services for Tracking API was retired on May 15, 2024. All previous FedEx SOAP APIs have been removed from the Adobe Commerce and Magento Open Source 2.4.7 code base.

This change affects custom code and extensions that use the SOAP APIs. You must update your code to use the REST APIs.

You must generate REST credentials (Account Number, API Key, and Secret Key) from the FedEx developer portal and add those credentials to the Admin by going to **Stores** > **Configuration** > **Sales** > **Shipping/Delivery Methods** > **FedEx**.

The following module is affected by this change:

* [Magento_Fedex](/module-reference/module-fedex.md)

### API integration: UPS SOAP

The Commerce UPS SOAP API integration has been migrated to the new UPS REST API to support updates that UPS is making to their [API security model](https://developer.ups.com/oauth-developer-guide). UPS is implementing an OAuth 2.0 security model (bearer tokens) for all APIs. All previous Commerce UPS SOAP APIs have been removed from the Adobe Commerce and Magento Open Source 2.4.7 code base.

You must generate REST credentials (Account Number, API Key, and Secret Key) from the UPS developer portal and update those credentials to the Admin by going to **Stores** > **Configuration** > **Sales** > **Shipping/Delivery Methods** > **UPS**.

The following module is affected by this change:

* [Magento_Ups](/module-reference/module-ups.md)

### Default behavior for `isEmailAvailable` API

The default behavior of the [`isEmailAvailable`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/queries/is-email-available/) GraphQL query and ([`V1/customers/isEmailAvailable`](https://adobe-commerce.redoc.ly/2.4.6-admin/tag/customersisEmailAvailable/#operation/PostV1CustomersIsEmailAvailable)) REST endpoint has changed. By default, the API now always returns `true`.
The new default behavior also affects the checkout workflow for guests that do not realize they already have an account. Previously, by default, when a guest supplied an email address that matched an existing customer account, they were prompted to sign in. Now, they are no longer prompted to sign in.

Merchants can restore the original default behavior of the `isEmailAvailable` API and checkout flow by setting the **Stores > Configuration > Sales > Checkout > Enable Guest Checkout Login field** to **Yes**. However, doing this can expose customer information to unauthenticated users.

### Elasticsearch 7 deprecation

This change removes the `Magento_Elasticsearch` module (for Elasticsearch 5) and adds support for Elasticsearch 8. The `Magento_Elasticsearch7` module is being deprecated because Elasticsearch 7 reached end-of-life in August 2023. However, it is still the default option for 2.4.7.

The `Magento_Elasticsearch8` module is not currently supported because of backward-incompatible changes in ES7 and ES8. It is available as a Composer metapackage only in 2.4.7 until the `Magento_Elasticsearch7` module is removed from the codebase.

You can use the `Magento_Elasticsearch7` module or install the Magento_Elasticsearch8 module in 2.4.7.

The following modules are affected by this change:

* [Magento_Elasticsearch](/module-reference/module-elasticsearch.md)
* [Magento_ElasticsearchCatalogPermissions](/module-reference/module-elasticsearch-catalog-permissions.md)
* Magento_Elasticsearch7
* [Magento_OpenSearch](/module-reference/module-open-search.md)

### Fixes to resolve compatibility issues with Symfony

The return type was changed for the [`Magento\Framework\Console\Cli::getDefaultCommands`](https://eat.magento.com/ui/phpFqn?searchKey=TWFnZW50b1xGcmFtZXdvcmtcQ29uc29sZVxDbGk6OmdldERlZmF1bHRDb21tYW5kcw==) interface to provide compatibility with the latest Symfony 6.4 LTS version.

Extension developers must define strict typing for return values in classes that use the changed interface: `Magento\Framework\Console\Cli::getDefaultCommands`.

### New block class for subresource integrity verification

A new block class was added (`Magento\Csp\Block\Sri\Hashes`) marked with the `@api` annotation to support [subresource integrity](../security/subresource-integrity.md) verification. This ensures that all scripts executed on payment pages and the Admin have an integrity attribute so that no unauthorized scripts can run. You must add integrity attributes to all custom and remote JavaScript resources.

The following module is affected by this change:

* [Magento_Csp](/module-reference/module-csp.md)

### New interface and method for ApplicationServer module

State management has been enabled for all GraphQL APIs (excluding B2B and service-related processes). The 2.4.7 release introduces a new PHP application server that is implemented on a Swoole PHP extension. The [ApplicationServer](https://experienceleague.adobe.com/en/docs/commerce-operations/performance-best-practices/concepts/application-server) module enables Adobe Commerce to maintain state between Commerce GraphQL API requests and eliminates the need for request bootstrapping. By sharing application state among processes, API requests become significantly more efficient, and API response times potentially decrease by 50 to 60 milliseconds.

The `ResetAfterRequestInterface` interface and `_resetState()` method were added to enable the PHP application server. The `__debugInfo()` method was also added to fix issues with `var_dump` calls.

No action for merchants or extension developers is necessary.

The following modules are affected by this change:

* [Magento_Authorization](/module-reference/module-authorization.md)
* [Magento_Config](/module-reference/module-config.md)
* [Magento_Customer](/module-reference/module-customer.md)
* [Magento_ResourceConnections](/module-reference/module-resource-connections.md)

### New method and an optional parameter for multicoupons

The following changes were introduced to implement the multicoupon functionality in the [SalesRule](/module-reference/module-sales-rule.md) module:

* Optional parameter added to  `Magento\SalesRule\Model\ResourceModel\Rule\Collection::setValidationFilter`
* New method introduced: `Magento\SalesRule\Model\Validator::initFromQuote`

All changes have been done in a way to minimize any impact to extensions and customizations. However, there are risks of conflict if an extension or customization extends the following:

* `Magento\SalesRule\Model\ResourceModel\Rule\Collection::setValidationFilter` and adds a parameter to this method.
* `Magento\SalesRule\Model\Validator` and introduces a method with the same name `initFromQuote`.

The following module is affected by this change:

* [Magento_SalesRule](/module-reference/module-sales-rule.md)

### New method for encryption key generation

This change improves the security of encrypted user data. You must [reset the encryption key](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/security/encryption-key) and set the **Auto-generate** option to `Yes`. After resetting the encryption key, all credit card data and cache files are re-encrypted with the new key.

The following files are affected by this change:

* [`lib/internal/Magento/Framework/Config/ConfigOptionsListConstants.php`](https://github.com/magento/magento2/blob/2.4-develop/lib/internal/Magento/Framework/Config/ConfigOptionsListConstants.php)—A new method was added to increase the entropy of encryption keys generated by the framework for stored credit card and cache data.
* [`lib/internal/Magento/Framework/Math/Random.php`](https://github.com/magento/magento2/blob/2.4-develop/lib/internal/Magento/Framework/Math/Random.php)—A new constant was added to prefix base64-encoded encryption keys for use in `env.php` files.

### New method in `Config/Type/System`

The `bin/magento cache:clean config` CLI command, and its Admin UI equivalent, now pre-warm the config cache (when config cache is enabled) in order to reduce the lock time after cleaning the config cache. This reduces the downtime for large configurations that take significant time to generate the config cache.

We've also changed the configuration save so that it no longer cleans the `config_scopes` cache (when config cache is enabled). Config saving also pre-warms the config cache now, which also reduces the lock time for large configurations. Cleaning the config cache after saving configuration changes is still recommended.

No action for merchants or extension developers is necessary because the general functionality is the same. Only the order of generating the config cache, serializing, and encrypting (before lock instead of after) was changed.

The following module is affected by this change:

* [Magento_Config](/module-reference/module-config.md)

### New SKU validation in inventory source items API

Payload containing SKU will now be validated for leading and trailing spaces in the `rest/V1/inventory/source-items` API.

### New system configuration full-page caching

This change improves the security and performance of how the framework resolves [Varnish Edge Side Includes (ESI)](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cache/use-varnish-esi) for [full-page caching](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cache/configure-varnish-commerce).

The `{BASE-URL}/page_cache/block/esi HTTP` endpoint supports unrestricted, dynamically loaded content fragments from Commerce layout handles and block structures.

The new **Handles params size** system configuration setting limits the `handles` parameter for the endpoint to `100` by default. You can change the default in the Admin by going to **Stores** > _Settings_ > **Configuration** > **Advanced** > **System** > **Full Page Cache**.

No action is necessary unless you need to modify the default value for the endpoint.

The following module is affected by this change:

* [Magento_PageCache](/module-reference/module-page-cache.md)

### New system configuration for limiting coupon generation

Added a new setting for the number of coupons to generate. This property has a default value of `250,000`, which is also the maximum value. Merchants can disable this feature by setting it to `0`  in the Admin by going to  **Stores** > **Settings** > **Configuration** > **Customers** > **Promotions** > **Code Quantity Limit**.

The following module is affected by this change:

* [Magento_SalesRule](/module-reference/module-sales-rule.md)

### New system configuration for payment information rate limiting

New native application rate-limiting features have been added with initial out-of-the-box support for rate limiting of payment APIs. Disabled by default.

No action for merchants or extension developers is necessary.

The following module is affected by this change:

* [Magento_Quote](/module-reference/module-quote.md)

### New system configuration validation for Two Factor Authentication `otp_window` value

The updated `spomky-labs/otphp` library introduced a new validation requirement for supplying custom `otp_window` values. This configuration setting controls how long (in seconds) the system accepts an administrator's one-time-password (OTP) after it has expired. Previously, the library allowed any number of seconds to be specified. Now, the value cannot be higher than the lifetime of a single OTP (usually 30 seconds). You must update this value if it is currently set to 30 or higher.

If your Commerce application is affected by this change, admin users might see the following message when they log in: `There was an internal error trying to verify your code`. You can confirm the cause of the error by checking the `system.log` file in `var/log` for an entry `main.ERROR: The leeway must be lower than the TOTP period`.

To fix this issue, change the value of the configuration path `twofactorauth/google/otp_window` to be shorter than the TOTP period, which is usually 30 seconds. For example, you can reset it to 29 seconds using the `bin/magento config:set twofactorauth/google/otp_window 29` command. You might need to flush the cache to apply the updated configuration.

## 2.4.6

The following major backward-incompatible changes were introduced in the 2.4.6 Adobe Commerce and Magento Open Source releases:

*  New default value for automatic redirects
*  New system configuration for customer segments
*  New system configuration for limiting products in grid
*  New system configuration for OpenSearch module
*  Symfony dependencies upgraded to latest LTS version
*  Zend_Filter replaced with laminas-filter
*  Zend_HTTP replaced with laminas-http
*  Zend_Json replaced with laminas-json
*  Zend_Validate replaced with laminas-validator

### New default value for automatic redirects

To improve performance, the default value for `generate_category_product_rewrites` in the [`app/code/Magento/CatalogURLRewrite/etc/config.xml`](https://github.com/magento/magento2/blob/2.4-develop/app/code/Magento/CatalogUrlRewrite/etc/config.xml#L12) file was changed from `1` to `0`. This change disables [automatic category/product URL rewrites](https://experienceleague.adobe.com/en/docs/commerce-admin/marketing/seo/url-rewrites/url-redirect-product-automatic#skip-rewrite), but only if you have not changed the previous default setting prior to upgrading to 2.4.6.

The new default does not change existing records in the `catalog_url_rewrite_product_category` and `url_rewrite` database tables when upgrading to 2.4.6, but no new rewrites are added. You can enable the **Generate "category/product" URL Rewrites** setting if you want to continue using it after upgrading.

<InlineAlert variant="warning" slots="text" />

Manually changing this setting (for example, using the `bin/magento config:set catalog/seo/generate_category_product_rewrites 1` command) permanently deletes all rewrites with no ability to restore them. This may cause unresolved category/product type URL conflicts that you must resolve by manually updating URL keys.

### New system configuration for limiting products in grid

\<!-- AC-6425 --\>

To improve product grid performance for large catalogs, a new system configuration setting (disabled by default) was added to limit the number of products in the grid: **Stores > Settings > Configuration > Advanced > Admin > Admin Grids > Limit Number of Products in Grid**. See [Limit number of products in grid](https://experienceleague.adobe.com/en/docs/commerce-operations/performance-best-practices/configuration#limit-number-of-products-in-grid).

The product grid limitation only affects product collections that are used by UI components. As a result, not all product grids are affected by this limitation. Only those that are using the `Magento\Catalog\Ui\DataProvider\Product\ProductCollection` class.

The following module is affected by this change:

*  [Magento_Backend](/module-reference/module-backend.md)

### New system configuration for OpenSearch module

\<!-- AC-6339 --\>

In Adobe Commerce and Magento Open Source 2.4.4 and 2.4.3-p2, all system configuration fields labeled **Elasticsearch** also apply to OpenSearch. When support for Elasticsearch 8.x was introduced in 2.4.6, new labels were created to distinguish between Elasticsearch and OpenSearch configurations. See [Search engine configuration](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/search/configure-search-engine).

To simplify current and future support for Elasticsearch and OpenSearch, we refactored redundant virtual types for the Elasticsearch modules and renamed the [functional test](https://developer.adobe.com/commerce/testing/functional-testing-framework/) action group `SearchEngineElasticsearch` to `SearchEngine`.

These changes can be break tests or custom code if you:

*  Use or extend the `SearchEngineElasticsearch` functional tests
*  Use or extend the `Magento\Elasticsearch\SearchAdapter\ConnectionManager` virtual type, which was removed

If these changes impact you, you must update all tests and custom code that rely on the refactored action group and removed virtual type.

The following modules are affected by this change:

*  [Magento_VisualMerchandiser](/module-reference/module-visual-merchandiser.md)
*  [Magento_GiftCard](/module-reference/module-gift-card.md)
*  [Magento_Elasticsearch](/module-reference/module-elasticsearch.md)
* Magento_Elasticsearch7
*  [Magento_Search](/module-reference/module-search.md)
*  [Magento_LayeredNavigation](/module-reference/module-layered-navigation.md)
*  [Magento_GroupedProduct](/module-reference/module-grouped-product.md)
*  [Magento_Downloadable](/module-reference/module-downloadable.md)
*  [Magento_Customer](/module-reference/module-customer.md)
*  [Magento_ConfigurableProduct](/module-reference/module-configurable-product.md)
*  [Magento_CatalogSearch](/module-reference/module-catalog-search.md)
*  [Magento_Catalog](/module-reference/module-catalog.md)
*  [Magento_Bundle](/module-reference/module-bundle.md)
*  [Magento_Config](/module-reference/module-config.md)
*  Magento_FunctionalTestModuleInventoryAdminUi
*  Magento_OpenSearch

### New system configuration for customer segments

\<!-- AC-6832 --\>

A new system configuration setting was added to avoid performance degradation when you have a large number of customer segments. See [customer segments validation](https://experienceleague.adobe.com/en/docs/commerce-operations/performance-best-practices/configuration#customer-segments-validation).

You can enable or disable this setting at any time. No additional actions are necessary, except cleaning the cache.

| Level | Target/Location                                                                                                                                                    | Code/Reason                  |
|-------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|
| MINOR | Magento\CustomerSegment\Model\Customer::XML_PATH_REAL_TIME_CHECK_IF_CUSTOMER_IS_MATCHED_BY_SEGMENT\<br/\>/app/code/Magento/CustomerSegment/Model/Customer.php:47     | M071 Constant has been added |
| MINOR | customer/magento_customersegment/real_time_check_if_customer_is_matched_by_segment\<br/\>/app/code/Magento/CustomerSegment/etc/adminhtml/system.xml:0                | M302 A field-node was added  |

The following module is affected by this change:

*  [Magento_CustomerSegment](/module-reference/module-customer-segment.md)

### Symfony dependencies upgraded to latest LTS version

\<!-- AC-6431 --\>

This change adds support for the latest version of Symfony, so that you can use the latest solutions to build more stable functionality and avoid hypothetical security issues.

For example, this change updates the return type for the `Magento\Backend\Console\Command\AbstractCacheTypeManageCommand` class from `void` to `int`, which extends `Symfony\Component\Console\Command\Command` and [must return](https://github.com/symfony/symfony/issues/33747) the `int` type.

If you override or extend the `Magento\Backend\Console\Command\AbstractCacheTypeManageCommand` class, you should check the return type for the `execute` method to avoid errors when executing command-line commands.

The following module is affected by this change:

*  [Magento_Backend](/module-reference/module-backend.md)

### Zend_Filter replaced with laminas-filter

\<!-- AC-6519 --\>

This change replaces the outdated `Zend_Filter` library with the actively supported `laminas-filter` library. The following modules are affected by this change:

*  [Magento_GoogleAdwords](/module-reference/module-google-adwords.md) (backend)
*  Magento_Framework (translation and validation functionality)

#### Interface changes

The following interface changes are a result of replacing interfaces from the `Zend-Filter` library with the corresponding interfaces from the `laminas-filter` library.

| Level | Target/Location                                                                                                            | Code/Reason                                 |
|-------|----------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| MAJOR | Magento\Framework\Filter\FactoryInterface::createFilter\<br/\>/lib/internal/Magento/Framework/Filter/FactoryInterface.php:42 | M123 [public] Method return typing changed. |

#### Class changes

| Level | Target/Location                                                                                                              | Code/Reason                                    |
|-------|------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| MAJOR | Magento\Framework\Stdlib\DateTime\Filter\Date\<br/\>/lib/internal/Magento/Framework/Stdlib/DateTime/Filter/Date.php:0          | M0123 Implements has been removed.             |
| MAJOR | Magento\Framework\Filter\FilterManager::get\<br/\>/lib/internal/Magento/Framework/Filter/FilterManager.php:68                  | M120 [public] Method return typing changed.    |
| MAJOR | Magento\Framework\Filter\FilterManager::createFilterInstance\<br/\>/lib/internal/Magento/Framework/Filter/FilterManager.php:87 | M121 [protected] Method return typing changed. |
| MAJOR | Magento\Framework\Filter\FilterManager::__call\<br/\>/lib/internal/Magento/Framework/Filter/FilterManager.php:128              | M120 [public] Method return typing changed.    |
| MAJOR | Magento\Framework\Filter\Template\<br/\>/lib/internal/Magento/Framework/Filter/Template.php:0                                  | M0123 Implements has been removed.             |
| MAJOR | Magento\GoogleAdwords\Model\Filter\UppercaseTitle\<br/\>/app/code/Magento/GoogleAdwords/Model/Filter/UppercaseTitle.php:0      | M0123 Implements has been removed.             |
| MINOR | Magento\Framework\Stdlib\DateTime\Filter\Date\<br/\>/lib/internal/Magento/Framework/Stdlib/DateTime/Filter/Date.php:0          | M0125 Interface has been added.                |
| MINOR | Magento\Framework\Filter\Template\<br/\>/lib/internal/Magento/Framework/Filter/Template.php:0                                  | M0125 Interface has been added.                |
| MINOR | Magento\GoogleAdwords\Model\Filter\UppercaseTitle\<br/\>/app/code/Magento/GoogleAdwords/Model/Filter/UppercaseTitle.php:0      | M0125 Interface has been added.                |

### Zend_HTTP replaced with laminas-http

\<!-- AC-6404 --\>

This change replaces the outdated `Zend_HTTP` library with the actively supported `laminas-http` library. The following modules are affected by this change:

*  [Magento_Payment](/module-reference/module-payment.md)
*  Magento_Framework

| Level | Target/Location                                                                                                     | Code/Reason                                    |
|-------|---------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| MAJOR | Magento\Framework\HTTP\Adapter\Curl::setOptions\<br/\>/lib/internal/Magento/Framework/HTTP/Adapter/Curl.php:103       | V088 [public] Method parameter typing removed. |
| MAJOR | Magento\Framework\HTTP\Adapter\Curl::$_options\<br/\>/lib/internal/Magento/Framework/HTTP/Adapter/Curl.php:63         | V009 [protected] Property has been removed.    |
| MAJOR | Magento\Framework\HTTP\Adapter\Curl\<br/\>/lib/internal/Magento/Framework/HTTP/Adapter/Curl.php:0                     | M0123 Implements has been removed.             |
| MAJOR | Magento\Payment\Gateway\Http\Client\Zend::__construct\<br/\>/app/code/Magento/Payment/Gateway/Http/Client/Zend.php:46 | M113 [public] Method parameter typing changed. |
| MINOR | Magento\Framework\HTTP\Adapter\Curl\<br/\>/lib/internal/Magento/Framework/HTTP/Adapter/Curl.php:0                     | M0125 Interface has been added.                |

### Zend_Validate replaced with laminas-validator

\<!-- AC-6405 --\>

This change replaces the outdated `Zend_Validate` library with the actively supported `laminas-validator` library. The following modules are affected by this change:

*  [Magento_Store](/module-reference/module-store.md) (validations during the creation of a new store)
*  [Magento_User](/module-reference/module-user.md)
*  [Magento_GoogleAdwords](/module-reference/module-google-adwords.md) (backend)
*  Magento_Framework (translation and validation functionality)

#### Interface changes

The following interface changes are a result of replacing interfaces from the `Zend-Validate` library with the corresponding interfaces from the `laminas-validate` library.

| Level | Target/Location                                                                                                                       | Code/Reason                                  |
|-------|---------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|
| MAJOR | Magento\Framework\Validator\ValidatorInterface::setTranslator\<br/\>/lib/internal/Magento/Framework/Validator/ValidatorInterface.php:23 | V075 [public] Method parameter typing added. |
| MAJOR | Magento\Framework\Validator\ValidatorInterface::getTranslator\<br/\>/lib/internal/Magento/Framework/Validator/ValidatorInterface.php:30 | M123 [public] Method return typing changed.  |
| MAJOR | Magento\Framework\Validator\ValidatorInterface\<br/\>/lib/internal/Magento/Framework/Validator/ValidatorInterface.php:0                 | M0122 Extends has been removed.              |
| MAJOR | Magento\Framework\Translate\AdapterInterface::translate\<br/\>/lib/internal/Magento/Framework/Translate/AdapterInterface.php:27         | M102 [public] Added optional parameter(s).   |
| MINOR | Magento\Framework\Validator\ValidatorInterface\<br/\>/lib/internal/Magento/Framework/Validator/ValidatorInterface.php:0                 | M0127 Added parent to interface.             |
| MINOR | Magento\Framework\Translate\AdapterInterface\<br/\>/lib/internal/Magento/Framework/Translate/AdapterInterface.php:0                     | M0127 Added parent to interface.             |

#### Class changes

| Level | Target/Location                                                                                                                                                     | Code/Reason                                    |
|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| MAJOR | Magento\Framework\Validator::setTranslator\<br/\>/lib/internal/Magento/Framework/Validator.php:80                                                                     | V085 [public] Method parameter typing added.   |
| MAJOR | Magento\Framework\Validator\AbstractValidator::setDefaultTranslator\<br/\>/lib/internal/Magento/Framework/Validator/AbstractValidator.php:40                          | M113 [public] Method parameter typing changed. |
| MAJOR | Magento\Framework\Validator\AbstractValidator::getDefaultTranslator\<br/\>/lib/internal/Magento/Framework/Validator/AbstractValidator.php:50                          | M120 [public] Method return typing changed.    |
| MAJOR | Magento\Framework\Validator\AbstractValidator::setTranslator\<br/\>/lib/internal/Magento/Framework/Validator/AbstractValidator.php:61                                 | V085 [public] Method parameter typing added.   |
| MAJOR | Magento\Framework\Validator\AbstractValidator::getTranslator\<br/\>/lib/internal/Magento/Framework/Validator/AbstractValidator.php:72                                 | M120 [public] Method return typing changed.    |
| MAJOR | Magento\Framework\Validator\Constraint::setTranslator\<br/\>/lib/internal/Magento/Framework/Validator/Constraint.php:89                                               | V085 [public] Method parameter typing added.   |
| MAJOR | Magento\Framework\Validator\Constraint::getTranslator\<br/\>/lib/internal/Magento/Framework/Validator/Constraint.php:100                                              | M120 [public] Method return typing changed.    |
| MAJOR | Magento\Framework\Validator\DataObject::addRule\<br/\>/lib/internal/Magento/Framework/Validator/DataObject.php:41                                                     | M113 [public] Method parameter typing changed. |
| MAJOR | Magento\Framework\Validator\DataObject\<br/\>/lib/internal/Magento/Framework/Validator/DataObject.php:0                                                               | M0123 Implements has been removed.             |
| MAJOR | Magento\Framework\Model\AbstractModel::_getValidatorBeforeSave\<br/\>/lib/internal/Magento/Framework/Model/AbstractModel.php:743                                      | M121 [protected] Method return typing changed. |
| MAJOR | Magento\Framework\Model\AbstractModel::_createValidatorBeforeSave\<br/\>/lib/internal/Magento/Framework/Model/AbstractModel.php:758                                   | M121 [protected] Method return typing changed. |
| MAJOR | Magento\Framework\Model\AbstractModel::_getValidationRulesBeforeSave\<br/\>/lib/internal/Magento/Framework/Model/AbstractModel.php:784                                | M121 [protected] Method return typing changed. |
| MAJOR | Magento\User\Model\User::_getValidationRulesBeforeSave\<br/\>/app/code/Magento/User/Model/User.php:321                                                                | M121 [protected] Method return typing changed. |
| MAJOR | Magento\User\Model\ResourceModel\User::getValidationRulesBeforeSave\<br/\>/app/code/Magento/User/Model/ResourceModel/User.php:495                                     | M120 [public] Method return typing changed.    |
| MAJOR | Magento\Store\Model\Store::_getValidationRulesBeforeSave\<br/\>/app/code/Magento/Store/Model/Store.php:479                                                            | M121 [protected] Method return typing changed. |
| MAJOR | Magento\GoogleAdwords\Model\Config\Backend\Color::_getValidationRulesBeforeSave\<br/\>/app/code/Magento/GoogleAdwords/Model/Config/Backend/Color.php:21               | M121 [protected] Method return typing changed. |
| MAJOR | Magento\GoogleAdwords\Model\Config\Backend\ConversionId::_getValidationRulesBeforeSave\<br/\>/app/code/Magento/GoogleAdwords/Model/Config/Backend/ConversionId.php:21 | M121 [protected] Method return typing changed. |
| MINOR | Magento\Framework\Validator\DataObject\<br/\>/lib/internal/Magento/Framework/Validator/DataObject.php:0                                                               | M0125 Interface has been added.                |

## 2.4.5

The `grunt-contrib-jasmine.js` library has been updated. The `toBeFalsy()` function does not work correctly with undefined values. Use the `toBeUndefined()` function instead to check results. \<!--- AC-2840--\>

### Static content deployment

A new backend theme (`magento/spectrum`) was added to support integration with Adobe Experience Platform. As a result, static file generation does not work correctly after upgrading to Adobe Commerce 2.4.5 on cloud infrastructure if you use the [`SCD_MATRIX`](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/configure/env/stage/variables-deploy#scd_matrix) deployment strategy.

If you use the `SCD_MATRIX` configuration, you must add the new `magento/spectrum` theme to your `.magento.env.yaml` file or your custom static content deploy command.  

```diff
stage:
  deploy:
    SCD_MATRIX:
      "magento/backend":
        language:
          - en_US
          
+     "magento/spectrum":
+       language:
+         - en_US    
```

## 2.4.4

### Removal of deprecated email variable usage

Email variable usage was deprecated back in 2.3.4 as part of a security risk mitigation in favor of a more strict variable syntax. This legacy behavior has been fully removed in this release as a continuation of that security risk mitigation.

As a result, email or newsletter templates that worked in previous versions may not work correctly after upgrading to Adobe Commerce 2.4.4 or Magento Open Source 2.4.4. Affected templates include admin overrides, themes, child themes, and templates from custom modules or third-party extensions. Your deployment may still be affected even after using the [Upgrade compatibility tool](https://experienceleague.adobe.com/en/docs/commerce-operations/upgrade-guide/upgrade-compatibility-tool/overview) to fix deprecated usages. See [Migrating custom email templates](https://developer.adobe.com/commerce/frontend-core/guide/templates/email-migration) for information about potential effects and guidelines for migrating affected templates.

### Changes to naming conventions for language package filenames

2.4.4 and its support for PHP 8.1 requires changes in how translation packages are named. Language package filenames must now follow the naming conventions enforced by PHP 8.1. Consequently, lowercase letters are no longer permitted in the second part of the locale name.

The `nl_di` translation package has been renamed to `nl_DI`. **Merchants using this translation pack must update their configuration (path: `general/locale/code`) from `nl_di` to `nl_DI` to use  Adobe Commerce 2.4.4**.

### Inventory check on cart load

A new "Enable Inventory Check On Cart Load" system configuration option has been added to Admin > **Stores** > **Configuration** > **General** > **Catalog** > **Inventory** > **Stock Options**. The new option determines if an inventory check is performed when loading a product in the cart. It is enabled by default.

Disabling the inventory check can improve performance for checkout steps, especially when there are many items in the cart. But if this inventory check is skipped, some out-of-stock scenarios could throw other types of errors, including:

*  `The requested qty is not available`
*  `Unable to place order: Enter a valid payment method and try again.`
*  `Unable to place order: There are no source items with the in stock status.`
*  `The shipping method is missing. Select the shipping method and try again.`

The following table contains metrics of checkout with a large amount of products (750) and additional product by guest:

| Step | Absolute numbers | Percentage change | Change in milliseconds | Status |
|------|------------------|-------------------|--------------|-------|
| Add Bulk Of Simple Products to Cart | 6260 | -0.7% | -41ms | ok |
| Load Cart Section - Total: 750 | 788 | -49.2% | -762ms | improvement |
| Configurable Product 1 Add To Cart - Total: 751 | 1566 | -32.3% | -748ms | improvement |
| Load Cart Section - Total: 751 | 789 | -49.0% | -757ms | improvement |
| Configurable Product 2 Add To Cart - Total: 752 | 1574 | -32.1% | -745ms | improvement |
| Load Cart Section - Total: 752 | 793 | -48.6% | -751ms | improvement |
| Open Cart | 1587 | -33.1% | -785ms | improvement |
| Checkout start | 942 | -44.6% | -757ms | improvement |
| Checkout Email Available | 36 | +0.0% | +0ms | ok |
| Checkout Estimate Shipping Methods | 1287 | -58.1% | -1782ms | improvement |
| Checkout Billing/Shipping Information | 2098 | -61.5% | -3354ms | improvement |
| Checkout Payment Info/Place Order | 4618 | -25.1% | -1549ms | improvement |
| Checkout success | 270 | -0.4% | -1ms | ok |

### TinyMCE

There are three major BICs related to TinyMCE in 2.4.4, including:

*  Renamed TinyMCE4 to tinymce
*  Refactored TinyMCE MFTF tests
*  Refactored TinyMCE4 MFTF tests

#### Renamed `tinymce4` to `tinymce`

Renaming `tinymce4` to `tinymce` removes the strict dependency on a version of TinyMCE from the code.
The following changes could cause the WYSIWYG interface to break and not display on pages that use it in the Admin and break the Page Builder extension:

*  Renamed the array key in the TinyMCE [configuration provider](https://github.com/magento/magento2/blob/2.4/app/code/Magento/Cms/Model/Wysiwyg/DefaultConfigProvider.php)
*  Renamed the alias in the [`requirejs-config.js`](https://github.com/magento/magento2/blob/2.4/app/code/Magento/Ui/view/base/requirejs-config.js) file
*  Renamed a [Page Builder JavaScript file](https://github.com/magento/magento2-page-builder/blob/develop/app/code/Magento/PageBuilder/view/adminhtml/web/ts/js/wysiwyg/tinymce.ts) that was marked as API from `tinymce4.ts` to `tinymce.ts`

You are impacted by these changes if:

*  You use a custom configuration for TinyMCE that uses the `tinymce4` alias in `requirejs`
*  If you use the Page Builder JavaScript file that was renamed in any other place than the `app/code/Magento/PageBuilder/etc/adminhtml/di.xml` file

If these changes impact you, take the following action:

*  Change the name of the array key in the TinyMCE configuration provider from `tinymce4` to `tinymce`
*  Change any `requirejs` file that uses the `tinymce4` alias to `tinymce`
*  Update anywhere that references the Page Builder JavaScript file that was renamed

#### Refactored TinyMCE MFTF tests

To simplifiy current and future upgrades to the next version of TinyMCE and decrease maintenance efforts, we refactored WYSIWYG (TinyMCE) MFTF tests to use the same sections\selectors. We also removed duplicated entities. These changes might break some MFTF tests.

You are impacted by these changes if:

*  You have tests that use elements (selectors) from duplicated sections
*  You have tests that extend core tests with TinyMCE

If these changes impact you, update all tests that use duplicated elements.

#### Refactored TinyMCE4 MFTF tests

To simplify current and future upgrades to the next version of TinyMCE, we refactored TinyMCE4 MFTF in the following ways:

*  Renamed the action group `CliEnableTinyMCE4ActionGroup` to `CliEnableTinyMCEActionGroup`
*  Replaced all references to "TinyMCE 4" in the test code base with `tinymce`
*  Create variable for adapter version
*  Change `stepKey` on each test

These changes can be break tests if you use or extend the TinyMCE4 MFTF tests, but they affect only functional tests (MFTF).

If these changes impact you, you must update all tests that rely on the refactored action group and reference "TinyMCE4".

## 2.4.3-p2

### Removal of deprecated email variable usage

Email variable usage was deprecated back in 2.3.4 as part of a security risk mitigation in favor of a more strict variable syntax. This legacy behavior has been fully removed in this release as a continuation of that security risk mitigation.

As a result, email or newsletter templates that worked in previous versions may not work correctly after upgrading to Adobe Commerce 2.4.3-p2 or Magento Open Source 2.4.3-p2. Affected templates include admin overrides, themes, child themes, and templates from custom modules or third-party extensions. Your deployment may still be affected even after using the [Upgrade compatibility tool](https://experienceleague.adobe.com/en/docs/commerce-operations/upgrade-guide/upgrade-compatibility-tool/overview) to fix deprecated usages. See [Migrating custom email templates](https://developer.adobe.com/commerce/frontend-core/guide/templates/email-migration) for information about potential effects and guidelines for migrating affected templates.

## 2.4.3-p1

## Media Gallery folders

Version 2.4.3-p1 introduced a configuration option for Media Gallery content that denotes which folders can contain Media gallery files.

The new configuration path `system/media_storage_configuration/allowed_resources/media_gallery_image_folders` is used to define the "Media Gallery Allowed" folders in 'config.xml'.

The initial values are the `wysiwyg` and `catalog/category` folders.

These can be extended by adding a new value in `config.xml`.

### Issue

Any Media Gallery files within `pub/media`, or in a folder outside a "Media Gallery Allowed" folder will not be accessible to the Media Gallery after the patch is installed.

### Workaround

Copy any Media Gallery files to `pub/media/wysiwyg` or one of the specified "Media Gallery Allowed" folders, or add a new entry under `system/media_storage_configuration/media_storage/allowed_resource/media_gallery_image_folders`.

## 2.4.2- 2.4.3

### Cookie message is displayed when new page loads

Stores with a pre-existing custom theme and for which cookies are enabled now display this message: **The store will not work correctly in the case when cookies are disabled**. This issue is caused by a backward-incompatible change in how Commerce handles cookie status messages. [GitHub-9095](https://github.com/magento/devdocs/issues/9095)

**Workaround**: Add the `cookie-status-message` class to the `custom_theme_path/Magento_Theme/web/css/source/_module.less` file for custom themes.

```javascript

& when (@media-common = true) {
    .cookie-status-message {
        display: none;
    }
}

```

### pelago/emogrifier update

The dependency `pelago/emogrifier` has been updated from version 3.1.0 to 5.0.0. This update resulted in the introduction of backwards-incompatible changes to the `Magento\Email\Model\Template\Filter` class. The changed code is executed during email templates rendering. See [reference](reference.md). \<!--- MC-41445--\>

### TinyMCE

The TinyMCE v3 library, which was deprecated on May 14, 2018, has been removed because it is not compatible with the latest version of jQuery. You must use TinyMCE v4.

*  The `Magento_Tinymce3` module has been removed from Magento Open Source.

*  The `Magento_Tinymce3Banner` module has been removed from Adobe Commerce.

*  All MFTF tests related to TinyMCE v3 have been removed.

To switch to the TinyMCE v4 library, you must change the `cms/wysiwyg/editor` value in the `core_config_data` database table to `mage/adminhtml/wysiwyg/tiny_mce/tinymce4Adapter`.

This change only impacts extensions that depend on the TinyMCE v3 library for WYSIWYG functionality in the Admin.

<InlineAlert variant="info" slots="text"/>

An upgrade script that switches TinyMCE to v4 has existed since 2.3.6 ([`Magento\Config\Setup\Patch\Data\UnsetTinymce3`](https://github.com/magento/magento2/blob/2.3/app/code/Magento/Config/Setup/Patch/Data/UnsetTinymce3.php)).

## 2.4.1 - 2.4.2

### Compare lists

Commerce uses session storage to work with compare lists. In version 2.4.2, Adobe added GraphQL support for compare lists. Instead of relying on session storage, GraphQL now saves compare list information into the database, with each list assigned an ID. These changes are additive and do not alter the behavior of compare lists on the storefront. However, there is a chance these changes could affect third-party extensions that manage compare lists.

The following methods and property have been added to the `Magento\Catalog\Model\ResourceModel\Product\Compare\Item\Collection` class. They are available to all developers, not just those working on GraphQL.

```terminal
getListId()
getProductsByListId()
removeCompareList()
setListId()
setListIdToCustomerCompareItems()
$listId
```

This feature introduces the following database changes:

*  Added the foreign key `catalog_compare_item/CATALOG_COMPARE_ITEM_LIST_ID_CATALOG_COMPARE_LIST_LIST_ID`
*  Added the `catalog_compare_list` table
*  Added the `catalog_compare_item/list_id` column

## 2.3.0 - 2.4

### Elasticsearch

MySQL is no longer used for search. You must use [Elasticsearch](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/prerequisites/search-engine/overview).

You must [install and configure](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/prerequisites/search-engine/overview) Elasticsearch 7.6.x before upgrading to 2.4.0. New installations require a connection to Elasticsearch to complete.

<InlineAlert variant="warning" slots="text"/>

Adobe Commerce and Magento Open Source do not support Elasticsearch 2.x, 5.x, and 6.x. If you attempt to upgrade before installing and configuring a supported search engine, the application could go into an inconsistent state and the Admin will become inaccessible.

Extension developers must update any module that depends on the unsupported search engines.

The changes with removing values from the `system.xml` file require eliminating ES2 support from the Admin UI. Other API classes were removed to clean up the code when we deprecated ES2 and ES5 in 2.3.5.

The following modules have been refactored to use the `ElasticSearchResultApplier` class and avoid usage of `CatalogSearch` and `SearchResultApplier`, which was based on MySQL:

*  CatalogGraphQL
*  QuickOrder (B2B)

In addition, the following constructors were modified to provide a mixed type. We have removed deprecated class private and protected components but have left their usages as arguments in the constructor for backward compatibility.

```terminal
Magento\CatalogSearch\Model\ResourceModel\Fulltext\Collection
Magento\CatalogSearch\Model\ResourceModel\Advanced\Collection
Magento\CatalogSearch\Model\Indexer\Fulltext\Action\Full
```

<InlineAlert variant="info" slots="text"/>

We recommend that you do not inherit from any class. If your extension does inherit from any of the classes above, make sure it is not using any of the deprecated or removed mixed type class members. For compatibility, modify your constructors accordingly.

The following deprecated interfaces were deleted. If your extension implements any of these interfaces, refactor your code to use the Elasticsearch module.

```terminal
Magento\Framework\Search\Adapter\Mysql\Query\Builder\QueryInterface
Magento\CatalogSearch\Model\Search\FilterMapper\FilterStrategyInterface
```

The following deprecated classes were deleted. If your extension uses any of the above classes, then you must do a major refactor to your code to use the Elasticsearch module and not rely on the MySQL Search class implementations.

```terminal
Magento\Framework\Search\Adapter\Mysql\DocumentFactory
Magento\Framework\Search\Adapter\Mysql\Mapper
Magento\Framework\Search\Adapter\Mysql\ScoreBuilder
Magento\Framework\Search\Adapter\Mysql\Query\Builder\Match
Magento\Framework\Search\Adapter\Mysql\Field\FieldFactory
Magento\Framework\Search\Adapter\Mysql\Aggregation\Builder
Magento\Framework\Search\Adapter\Mysql\Aggregation\DataProviderContainer
Magento\CatalogSearch\Model\Search\TableMapper
Magento\CatalogSearch\Model\Indexer\IndexerHandler
Magento\CatalogSearch\Model\Indexer\ProductFieldset
Magento\CatalogSearch\Model\Indexer\Scope\IndexTableNotExistException
Magento\CatalogSearch\Model\Indexer\Fulltext\Action\IndexIterator
Magento\CatalogSearch\Model\Adapter\Mysql\Filter\AliasResolver
```

### Functional Testing Framework

MFTF now uses Google Authenticator to execute tests with 2FA enabled. The functional test framework will not work with 2.4.0 without additional configuration steps to enable Google Authenticator. See [Configuring Two-Factor Authentication (2FA)](https://developer.adobe.com/commerce/testing/functional-testing-framework/two-factor-authentication).

### Inventory asynchronous reindex

A new Stock/Source reindex strategy configuration setting option was added to the Admin to prevent index table collisions. The setting has the following options:

*  Synchronous
*  Asynchronous

Previously, it was possible to have a "burst" of activity that triggered contention of the index process. Even batching and deferring individual updates that were triggering the indexer, it was still highly likely that an index table collision would occur based on "other" activity.

For example, if the indexer was running based on schedule, and replenishment happens manually through the Admin or interaction with an order, indexing would be triggered. Previously, that would result in two processes attempting to index; one of those will "lose", leading to a deadlocked/stale index.

```terminal
changed.MAJOR: Magento\InventoryIndexer\Indexer\Stock\StockIndexer::__construct
/InventoryIndexer/Indexer/Stock/StockIndexer.php:28 M113 [public] Method parameter typing changed.
changed.MAJOR: Magento\InventoryIndexer\Indexer\SourceItem\SourceItemIndexer::__construct
/InventoryIndexer/Indexer/SourceItem/SourceItemIndexer.php:27 M113 [public] Method parameter typing changed.
```

### JSON field support

MySQL 5.7 supports the native JSON data type: [MySQL JSON documentation](https://dev.mysql.com/doc/refman/5.7/en/json.html). Version 2.4.0 now supports using JSON fields with a declarative schema.

### Laminas

Migrating ZF2 components to Laminas introduced BICs in the following files:

```terminal
Magento\Backend\App\Area\FrontNameResolver::_construct - _constructor argument type was changed
Magento\Framework\App\Response\HttpInterface::getHeader - declared return type was changed
```

Both files are API class/interface. These changes will be solved dynamically during runtime if you follow the recommended guidelines.

### MediaContent and MediaContentApi modules

The 'MediaContent' and 'MediaContentApi' modules were introduced to provide the ability to manage relationships between content and media assets used in that content.

Additionally, observers have been added to the CMS and Catalog modules to save the relationship of corresponding entities to 'MediaContent' storage.

### Method parameter typing changed

Method parameter typing was changed to leverage [PHP 7+ Throwables](https://www.php.net/manual/en/class.throwable.php) and enable catching ALL possible errors that might expose confidential information, such as passwords.

#### Level Target/Location Code/Reason

```terminal
Magento\Framework\App\Bootstrap::terminate
/lib/internal/Magento/Framework/App/Bootstrap.php:426 M114 [protected] Method parameter typing changed.
```

### New bulk interfaces for inventory salability check

In order to support bulk check for products salability, we introduced two new interfaces:

```terminal
Magento\InventorySalesApi\Api\AreProductsSalableInterface
Magento\InventorySalesApi\Api\AreProductsSalableForRequestedQtyInterface
```

These changes allow third-party developers to optimize performance by providing an implementation for bulk services.

*  Introduced a Bulk version of `IsProductSalableForRequestedQtyInterface` API
*  Introduced a Bulk version of `IsProductSalableInterface` when working with a list of items

### PHP

PHP 7.4 support is added to 2.4.0, and the lowest compatible version is PHP 7.3. As the result, some of the Composer libraries have been updated.

This section lists the backward incompatible changes and deprecated features in PHP 7.4. During development, we also discovered changes in the behavior of the `setcookie` function:

```php
setcookie("tst", "Test Message");
print_r(headers_list());
//PHP 7.3
Array
(
    [0] => X-Powered-By: PHP/7.3.14
    [1] => Set-Cookie: tst=Test+Message
)
//PHP 7.4
Array
(
    [0] => X-Powered-By: PHP/7.4.4
    [1] => Set-Cookie: tst=Test%20Message
)
```

### PHPUnit

The current PHPUnit framework version used with version 2.4.0 is PHPUnit 9. This requires refactoring most PHPUnit-based tests.

The most critical changes include:

*  The methods listed below now have a void return type declaration:

   ```terminal
   PHPUnit\Framework\TestCase::setUpBeforeClass()
   PHPUnit\Framework\TestCase::setUp()
   PHPUnit\Framework\TestCase::assertPreConditions()
   PHPUnit\Framework\TestCase::assertPostConditions()
   PHPUnit\Framework\TestCase::tearDown()
   PHPUnit\Framework\TestCase::tearDownAfterClass()
   PHPUnit\Framework\TestCase::onNotSuccessfulTest()
   ```

*  The following methods have been removed, and you should change the implementation their tests:

   ```terminal
   assertAttributeContains()
   assertAttributeNotContains()
   assertAttributeContainsOnly()
   assertAttributeNotContainsOnly()
   assertAttributeCount()
   assertAttributeNotCount()
   assertAttributeEquals()
   assertAttributeNotEquals()
   assertAttributeEmpty()
   assertAttributeNotEmpty()
   assertAttributeGreaterThan()
   assertAttributeGreaterThanOrEqual()
   assertAttributeLessThan()
   assertAttributeLessThanOrEqual()
   assertAttributeSame()
   assertAttributeNotSame()
   assertAttributeInstanceOf()
   assertAttributeNotInstanceOf()
   assertAttributeInternalType()
   assertAttributeNotInternalType()
   attribute()
   attributeEqualTo()
   readAttribute()
   getStaticAttribute()
   getObjectAttribute()
   ```

*  The signature of `assertContains()`, `assertNotContains()`, `assertEquals()`, and `assertNotEquals()` were changed. In most cases, more specific methods should be used instead, like `assertStringContainsString()`

#### Tips and Tricks

*  Use `\PHPUnit\Framework\Assert::assertEqualsCanonicalizing()` if you need to compare two entities with a different order of elements. `assertEquals()` has been used before.
*  Use `\PHPUnit\Framework\Assert::assertEqualsWithDelta()` if you need non-strict comparison. `assertEquals()` with additional parameters has been used before.

### Size field added to media_gallery_asset table

This is a dependency for the Adobe Stock integration.

A size field was added to the `media_gallery_asset` table to enable storing and using the media asset size. The Media Gallery Asset entity model and interface were updated accordingly.

The `Magento\MediaGalleryApi\Api\Data\AssetInterface` that was updated with a new public method in the scope of the changes is not marked as @api so it is not currently part of the API.

The possible impact is minimal: the table was introduced in 2.3.4 (just several month ago) and it was not used by any Commerce functionality (only Adobe Stock Integration extension).

### SVC failure due to adding strict types

This change fixes a bug where `getDefaultLimitPerPageValue` returns a value that is not available.

As a Store Administrator, you are able to provide the 'Products per Page on Grid Allowed' values and 'Products per Page on Grid Default' value. There is no verification, so you can accidentally set the default value to be one of the unavailable options.

The only stores that might be affected are the ones who changed the configuration value for 'Default items per page', without customizing possible options. Some system integrators customize either the default value or allowed values.

As a result, there is inconsistency between default and allowed values. So far this worked by coincidence, but after the change, that would be explicit.

Per technical guidelines, all new PHP files MUST have strict type mode enabled by starting with `declare(strict_types=1);`. All updated PHP files SHOULD have strict type mode enabled. PHP interfaces MAY have this declaration.

Strict typing was added to the `app/code/Magento/Catalog/Helper/Product/ProductList.php` file.

It caused SVC failures.

Return type now array (the same as before in DocBlock):

```terminal
changed.MAJOR: Magento\Catalog\Helper\Product\ProductList::getAvailableLimit
/app/code/Magento/Catalog/Helper/Product/ProductList.php:122M120 [public] Method return typing
```

The input parameter is renamed to `viewMode`:

```terminal
changed.MAJOR: Magento\Catalog\Helper\Product\ProductList::getAvailableLimit
/app/code/Magento/Catalog/Helper/Product/ProductList.php:122V060 [public] Method parameter name
```

Now returns int for `DefaultLimitPerPageValue`:

```terminal
changed.MAJOR: Magento\Catalog\Helper\Product\ProductList::getDefaultLimitPerPageValue
/app/code/Magento/Catalog/Helper/Product/ProductList.php:147M120 [public] Method return typing changed.
```

### UrlRewrite module

The Admin grid in the UrlRewrite module was moved to UI components and all unused blocks were removed. Added mass delete and inline edit actions.

```terminal
adminhtml.block.url_rewrite.grid.container
adminhtml.block.url_rewrite.grid
adminhtml.url_rewrite.grid.columnSet
adminhtml.url_rewrite.grid.columnSet.url_rewrite_id
adminhtml.url_rewrite.grid.columnSet.store_id
adminhtml.url_rewrite.grid.columnSet.request_path
adminhtml.url_rewrite.grid.columnSet.target_path
adminhtml.url_rewrite.grid.columnSet.redirect_type
adminhtml.url_rewrite.grid.columnSet.actions
```

### UUID validator

This code adds the Ramsey library as a UUID validator and creates wrappers for it. This feature is needed for the async-import project. They pass UUID to get status of the async-import, for that they need to validate UUID.

## More release resources

See additional Commerce release resources on Experience League:

* [Release schedule](https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/schedule)—Learn when Adobe plans to announce the release of new features and patches for Commerce.
* [Release notes](https://experienceleague.adobe.com/en/docs/commerce-operations/release/notes/overview)—Learn where to find detailed release information for specific Adobe Commerce products, services, and tools.
* [Beta releases](https://experienceleague.adobe.com/en/docs/commerce-operations/release/beta)—Learn about the Adobe Commerce beta releases and how to participate. Beta releases may contain defects and are provided "AS IS" without warranty of any kind.
* [Quality Patches Tool](https://experienceleague.adobe.com/en/docs/commerce-operations/tools/quality-patches-tool/usage)—Learn how to apply, revert, and view general information about all individual patches that are available for the installed version of Commerce.
