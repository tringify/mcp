# Tringify MCP

Connect your AI assistant (Claude, ChatGPT, Cursor, Codex, or any MCP client supporting Streamable HTTP and OAuth) to your Tringify store. Sign in with your Tringify account, choose a store, and approve access.

**Server URL:** `https://api.tringify.com/mcp/store`

**Transport:** Streamable HTTP

**Authentication:** OAuth with PKCE

Tringify hosts the server. You do not need to clone this repository, run a server, install a Tringify package, or create an API key.

[Connection guide](https://developers.tringify.com/mcp) · [Build an MCP client](https://dev-docs.tringify.com/apps/connectors/oauth) · [Connected tools](https://accounts.tringify.com/manage/connected-tools)

## Connect an MCP client

Any MCP client that supports **Streamable HTTP** and **OAuth with PKCE** can connect directly to:

```text
https://api.tringify.com/mcp/store
```

- **Claude / ChatGPT / Cursor / other clients:** Add a remote MCP server (or Custom Connector) with URL `https://api.tringify.com/mcp/store` and transport **Streamable HTTP**. When prompted to authenticate, sign in with your Tringify account, choose a store, review the requested permissions, and approve.
- **Codex app & CLI:** Follow the steps below.

## Connect in the Codex app

On the computer where you want to use the connection:

1. Open **Settings → MCP servers → Add server**.
2. Name the server **Tringify**, choose **Streamable HTTP**, and enter `https://api.tringify.com/mcp/store`.
3. Save the server, then select **Restart** when prompted.
4. Select **Authenticate** for Tringify. Sign in in the browser, choose your store, review the requested permissions, and approve.
5. Return to Codex and start a new conversation. Type `/mcp` to check the connection.

Complete sign-in on the same computer that started it. The browser returns to a local callback on that computer.

## Connect with the Codex CLI

If the Codex CLI is already installed:

```sh
codex mcp add tringify --url https://api.tringify.com/mcp/store
```

Follow the sign-in prompt if one opens. If the server still needs authentication:

```sh
codex mcp login tringify
```

The app and CLI share MCP configuration on the same Codex host; choose either setup method. Run `codex mcp list` to see configured servers. Listing a configuration does not by itself prove that authentication or a tool call succeeded.

For manual configuration, see [examples/codex-config.toml](examples/codex-config.toml). Merge that entry into your existing configuration; do not replace your whole file. No bearer token or client secret belongs in the example.

## Try a read

Ask your assistant:

> Use Tringify to list five tags in my connected store.

Then:

> Get the details of the tag with ID [one of the returned IDs].

Results come from the store selected during approval. Tool arguments cannot switch the connection to a different store.

## Try a small change

Use a development store or a test tag you intend to remove. Request both product read and write access during approval for this walkthrough.

1. Ask: **Create a tag named “MCP connection test” with slug “mcp-connection-test”. If that slug already exists, stop without changing it.** Record the returned ID.
2. Ask: **Rename only the tag you just created to “MCP connection test updated”. Keep its slug unchanged.**
3. Ask: **Get that tag again and show its ID, name, and slug.**
4. Ask: **Delete only the test tag we created, after showing me any deletion impact that Tringify returns.**

If deletion requires confirmation, Tringify returns the impact and a confirmation token. Review the impact before approving the second delete call. Do not ask your assistant to remove an existing tag just to make this walkthrough pass.

If a write reports an uncertain result or loses its response, read back the result before attempting it again. Repeating a write is not a substitute for checking whether it completed.

## Available tools

All store-data tools use the corresponding Store API operations. The server returns tools allowed by your approved connection and current permissions. Read and write access are separate.

| Resource | Read tools | Write tools |
| --- | --- | --- |
| Products | Lists, details, variants, quantity pricing, price history, metafields, translations | Create, update, duplicate, delete, bulk create or update by SKU (`bulk_upsert_product`), supported bulk actions, metafields and translations |
| Vendors | List, get, individual/batch translations, metafield translations | Create, update, delete, individual/batch translations, metafield translations |
| Brands | List, get, individual/batch translations, metafield translations | Create, update, delete, individual/batch translations, metafield translations |
| Categories | Lists, search, details, metafields, translations | Create, update, delete, bulk create/delete, metafields and translations |
| Attributes | Lists, discovery, details, translations | Create, update, delete, bulk delete, reorder attributes/options, translations |
| Tags | List, get, individual and batch translations | Create, update, delete, individual and batch translations |
| [Filters](docs/catalog-tools.md#product-filters) | Filter limits, definitions, eligible sources and label translations | Create, update, reorder, delete and translate |
| [Sorting](docs/catalog-tools.md#sorting) | All offered and hidden sorts, names and label languages | Save order, visibility and localized names |
| Collections | Lists, search, details, product lists, rules, metafields, translations | Create, update, delete, bulk actions, rules, metafields and translations |
| List-page SEO | All brands, vendors, categories, and collections pages: source SEO, individual and batch translations, country SEO | Update source SEO (send `null` or a `*_is_default` flag to return a field, robots included, to its generated default), individual and batch translations, country SEO |
| Pages | Limits, list, search, details, translations, metafields | Create, update, delete, bulk delete, translations and metafields |
| Policies | Limits, list, get by type, translations | Update by type, individual and batch translations |
| Blog Posts | Limits, list, search, details, translations, metafields | Create, update, delete, bulk status/category/tag changes, translations and metafields |
| Blog Tags and Categories | Limits, list, details, translations; category metafields | Create, update, delete, bulk delete, translations; category metafields |
| Blog Authors | Limits, list, search, details | Create, update, delete, bulk delete with reassignment when required |
| Markets | Documented Markets JSON operations: live limits, country/currency mappings, tax, discounts, shipping, duties, COD, payments, checkout | Market and specialist configuration, bulk operations, confirmation and fee ordering |
| Orders | `list_orders`, `get_order`, `get_order_refund_options`, order edits, order statuses, order tags, order settings | `create_order`, `cancel_order`, `resend_order_confirmation`, `request_order_review`, `refund_order`, refund retry and redirect, fulfilments and tracking, order edits, order tags, order settings |
| Order cancellation | `get_order_cancellation_settings` | `update_order_cancellation_settings` |
| Languages | `list_languages`, `list_available_languages` | `set_languages`, `set_default_language`, `delete_language_translations` |
| Currencies | `list_currencies`, `list_enabled_currencies`, `get_base_currency`, `get_currency`, `list_exchange_rates`, `get_exchange_rate` | `create_currency`, `update_currency`, `delete_currency`, `remove_currency_data`, `bulk_remove_currency_data`, `set_currency_rounding`, `set_multi_currency`, `set_auto_exchange_rates` |
| Reference data | `list_countries`, `list_timezones`, `list_available_currencies`, `list_phone_country_codes`, `get_number_format_defaults`, `list_address_formats`, `get_address_format`, `list_store_api_scopes` | — |
| Files | `list_files`, `view_images`, `get_file`, `get_file_limits`, `get_storage_quota`, `estimate_image_job`, `get_image_job`, `list_file_versions`, `get_file_usage` | `update_file`, `delete_file`, `create_file_uploads`, `finalize_file_uploads`, `create_file_remote_uploads` (Tringify fetches images from URLs), `get_file_upload_status`, `request_file_preview`, `set_files_alt_text`, `crop_image`, `restore_file_version`, `delete_file_version`, `create_image_job`, `cancel_image_job` |
| Storefronts | `list_storefronts`, `get_storefront` (with `go_live` and `cache`), `get_storefront_limits`, `get_storefront_languages`, `list_storefront_seo_overrides` | `update_storefront_mode` (confirmation to take a live storefront offline), `update_storefront_password`, `update_storefront_seo`, `set_storefront_seo_override`, `delete_storefront_seo_override`, `set_storefront_languages`, `set_storefront_primary_language`, `clear_storefront_cache` (once every 12 hours per store) |
| Storefront page SEO | Home, shop and search pages: `get_storefront_page_seo`, individual and batch translations, country SEO | `update_storefront_page_seo` (`null` or a `*_is_default` flag returns a field, robots included, to its default), individual and batch translations, country SEO |
| Pixels | `list_custom_pixels` (without code), `get_custom_pixel`, `list_app_pixels` (minimal projection) | `create_custom_pixel`, `update_custom_pixel`, `delete_custom_pixel`, `set_app_pixel` (turning on a full-page-access pixel needs the merchant's acknowledgement) |
| Online Store settings | Preferences, age gate, express checkout and URL redirects | See the [tool inventory](docs/catalog-tools.md#online-store-preferences-and-redirects) |
| [Search](docs/catalog-tools.md#search) | Settings, rebuild limits, history, current and individual jobs | Save settings and rebuild the index |
| [Search synonyms](docs/catalog-tools.md#search-synonyms) | Enabled languages, limits and paged groups | Create, update, delete and bulk delete reviewed groups |
| [Recommendations](docs/catalog-tools.md#recommendations) | Settings, rules, pins and exclusions (`store:online_store.recommendations:read`) | Update settings, rules, pins and exclusions (`store:online_store.recommendations:write`) |
| Storefront messages | Read messages | See the [tool inventory](docs/catalog-tools.md#storefront-messages-and-search-engines) |
| Partner reviews | `list_partner_reviews` (`store:reviews:read`) | `create_partner_review`, `update_partner_review`, `delete_partner_review` (`store:reviews:write`; the store owner only); see [Partner reviews](docs/catalog-tools.md#partner-reviews) |
| Gift Cards | `get_gift_card_limits`, `list_gift_card_languages`, `get_gift_card_settings`, `list_gift_cards`, `get_gift_card`, `list_gift_card_history` (`store:gift_cards:read`), `list_gift_card_products` (also needs `store:products:read`) | `issue_gift_card`, `update_gift_card`, `set_gift_card_status`, `bulk_set_gift_card_status`, `resend_gift_card`, `reveal_gift_card_code` (only when the merchant asks; every reveal is recorded), `adjust_gift_card_balance`, `update_gift_card_settings` (`store:gift_cards:write`), `create_gift_card_product` (also needs `store:products:write`). See [Gift Cards](docs/catalog-tools.md#gift-cards) |
| Customer records | `list_customer_addresses`, `get_customer_address`, `list_customer_journey`, `list_privacy_requests`, `get_privacy_request`, `get_privacy_request_limits` | `create_customer_address`, `update_customer_address`, `set_default_customer_address`, `delete_customer_address`, `bulk_set_customer_status`, `update_customer_store_credit_settings`, `record_privacy_request`, `approve_privacy_request` (a deletion request deletes the customer's data: show the request and get approval first), `decline_privacy_request`, `extend_privacy_request`, `hold_privacy_request`, `release_privacy_request_hold` |
| Customer emails | `list_email_types`, `get_email_limits`, `list_emails`, `get_email`, `list_email_starters`, `preview_email`, `get_email_design`, `get_email_section`, `get_email_translation_coverage`, `get_email_translation` (`store:marketing:read`; translations also `store:settings.languages:read`) | `update_email` (saved as a pending change for the merchant to review), `set_email_enabled`, `send_test_email`, `update_email_brand`, `save_email_section`, `delete_email_section`, `set_email_translation`, `delete_email_translation` (`store:marketing:write`; translations also `store:settings.languages:write`); see [Customer emails](docs/catalog-tools.md#customer-emails) |
| Message templates | `list_message_template_types`, `list_message_templates`, `get_message_template`, `get_message_template_translation`, `get_message_template_translations` (`store:marketing:read`; translations also `store:settings.languages:read`) | `update_message_template`, `reset_message_template`, `set_message_template_translation`, `set_message_template_translations` (`store:marketing:write`; translations also `store:settings.languages:write`); see [Message templates](docs/catalog-tools.md#message-templates) |
| Domains and DNS | `list_domains`, `get_domain`, `list_assignable_domains`, `check_domain_removal`, `list_dns_zones`, `get_dns_zone`, `get_dns_operation`, `list_dns_jobs`, `get_dns_job_limits`, `list_dns_job_errors`, `get_dns_export_download` (`store:settings.domains:read`; `list_assignable_domains` and `check_domain_removal` need `:write`) | Add, connect, verify and remove domains; storefront, country and primary domain; hosted DNS zones and records; DNS import and export (`store:settings.domains:write`). Removing or reassigning a domain and changing DNS records need a verification code the merchant receives by email; see the [tool inventory](docs/catalog-tools.md) |
| Email settings | `get_email_overview`, `list_email_domains`, `get_email_domain`, `check_email_domain_removal`, `check_email_sender_removal`, senders, reply-to, history, statistics, suppressions | Sending domains, senders, default sender, reply-to, where replies go (`update_email_reply_to_modes`), MAIL FROM, suppression lifts (changes need a verification code) |
| Inbox | `get_inbox_limits`, `list_inbox_messages`, `get_inbox_counts`, `get_inbox_message`, `get_inbox_email` (`store:customers:read`) | `reply_to_inbox_message` and `create_inbox` (send real messages: show the merchant the exact text first), `create_inbox_attachments`, `update_inbox_message`, `bulk_update_inbox_messages`, `update_inbox_email`, `delete_inbox_message`, `bulk_delete_inbox_messages` (`store:customers:write`); see [Inbox](docs/catalog-tools.md#inbox) |
| Content Studio posts | `get_social_posts_limits`, `channels_social_posts`, `list_social_posts`, `get_social_posts`, `validate_social_posts` (`store:marketing:read`) | `create_social_posts` (draft, schedule or publish now), `update_social_posts`, `publish_social_posts`, `cancel_social_posts`, `delete_social_posts`, `bulk_cancel_social_posts`, `bulk_delete_social_posts` (`store:marketing:write`); see [Content Studio posts](docs/catalog-tools.md#content-studio-posts) |

Catalog reads require `store:products:read`; catalog writes require `store:products:write`. Binding new catalog images also requires `store:files:read`. `connection:read` permits the connection itself and grants no store-data access.

For Files, choose `library: "media"`, `library: "site_assets"` or `library: "content_studio"` on every call. Media requires `store:files:read` or `store:files:write`. Site Assets requires `store:online_store.site_assets:read` or `store:online_store.site_assets:write`. Content Studio, the library of private images and videos for social posts, requires `store:content_studio:read` or `store:content_studio:write`; its files have no `cdn_url`, and their links are signed and stop working at `url_expires_at`, so never store or publish them and read the file again for fresh ones. Upload status is a read of an upload operation and, like preparation and finalization, requires that library's **write** permission. A file ID from another library cannot bypass these permissions.

Pixel tools manage a storefront's custom pixels and the merchant's switch for each installed app's pixel, with `store:online_store.storefronts:read` or `store:online_store.storefronts:write`. Apps can never use them. Custom pixel code is JavaScript only (no `<script>` tags), names are 1 to 100 characters and code at most 65536. Turning on an app pixel with full page access (`privileged: true`) that is not enabled yet needs `acknowledge_privileged: true`, sent only after the merchant confirmed that the app's code may run directly on their storefront pages (and checkout, when `runs_on_checkout` is true); otherwise `APP_PIXEL_PRIVILEGED_ACK_REQUIRED`. The merchant's choice wins over the app's own activation, except that an app that switched its pixel off keeps it off. Server-side events sent by the app are not affected.

To write missing alt text, list images without any with `list_files` and `alt: "missing"`, look at up to 10 at a time with `view_images`, and save up to 200 texts in one call with `set_files_alt_text`. Each file is answered on its own, so one wrong ID does not lose the rest. Your assistant writes the text; Tringify runs no model and charges nothing.

Existing Products permissions cover the catalog tools. Translation operations also require `store:settings.languages:read` or `store:settings.languages:write`, matching the existing Languages permissions. Creating a Gift Card product with `create_product` (`is_gift_card: true`), and editing or deleting a Gift Card product, also require `store:gift_cards:write`. Currency tools require `store:settings.currencies:read` or `store:settings.currencies:write`, independently of Products access. Reference data tools and `list_available_languages` need only `connection:read`. Refresh the tool list in your client to discover new tools. To add permissions, use the access-update flow below; refreshing a token cannot enlarge its grant.

Order editing uses `get_order`, `get_order_edit_options`, `list_order_edit_shipping_options`, `preview_order_edit`, `apply_order_edit`, and `list_order_edits`. Reads need `store:orders:read`; previews, delivery quotes and applying need `store:orders:write`. Read current field permissions before editing. Preview item, price, manual discount, contact, address and shipping changes, review the resulting totals and settlement, then apply with the returned `preview_token`, current `order_version` and a stable `idempotency_key`. The server revalidates every write. Existing connections must approve the added Orders access. See the [Orders API reference](https://dev-docs.tringify.com/store-api/orders/orders).

`list_order_gift_cards` (`store:orders:read`) lists the Gift Cards an order bought and what refunding each would give back; `retry_order_gift_card_issuance` (`store:orders:write`) retries a card whose issuing stopped, optionally to a new recipient email or phone.

`list_order_statuses` (`store:orders:read`) lists the store's order statuses — the four system statuses and the merchant's own — with the `slug` that `create_order` takes as `status_slug`. Each status lists its `triggers`: events such as a shipment sent or delivered, or the order paid, that move an order to it once, changing only the status. Triggers are managed in Store Admin. Each status's `name` is in the request language — Tringify words the system statuses in every language; the store's own statuses show their translation, else their own name (`source_name`). `get_order_status_translation(s)` and `set_order_status_translation(s)` (`store:orders` + `store:settings.languages`) read and write those translations.

The [complete tool inventory](docs/catalog-tools.md) lists the supported operations and their API counterparts. Use [Build an MCP client](https://dev-docs.tringify.com/apps/connectors/oauth) for authorization and tool discovery. Read the input schema returned by `tools/list` for each tool. Products, Collections, Categories, Attributes, Tags, Languages, and Currencies cover their documented merchant-authorized API endpoints. App-only purchase requirements remain outside user connections. For Brands, Vendors and Files, check the inventory for the available operations.

## Work with collections

Use `list_collections`, `list_collection_products` and `list_collection_product_details` with a page size of 1 to 100 (default 50). Pass the returned `next_cursor` or `previous_cursor` as `cursor`. Start again without a cursor after changing the filters, search, sort order or page size. Product IDs use newest membership first. Product details use title order and accept a title or SKU search. `search_collections` uses numbered pages with 10 suggestions by default and a maximum of 50.

1. Check `get_collection_limits` for operators, limits and rule values. Choose 1 to 50 conditions and at most 250 pins. Only matching products are pinned in Featured order.
2. Read `get_collection` before changing a collection or one of its rules. Use its `revision` for `preview_collection_changes`, `update_collection`, `add_collection_rule`, `update_collection_rule` and `delete_collection_rule`. After saving, get a fresh revision. If an edit conflicts, show the current rules and pins before retrying.
3. Check `materializing` before reporting the final count. A rebuild keeps the last completed result available. `checked_at` and `products_changed_at` show when the matches were checked and last changed. Use a single read for `visible_product_count`.
4. For `bulk_update_collection_status`, specify `is_active` as true or false. Only changed collections count. Review the effects of deletion with the merchant, including discounts, menu items, theme references and custom data. Use the returned confirmation token only for the reviewed selection. If the effects change, show the new review before confirming. A package assignment blocks deletion.

Ordinary collection translations follow Products access. Metafield translations also require the corresponding Languages permission.

## Preview one item

Open a saved product (including a Gift Card product), vendor, brand, category, collection, page, policy, blog post, blog category or custom content entry with the matching preview tool. For example, `preview_collection` takes `id`, with optional `locale` and `country`. Use `preview_collection_changes` with the update fields and current `revision` to check proposed conditions and pins without saving. An entry needs web pages enabled on its type.

- **Open privately** with `action=open`, the default. Give the link directly to the merchant. Opening it yourself or generating a link preview consumes its one use. It must be opened within 90 seconds and stays in that browser for up to 15 minutes.
- **Share only on request** with `action=share` on the saved item or proposed changes. Anyone with the link can open it for up to an hour, subject to store access restrictions. Sharing a different version replaces that connection’s previous link. A saved link ends when the saved version changes. An unsaved share keeps the reviewed copy.
- **Stop sharing** with `action=revoke` on the saved preview tool. Use `action=discard` on that tool with the returned `draft_id` to release just the private draft. Repeated requests for the same draft reuse it without extending its expiry.

Opening a saved item needs read access. Previewing edits, sharing, revoking or discarding needs write access to that resource. Changes follow the update tool’s media and revision requirements. Up to 20 stored previews share a 32 MiB compressed budget per store. A draft can use up to 32 MiB before compression and 8 MiB compressed. Opening the saved item privately uses no slot.

## Pages, policies, and blogs

Pages and Policies require `store:pages:read` or `store:pages:write`. Blog Posts, Tags, Categories, and Authors require `store:blog:read` or `store:blog:write`. These are separate from Products permissions. Ordinary translations use the resource’s own access. Translating a metafield also needs the corresponding Languages permission. Attaching a post featured image or author avatar requires Files read access.

Policies are fixed records: use their type for get/update and their UUID for translations. There are no create or delete policy tools. Deleting an author assigned to posts requires a replacement author. Blog Authors have no translation endpoints.

Use `list_page_metafield_definitions` and `list_blog_metafield_definitions` to discover accessible definitions before setting Page, Blog Post, or Blog Category values. Blog Comments expose single and bulk moderation and permanent deletion. Blog Settings expose comment mode and moderation. Blog index SEO includes source, translations and country SEO, with the same `null`/`*_is_default` resets as page SEO; setting a social image also requires Site Assets read access. Menus have separate `store:menus:read` and `store:menus:write` access, including full and lazy tree reads, item changes, atomic saves and title translations. Send the revision from your menu read with every save; a stale save is refused with `MENU_SAVE_CONFLICT`.

## Blog author translations and deletion

Author name and biography support individual and batch translations: `get_blog_author_translation`, `set_blog_author_translation`, `get_blog_author_translations`, and `set_blog_author_translations`. Reads require `store:blog:read` and `store:settings.languages:read`; writes require both corresponding write scopes. Empty values clear translations. Author slugs are not translatable.

Deleting an assigned author requires `reassign_to_author_id` naming an author in the same store outside the deletion selection. Large reassignments return a `lifecycle` object (single deletion) or `jobs` (bulk). Wait for completion; queued work is not a completed deletion. Posts are never left without an author.

## Markets

Markets require `store:markets:read` and `store:markets:write`, independently of Products and store Currencies. The hosted connector exposes the documented Markets JSON operations, including country/currency assignments, tax classes/zones/rates/price rules, discounts, shipping, duties, COD, connected payment-provider availability/discounts, checkout limits and fees. Update an existing connection's approved access to add Markets, then refresh discovery.

Start with `get_market_limits`, `get_assigned_market_countries`, `list_markets` and `get_market`. Read each specialist's live limits and complete saved definition before changing it. Market PATCH changes supplied fields; specialist PUT requests follow their replacement contract. Amount maps and fields declared as decimal strings retain currency precision. Buy X Get Y `fixed` means an amount off each reward item; a bundle fixed price is the complete set's price.

The [Markets integration guide](docs/markets.md) covers dependencies, calculation behavior, confirmation and bulk results. The same guide is available through MCP `resources/read` at `https://dev-docs.tringify.com/store-api/markets/markets`. CSV tax import/export and its asynchronous jobs are available in Store Admin and mobile.

## Online Store

Online Store tools need the Store Admin permission of the page that manages them. Storefront tools use `store:online_store.storefronts:read` or `store:online_store.storefronts:write`.

- Page titles: a title saved on a page, translation or country row is final. Generated titles use the effective title pattern for the language and country (`update_storefront_seo`, then `set_storefront_seo_override` per language or language and country); a non-empty pattern replaces the automatic store-name suffix, and the home page's generated title is the store name. Country SEO (`*_country` tools) overrides single fields for shoppers in one country and language.
- `update_storefront_mode` sets `live`, `maintenance` or `coming_soon`. Taking a live storefront offline first returns `CONFIRMATION_REQUIRED` with warnings and a single-use `confirmation_token`; show the change, get approval, then repeat the same mode with `confirmed: true` and the token. Never confirm automatically. Going live is refused with `STOREFRONT_NOT_READY_TO_GO_LIVE` and the `blockers` to fix (the same list as `go_live` in `get_storefront`; an incomplete address blocker lists `missing_fields` as `field` and `label`, named in the request language). `STOREFRONT_MODE_CONFLICT` means someone else changed the status: read the storefront again.
- `update_storefront_password` acts at once, without confirmation. Setting a password hides a live storefront from shoppers immediately; an empty string or `null` removes it; a password of only spaces is rejected. Passwords need at least 8 characters (`password_min_length` in `get_storefront_limits`).
- `clear_storefront_cache` clears the cached pages of every storefront in the store. It is allowed once every 12 hours per store; check `cache.can_clear` in `get_storefront`. An earlier call returns `STOREFRONT_CACHE_CLEAR_TOO_SOON` with `next_available_at`.

## Email settings

Email settings tools use `store:settings.email:read` or `store:settings.email:write`; installed apps can never use them. Start with `get_email_overview`: it shows the four setup steps (sending domain, sender address, default sender, reply-to), the single `next_action` with the `tool` and `arguments` to call, and sending health. Follow `next_action`; call `verify_email_domain` once after the merchant adds DNS records and otherwise look again after `next_action.after` instead of calling it in a loop. Before removing a sending domain or sender, call `check_email_domain_removal` or `check_email_sender_removal`, show the confirmation and impacts, then `request_verification_code` and delete with `otp_code`. See [Email settings](docs/catalog-tools.md#email-settings).

## Email subscribers

Email subscriber tools `list_marketing_subscribers` and `get_marketing_subscriber` read the store's email newsletter subscribers with `store:customers:read`; they are read-only. `source: coming_soon` lists sign-ups from a storefront's Coming Soon page, and the detail returns the proof of consent stored with the sign-up (wording, version, language, time, IP address, user agent and page).

Email subscriber lifecycle webhooks are `subscribers/create`, `subscribers/update` and `subscribers/delete` (app scope `read_customers`). Their `subscriber` payload is the GET resource, including `channel: email`, status, source, and consent proof (`text_version`, `captured_at`, `source_page`, `locale`). Creation includes pending confirmation; confirmation, unsubscribe and resubscription are updates. Delete carries the resource before deletion. Use `get_webhook_topic_schema` to inspect fields and projections.

## Languages and translations

Languages use `store:settings.languages:read` and `store:settings.languages:write`, independently of Products access. `list_available_languages` is universal reference data and needs only the connection.

- `list_available_languages` lists supported locale codes.
- `list_languages` returns enabled languages, the default, and the current plan limit.
- `set_languages` sets the complete enabled list. Always include the default; omitting `locales` leaves the set unchanged.
- `set_default_language` changes the source language after impact confirmation.
- `delete_language_translations` resets one enabled non-default language after impact confirmation, without disabling it.

Removing a language can permanently delete translations and requires confirmation. A language assigned to a storefront is protected until its assignments are removed. Adding a language does not publish it on a storefront or translate content automatically. Review the returned warnings before confirming destructive changes.

Content translation tools are already available for **Products, variant titles, Collections, Categories, Attributes, attribute options, Tags, product filter labels, Brands, Vendors, Pages, Policies, Blog Posts, Blog Tags, Blog Categories, and supported product, variant, category, collection, brand, vendor, page, blog post, blog category, and store metafields**. Product, collection, category, attribute, option, tag, product filter label, brand, vendor, page, policy, blog post, blog tag, and blog category translations also have batch tools. Variant titles and metafields use individual tools. File alt text uses `get_file_translation` and `set_file_translation`. Translation CSV import/export uses the standard import and export tools, including `message_template`, `email_template`, `order_status`, `file` and `product_media`. Email rows keep the email editor's individual text keys and template syntax. AI translation jobs remain available in Store Admin and mobile, without a public MCP job tool.

## Currencies

Currencies use `store:settings.currencies:read` and `store:settings.currencies:write`, independently of Products access.

- The base currency is fixed: it cannot be added, edited, disabled, rounded, or removed. Its `rounding_modes` is empty.
- `update_currency` changes only the fields you send; send at least one. Offer only the currency's own `rounding_modes`.
- In automatic-rate mode, rates and enabled state follow the market (`rate_source: "automatic"`); only rounding can change. Turning automatic rates on requires no additional currencies; turning them off copies the current market rate onto every additional currency.
- `remove_currency_data` and `bulk_remove_currency_data` preview first and need confirmation. `delete_currency` is blocked while live references or active Gift Card balances in that currency remain.

## Currency and language request contract

Currency and language tools map one for one to Store API operations. Currency reads/writes use read_currencies/write_currencies; language reads/writes use read_translations/write_translations. Reference languages needs no resource scope. Hosted OAuth uses the corresponding store:settings.currencies and store:settings.languages permissions.

For destructive changes, first call without confirmed or confirmation_token. HTTP 409 CONFIRMATION_REQUIRED is an expected preview: keep the server's error body and show error.details.warnings. After explicit approval, repeat the same action with confirmed=true and error.details.confirmation_token within five minutes. Bulk currency cleanup also includes error.details.preview; single-currency cleanup and language operations do not promise that field. Changed or expired previews need fresh review. No-op requests and currency cleanup with no references may succeed immediately.

Rates are positive decimal JSON strings, never numbers. conversion_rate and rate_inverse convert base currency to the selected currency; rate converts in the opposite direction. Read max_conversion_decimals and max_conversion_rate from list_currencies. Count decimal places after removing insignificant trailing zeros. Reference rates round toward six significant digits, capped at ten decimal places; large rates retain all integer digits. Automatic rates may carry more significant precision.

set_languages accepts omitted or null locales as a read. A supplied array replaces the full set and must retain the default language. Default changes do not translate source content. A successful translation reset has no data field; physical cleanup continues asynchronously. Show the returned error code, message and details unchanged.

## Product tags

Product Tag tools include limits, cursor lists (maximum 100 per page), picker search (maximum 50 suggestions), get/create/update/delete, bulk create (50 names), bulk delete (1000 IDs), and individual/batch translations. Only `name` is translatable. Tag slugs are source filter values; tags have no dedicated pages or merge tool. Large deletions detach products in background batches; review `collections_total` and the first 50 collection impacts before confirming. Staff translation tools require product access and the corresponding language-settings scope.

## Customer tax exemption and order tax

Customer tools expose `tax_exempt`, `tax_id` and `tax_id_type` on create, update and reads. Only a merchant-approved customer in an enabled exempt zone receives checkout exemption. Entering an ID alone records it and keeps tax charged. Order creation accepts `customer_tax_id` and explicit `customer_tax_exempt` staff approval, requires `idempotency_key`, and returns `tax_exemption_source` and `tax_id_state_mismatch`. Tax IDs are normalized and validated offline; no registration is checked. Invalid saved IDs are ignored at checkout; shopper-entered IDs receive field errors. CSV update previews validate the effective saved and incoming ID/type pair before approval.

Order reads retain named tax components for items, shipping, COD, checkout fees and collected-duty VAT. These amounts reconcile to `tax_total`. Refunds expose `goods_total`, `tax_total` and `components`, including quantity-zero monetary allocations. Tax comes from the original sale evidence: pending refunds reserve shares and only completed refunds reduce tax reports.

## Gift card sales and reporting

Gift card purchases create liability, so gift card lines never count as gross, net, total or product sales and are never taxed or discounted. Goods paid with a gift card count once as sales, with payment method `gift_card`; store credit uses `store_credit`. Neither tender can pay for gift card products. Gift-card-only orders count as orders but do not enter average order value: total sales divided by recognized orders with sales lines. Completed refunds to gift cards or store credit reduce sales once.

The Store API report catalog includes **Outstanding gift card balance** (`gift_card_balance`): current active, unexpired balances and period movements, separately by currency. Its table requires the currency breakdown and supports CSV exports; it does not accept comparison or sales-channel filters. Discover its measures and control constraints from the report catalog. Order tools return full receipt totals, which include gift card purchases; those totals are not sales totals. The report is available through the Store API reports endpoints; the connector's order and gift card tools retain their documented operations.

## Metafield values and translation permissions

Value translations require both owner and Languages access: read for get, write for set or clear, including product and variant values. Store values use `store:settings.metafield_definitions:read/write`; order and order-item values use `store:orders:read/write`. Orders and order items have no value translations. These tools use the existing Store API endpoints and validation, preserve omitted values, and require no confirmation token. Sharing and merchant-access restrictions still apply.

Use `list_order_metafields` / `set_order_metafield`, `list_order_item_metafields` / `set_order_item_metafield`, and `list_store_metafields` / `set_store_metafield`. Store translations use `get_store_metafield_translation` / `set_store_metafield_translation`. Existing connections need an approved access update to add Languages access; refresh tool discovery after approval.

Every owner with a set tool also has a clear tool: `delete_product_metafield`, `delete_product_variant_metafield`, `delete_collection_metafield`, `delete_category_metafield`, `delete_brand_metafield`, `delete_vendor_metafield`, `delete_page_metafield`, `delete_blog_post_metafield`, `delete_blog_category_metafield`, `delete_customer_metafield`, `delete_order_metafield`, `delete_order_item_metafield`, and `delete_store_metafield`. A clear addresses the value by namespace and key, removes the value and its translations, and keeps the definition. It needs the same write access as setting the value, takes effect immediately without a confirmation token (Store Admin clears values without a confirmation step too), and repeating it for an already-cleared value succeeds.

## Work with brands and vendors

Start with reads:

> Use Tringify to list five brands and five vendors in my connected store.

Create and update tools support names, slugs, descriptions, SEO fields, an existing Media image, and a storefront template. Updates change only supplied fields. A slug change creates a redirect unless you explicitly turn that off with `create_redirect: false`. Deletion preserves the related products and can require confirmation of the returned impact.

## Edit attributes

Read an attribute first. An update requires its exact current `revision` as `expected_revision`, its unchanged `sub_type`, and its **complete option set**. Keep the IDs and values of options you want to preserve. Options left out request removal; the service blocks removal while they are in use.

> Get attribute [ID] and show me its current options. Do not change anything yet.

After reviewing the result, describe the change you want. If another edit made the revision stale, read again and review the new state. Do not automatically overwrite it. Existing images on the same options can be preserved without Files read permission; adding or replacing an option image requires that permission.

## Upload a file

Codex needs a way to read the local file and make the upload request from the computer running it. The MCP tools handle upload preparation, validation and the resulting library record.

1. Read `get_file_limits` and `get_storage_quota` for the intended library.
2. Call `create_file_uploads` with that library and the file's exact `original_filename`, `mime_type`, and `size_bytes`. `alt_text` is optional.
3. The result contains `data.intents`. PUT the file bytes to the returned `url`, using its returned `headers`, before `expires_in` elapses. Treat that signed URL as a temporary credential; do not publish it.
4. Call `finalize_file_uploads` with the same library and returned `intent_ids`.
5. Check `get_file_upload_status` while processing. Attach the file only after its status is `ready` and the result includes the validated `file`.
6. Video and 3D previews start automatically after validation. Read `get_file` for `preview_status`; if a preview failed, call `request_file_preview` to retry it. A failed preview leaves the original file available.

Do not put binary data or base64 into MCP arguments. Starting an upload does not mean it has passed validation. Do not restart an upload just because validation is still processing.

`list_files` filters by `media_type` and `search` and orders by `sort`. Files can be renamed or have their alt text changed with `update_file`. Clearing a catalog image reference does not delete its library file. `delete_file` checks use and may require impact confirmation; a file required by another record can block deletion.

## Update permissions

Keep your existing MCP server entry and start authorization again from your client (for example, in the Codex CLI):

```sh
codex mcp login tringify
```

Use your configured server name if it differs from `tringify`. On Tringify’s approval screen, select the same store and choose the existing connection. Review the permissions marked **New permission** and any access that will be removed, then select **Update access**. If several connections match, select the one you intend to update; **Create a separate connection** is a separate choice.

Your current connection keeps working until your client completes the authorization. The connection keeps its ID, its old credentials stop working, and the client receives replacement credentials. Cancelling or abandoning approval leaves existing access unchanged. Refresh the connection or start a new conversation to load the updated tools.

The tool must request the additional scopes, and your current store role must allow them. An expired or disconnected connection needs a new authorization. **Accounts → Connected Tools → Update access** also explains these steps. You do not need to disconnect first.

## Audit logs

Audited changes identify the user who authorized the connection. The store audit log shows that account’s email in **User**, **API** as the source, and **Connected tool: <client name>** for the connected client. A staff member’s connection records that staff member, not the store owner.

File uploads retain the same user and tool attribution. The usual resource audit details apply, such as the affected record and recorded changes. Reading data does not create a mutation audit entry.

## Manage or remove the connection

Open [Connected tools](https://accounts.tringify.com/manage/connected-tools) in Tringify Accounts to review or disconnect access. Store owners can also disconnect their team's connections for that store. Removing a team member or their permissions changes what the connection can do.

To remove the local Codex entry as well:

```sh
codex mcp remove tringify
```

Remove access in Tringify Accounts first. Removing a local configuration entry should not be treated as proof of server-side revocation. To connect to another store, disconnect and authorize a new connection for that store.

## Troubleshooting

- **Authentication does not finish:** complete the browser flow on the computer running your MCP client. Use the exact server URL above, without a trailing slash. If the approval expired, start a new sign-in.
- **No tools appear:** approve product read or write access as needed. A connection with only `connection:read` has no tag tools. Use Update access to approve missing permissions; refresh cannot add permissions. Reload the connection or start a new conversation after setup.
- **A tool returns insufficient access:** check both the connection's approved scopes and your current store permissions. A tool listed earlier can become unavailable if your access changes.
- **Sign-in is required again:** reconnect through your MCP client. Disconnecting a tool, removed membership, expired access, and token rotation failures can require a fresh sign-in.
- **The store is not listed:** use the Tringify account with access to that store and check whether the store and subscription are active.

When reporting a problem, include your MCP client name and version, the failing step, and the returned error code. Never include access tokens, refresh tokens, authorization codes, cookies, or private callback URLs containing codes.

## Reference and updates

- [Build an MCP client](https://dev-docs.tringify.com/apps/connectors/oauth)
- [Codex MCP documentation](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
- [Changelog](CHANGELOG.md)

This repository contains connection instructions and configuration examples. The service runs at the hosted URL above.
