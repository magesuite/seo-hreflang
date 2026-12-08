# MageSuite_SeoHreflang

## Overview

- Module: `MageSuite_SeoHreflang`
- Namespace: `MageSuite\SeoHreflang`
- Package: `creativestyle/magesuite-seo-hreflang`
- GitLab repo: `magesuite/seo-hreflang`
- Project: reusable MageSuite module
- Depends on:
  - `MageSuite_SeoCanonical` (not in `module.xml`): `Service\CanonicalUrl::isCanonicalPage()` and `Helper\Configuration::isCanonicalForPaginatedPagesEnabled()` in the view model
  - `MageSuite_BrandManagement` (not in `module.xml`): `Model/Entity/Brand.php` type-hints its classes and is always instantiated by `EntityPool`
  - `Magento_UrlRewrite`, `Magento_Cms`, `Magento_Catalog`, `Magento_Store` (only `Magento_Store` is sequenced)
  - `MageSuite_SeoLinkMasking` is sequenced, but no class here uses it; the dependency runs the other way (see Gotchas of feature 1)
  - `page_group_identifier` column of `cms_page` comes from `creativestyle/magesuite-frontend` (`etc/db_schema.xml`)
- Admin config: MageSuite tab, section `seo` (shared with the other SEO modules), group `hreflang`
- ACL: `MageSuite_SeoHreflang::config_seo`
- Config reader: `Helper/Configuration.php`

## Summary

Renders `<link rel="alternate" hreflang="...">` tags in the storefront head for product, category, CMS and brand pages, one per active store view in which the entity is active and has a URL. Supports a global or store-group scope, an `x-default` store, a per-store hreflang code stored on the `store` table, per-store exclusion, hiding on NOINDEX pages and on non-canonical pages, and stripping URL parameters. It also replaces `Magento\Store\Model\Store::getCurrentUrl()` globally to build clean store-switch URLs.

## Features

### 1. Alternate links in the head

- Entry: `view/frontend/layout/default.xml`, block `link.hreflang` in `head.additional`, template `view/frontend/templates/hreflang.phtml`, view model `ViewModel/Hreflang.php`
- Config: `seo/hreflang/hreflang_tags_enabled` (default `0`), `hreflang_scope` (`global`; `storegroup` = stores of the current group only)
- Logic:
  - `Model/EntityPool.php` returns the first applicable entity in `etc/di.xml` order: category (only without a `product` in the registry), product, cms_page, brand
  - per store: skipped when the module is off, the store is inactive, `exclude_store` is set for it, the entity is inactive there, or the entity returns an empty URL
  - code = `store.hreflang_code`, otherwise the store code with `_` replaced by `-`
  - product/category URL = `url_rewrite` with the same `target_path` in the target store (product target path has `/category/<id>` removed so category-specific rewrites are never used, P2G-2729); no rewrite → current URL for the current store only, nothing for other stores (P2G-2930: links to non-existent URLs caused crawler 429s)
- Gotchas:
  - `Helper/Configuration::isEnabled()` reads only the default scope although the field is shown on website scope
  - `MultiStoreUrlRewriteLoader` (injected as `urlFinder` into the product and category entities) loads rewrites for all stores in one query and caches them per target path for the request (KRA-1430)
  - `addQueryToUrl()` and `isApplicable()` are public on purpose: `creativestyle/magesuite-seo-link-masking` wraps `addQueryToUrl()` (`etc/di.xml`, global, `update_hreflang_url`, no sortOrder; appends masked filter path and bypasses the query logic here) and `creativestyle/magesuite-store-access-restriction` plugs `isApplicable()` (`etc/frontend/di.xml`)
  - CMS: a page assigned to the store or to all stores is used as is; otherwise its counterpart with the same `page_group_identifier` in the target store; the home page identifier (with the `|id` suffix cut off) yields the bare base URL
  - brand: `brands_index_all` always active, links to `<base URL><route to brand>`; brand pages use `enabled` per store with fallback to store 0

### 2. Filters on output (IPET-3425, IPET-3426, P2G-2805, MU-442)

- Config: `seo/hreflang/hide_for_noindex` (default `0`), `strip_parameters_from_the_url` (`0`), `hreflang_disable_on_non_canonical` (`0`, default scope only), `remove_trailing_slash` (`1`), `exclude_store` (`0`, website/store only)
- Logic:
  - `hide_for_noindex`: no link when the page robots contain `NOINDEX` (read from `Magento\Framework\View\Page\Config`, so it depends on meta-robots having set it before the head renders)
  - `hreflang_disable_on_non_canonical`: no links at all when `SeoCanonical` says the page is not canonical
  - query: the current query is copied to every link minus `excludedQueryParameters` (empty here, filled by projects in DI, e.g. a tax switcher parameter, MU-442); with stripping on, only `allowedQueryParameters` (`p` from `etc/di.xml`) are kept, and only when canonical for paginated pages is enabled, otherwise the URL is returned untouched
  - trailing slash removed only when no query remains and `remove_trailing_slash` is on; a URL with query is always trimmed
- Gotchas:
  - the query separator is `&amp;`; the template escapes with `escapeHtml`, which does not double-encode
  - when stripping is on but canonical pagination is off, `remove_trailing_slash` is not applied

### 3. x-default

- Config: `seo/hreflang/x_default`, default `-1` (None); options list every store view (`Model/Config/Source/XDefault.php`)
- Logic: the link of the chosen store is cloned with code `x-default`; nothing when that store produced no link

### 4. Hreflang code per store view

- Entry: `Observer/AddHreflangCodeFieldToStoreEditForm.php` on `adminhtml_store_edit_form_prepare_form` (`etc/adminhtml/events.xml`)
- DB: `store.hreflang_code` varchar(255), added by legacy `Setup/UpgradeSchema.php` (no `db_schema.xml`)
- Logic: field `store[hreflang_code]` is saved by core store save through the column name

### 5. Store::getCurrentUrl replacement (MGS-3954, MGS-5148)

- Entry: `Plugin/Model/Store.php`, `aroundGetCurrentUrl` on `Magento\Store\Model\Store`, global `etc/di.xml`, `get_current_url_fix`, sortOrder 10
- Logic:
  - never calls `$proceed`: rebuilds the URL from the target store base URL + current request path + current query, `___store` when store codes are not in URLs, `___from_store` unless `$fromStore === false`
  - drops the default port (MGS-5148)
- Gotchas:
  - affects every caller of `getCurrentUrl()` in all areas (language switcher, entity fallback URLs here)
  - the SID branch runs only on Magento below 2.3.5 and is dead on current versions

### 6. Config path migration

- Entry: `Setup/Patch/Data/MigrateSeoConfig.php`: moves `seo/configuration/<field>` to `seo/hreflang/<field>` in `core_config_data`

## Known inaccuracies

- `etc/module.xml` sequences `MageSuite_SeoLinkMasking` (unused here) but not `MageSuite_SeoCanonical` or `MageSuite_BrandManagement`, which are used; `composer.json` has no `require` at all
- `exclude_store` comment says "Exclude the store from the canonical URL list"; it excludes the store from hreflang links
- the store form note says values like `x-default` may be entered; x-default comes from the `x_default` setting
- the link-masking plugin class sits in namespace `Plugin\SeoHreflang\Block\Hreflang`, although the target is `ViewModel\Hreflang`
- `etc/changelog.xml` has a single entry (MGS-5208) and does not track later changes

## Tests

- `Test/Integration/Model/Entity/`: product, category, CMS and brand entities (active state, URLs, missing rewrite → empty URL for other stores, current URL fallback)
- `Test/Integration/ViewModel/HreflangTest.php`: product page with and without `hreflang_disable_on_non_canonical`
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-seo-hreflang/Test/` (run as in `mgs-cli`)
- Not covered: x-default, scope, NOINDEX hiding, parameter stripping, trailing slash, the `Store` plugin
