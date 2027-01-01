# Changelog

## Support cases in parts (2 January 2027)

- The list of a store's support cases uses a cursor: pass `next_cursor` as `cursor`. Page numbers are gone.
- A case brings its newest messages. While `older_before` is set there are older ones: pass it as `before`.

## Online Store recommendations (31 December 2026)

- Read current revisions before replacing settings, rules or a product’s pins. Settings and rules can be saved in one call.
- Curated product lists use cursors. Exclusions use page numbers and support title and slug search. Existing MCP permission names stay the same.
- Attribute usage now reports recommendation rules that prevent deletion.

## Catalog reference and review invitations (31 December 2026)

- The product lists and picker searches now explain their separate paging controls. Filter source offsets start at zero, and an explicit page size must be positive.
- Gift Card product requests use `limit`. A scheduled card is activated when you clear its delivery schedule. Cancelling a card ends code recovery on an issuance retry. Manual and imported cards show the issue reason in the opening balance movement.
- Review invitations keep their eligible product selection. Test invitations never verify a purchase. Review import previews identify duplicated or blank columns, including multiple names for the photo column.

## Reviews and Gift Cards (31 December 2026)

- Review lists accept page sizes from 1 to 100. Follow the cursor even when the count is capped. Order numbers and order IDs require Orders read access. Bulk selections exclude reviews imported after the operation starts, even if the CSV gives them earlier dates.
- Simultaneous retries of a manual issue with the same details and key return the same card. Retrying a balance change cannot apply it twice. A changed request needs a new key.
- Gift Card limits support a specific currency or all enabled currencies. Search treats punctuation literally. Card histories have separate cursors and accept page sizes from 1 to 50.
- The Gift Card guide distinguishes product permissions from issued card permissions and explains how to change checkout acceptance without replacing other settings.

## Collections and item previews (31 December 2026)

- Collection and rule edits require the current collection revision. Bulk changes require explicit visibility and report the number changed. Deletion confirmations cover the reviewed dependencies and selection.
- Ten item types support private saved previews and previews of unsaved edits. Sharing, revoking and discarding are explicit actions. Collection previews include proposed rules and pins.
- The inventory distinguishes ordinary resource translations from metafield translations and lists the additional permission required to share a preview.

## Filters, sorting and search (31 December 2026)

- Filter label tools follow Products access. Filter sources and rebuild jobs document how to request the next page.
- Sorting lists the languages available for custom names. Both sorting tools use the store’s default language for language names when `locale` is omitted or blank. Saving requires a revision, at least one sort and an explicit visibility choice for each entry.
- Synonym edits and deletions require the group revision. Bulk deletion uses `groups` with an ID and revision per entry and reports changed groups in `failed`.

## Every product to fix for duties (30 December 2026)

- New: `list_duty_health_products` lists the products behind a duty health count, for one problem and, with `rule_id`, one destination.
- `health_market_duty_country_rule` returns numbers for `missing_origin`, `missing_hs_code`, `missing_rate` and `missing_weight`, and the same four for the whole catalog in `totals`. It no longer returns example items.

## Ship from another location (29 December 2026)

- New: `list_fulfillment_orders_locations` lists where a fulfillment order can ship from instead, with the stock at each location, and `move_fulfillment_orders` moves it, or some of its items.

## One list of order rules (28 December 2026)

- Removed `list_market_cod_rules`, `create_market_cod_rule`, `update_market_cod_rule` and `delete_market_cod_rule`, and `show_when` on `update_market_payment_provider`. A market's order rules decide which payment methods checkout offers.
- An order rule's action `require_prepaid` is now `hide_methods`, with `hidden_methods`: `cod` or a payment provider's `binding_id`. Later rules are still checked.
- `order_value` replaces `order_total`: the products after discounts, in the order's own currency. Send `amounts` with one amount for every currency the market sells in.
- New condition fields `delivery_country`, `product`, `collection` and `customer_tag`, and the operators `not_in_list`, `not_equals` and `not_contains`.
- `list_order_rules` returns `fields`, `currencies` and `payment_methods`.
- Deleting a tag, brand, vendor or category no longer removes payment rules: the confirmation's `order_rules` lists the rules with a condition that stops matching.

## One name for each file library (27 December 2026)

- The file tools' `library` is `media`, `site_assets` or `content_studio` (was `content_assets`), and `save_to` takes the same names (was `upload`, `site_asset`, `content_asset`).
- Files and crop jobs name their `library`, where they had `type` and `file_type`. The Store API uses the same names, and its file list filters by `media_type`.
- An image's `thumbnail_display_url` is a copy at most 640 pixels wide, and every file's `url` is on the store's own domain.
- `view_images` shows Content Studio images again.

## Exchanges removed; returns are for a refund (27 December 2026)

- Removed `get_exchanges_settings` and `update_exchanges_settings`.
- `create_order_return` no longer takes `kind` or an exchange line's `exchange_product_id` and `exchange_variant_id`, `list_returns` has no `kind` filter, and `close_return` no longer takes `refund_instead`.
- `list_orders` filters `returns` by return states only (`return_requested` to `return_closed`, and `return_partial`).
- `create_order_fulfillment` no longer takes `delivery_issue_actions`.
- Order and customer rules no longer count returned shipments, exchanges or chargebacks. The number of returns stays.

## Returned shipments and delivery issues removed (27 December 2026)

- Removed `get_returned_shipment_settings`, `update_returned_shipment_settings`, `get_delivery_issue_settings`, `update_delivery_issue_settings`, `list_rtos`, `get_rto`, `get_rto_report`, `refund_rto`, `reship_rto`, `close_rto_undelivered`, `close_rto`, `customer_choice_rtos`, `list_order_delivery_issues`, `answer_order_delivery_issues`, `resolve_order_delivery_issues` and `list_delivery_issues`.
- Every page of `get_customer_group_membership_snapshot` carries the `revision` the read started at. Customers can join or leave while you read: finish the pages, then apply `list_customer_group_membership_changes` after that revision. The error `CUSTOMER_GROUP_MEMBERSHIP_RESTART_REQUIRED` is gone.
- `create_webhook_endpoint` and `update_webhook_endpoint` need at least one event; endpoints no longer receive Customer Group membership.

## Store pickup and price on request removed (27 December 2026)

- Locations have no pickup settings: `offers_pickup`, `pickup_ready_in`, `pickup_instructions`, `pickup_hours` and `pickup_stocked_only` are gone from `list_locations`, `create_location` and `update_location`. A location's translations hold its name.
- Orders are always delivered: `create_order` no longer takes `pickup_location_id`, `list_orders` no longer filters by `delivery_method` or `pickup_location_id`, and orders carry no `pickup_location`.
- `update_fulfillment_status` no longer takes `ready_for_pickup`, `picked_up`, `pickup_code` or `collected_without_code_reason`.
- Order settings have no `pay_at_pickup` or `pickup_code_required`, and the payment method `pay_at_pickup` is gone.
- The Ready for Pickup and Picked Up customer emails and texts are gone.
- Returns no longer use `shipping_mode` `in_store`. A courier collecting a return (`pickup`) works as before.
- Products have no `price_on_request`, and storefronts no selling mode: `get_storefront_selling_mode` and `update_storefront_selling_mode` are gone.
- The tool list names 25 tools it had left out, among them order statuses, blocked shoppers, customer notifications, message channels, test phones and Tringify Intelligence.

## Alt text with your own AI, and AI media tools removed (27 December 2026)

- `list_files` takes `alt`: `missing` lists only images without alt text.
- `view_images` returns up to 10 images as pictures your assistant can look at.
- `set_files_alt_text` saves up to 200 alt texts in one call and answers for each file.
- Removed AI image and video generation, AI edits, background removal, reframe and generated alt text: `generate_image`, `estimate_image_generation`, `edit_image`, `estimate_image_edit`, `remove_background`, `estimate_background_removal`, `reframe_image`, `estimate_image_reframe`, `get_image_subject`, `generate_video`, `estimate_video_generation`, `get_video_generation`, `list_file_videos`, `create_alt_text_job`, `estimate_alt_text_job`, `get_alt_text_job` and `cancel_alt_text_job`. The `store:ai.image_generation:write` permission is gone.
- Removed the Ad assets library (`library: "ad_assets"`).

## Clearer tool names and allowed values (25 December 2026)

- Ten tools have corrected names. Reconnect to load them:
  - `bulk_delete_social_postss` is now `bulk_delete_social_posts`
  - `list_file_videoss` is now `list_file_videos`
  - `list_integrationss` is now `list_integrations`
  - `list_inventory_commitment_activitys` is now `list_inventory_commitment_activities`
  - `list_inventory_group_commitment_activitys` is now `list_inventory_group_commitment_activities`
  - `list_inventory_low_stocks` is now `list_inventory_low_stock`
  - `list_location_fulfillment_providerss` is now `list_location_fulfillment_providers`
  - `list_product_deleteds` is now `list_deleted_products`
  - `list_social_postss` is now `list_social_posts`
  - `list_variant_deleteds` is now `list_deleted_variants`
- Tools list the allowed values of the fields they send in the request body, such as `action`, `status`, `save_to` and `aspect_ratio`, as an `enum`.
- `request_verification_code` has a shorter description and lists its actions and target types as an `enum`.

## Find a DNS zone by domain (25 December 2026)

- `list_dns_zones` takes `search`, as `list_domains` does.
- The README lists the Domains and DNS tools.
- `delete_domain` refuses a missing or wrong code with `DANGEROUS_CODE_REQUIRED` or `DANGEROUS_CODE_INVALID`, as every other tool that takes `otp_code`.

## Order rules with alternatives, and order holds (24 December 2026)

- An order rule takes `groups` instead of `conditions`: every condition in a group must match, and one matching group is enough. A rule holds up to 5 groups and 10 conditions in all. `list_order_rules` returns `max_groups` and `max_conditions`.
- `preview_order_rule` counts how many of a market's last 100 orders a draft rule would have matched. It saves nothing.
- Order rules and the block list also check orders created by an app that isn't a sales channel. `create_order` from such an app can be refused with `CHECKOUT_PROTECTION_REFUSED` or `CHECKOUT_PROTECTION_PREPAID_REQUIRED`, or the order can start on hold. An order the app adds as already shipped isn't checked.
- `list_order_holds` and `release_order_hold` replace `approve_held_order` and `cancel_held_order`. An order goes on hold only as it is created, by an order rule or by the sales channel that brings it. To cancel a held order, use `cancel_order`.
- The block list takes `email_domain` entries, which cover a domain and its subdomains. Order rules can also read `customer_return_count`, `customer_exchange_count`, `customer_chargeback_count`, `customer_cancel_count`, `is_disposable_email` and `ip_country_differs`, and automatic customer groups `returns_count`, `exchanges_count` and `chargebacks_count`.
- A block list entry's `effect` can be `hold`: the shopper can order, and the order is created on hold. When several entries match, `refuse` wins, then `prepaid_only`, then `hold`.
- Only test orders and imported orders can be deleted.
- `list_orders` rows carry `imported`.
- `bulk_update_blocked_shoppers` sets the checkout effect of many block list entries. It and `bulk_unblock_shoppers` take `ids`, or `matching` with the list's own filters (`kind`, `search`, `surface`, `added_from`, `effect`, `expiry`); `matching` replaces `all` and `kind`.
- Block list entries carry `added_from` (`type`, `id` and `label`): by hand, an order, a customer, an import, an app, or a comment, review or message marked as spam. It replaces `source_surface` and `source_id`. A page holds up to 500 entries.
- Order settings carry `pay_at_pickup`: checkout offers Pay at pickup on pickup orders, separately from cash on delivery. An order rule's `payment_method` can be `pay_at_pickup`.
- `list_orders` rows carry `can_cancel` and `can_create_refund`.
- A pickup order's items are returned and exchanged at the store: `create_order_return` uses `shipping_mode` `in_store` for them, and a customer's own request is refused with `RETURN_IN_STORE_ONLY`. Its fulfillment orders have `package_snapshot.status` `not_shipped`.
- A pickup order paid in cash when it is collected has the payment method `pay_at_pickup` (it read `cod`); filter orders by it with `payment_method`.
- When the fulfillment app handling an order can't take changes (`accepts_edits` false on the fulfillment order in `get_order`), `apply_order_edit` is refused with `ORDER_EDIT_FULFILLMENT_LOCKED` and `refund_order` for part of its unshipped items with `ORDER_REFUND_FULFILLMENT_LOCKED`.
- `get_order_refund_options` lines carry `already_restocked_quantity`: units a return already put back in stock. `refund_order` never adds them again.
- A return whose items were refunded on the order stays open while they can still arrive; `receive_return` then restocks and closes it without a second refund.
- The [tool inventory](docs/catalog-tools.md) lists `list_email_history` and `get_email_statistics` again. With `docs/tool-catalog.json` it lists all 1,144 tools.

## Orders: customer messages, account and who ships (23 December 2026)

- `create_order` takes `notify_customer` (default `false`): whether Tringify messages the order's customer, from Order Placed to shipping, returns and refunds. It replaces `order_confirmation`. `show_in_customer_account` defaults to `true`.
- `update_order` changes both on an existing order, for messages from then on. A sales channel's order can't be changed: the channel handles its buyer.
- Orders carry `external_checkout` (a sales channel created it; replaces `checkout_mode`), `notify_customer`, `show_in_customer_account`, `fulfillment_mode` (`merchant`, `channel` or `channel_pickup`) and `ship_by`.
- `list_orders` filters by `notify_customer` and `fulfillment_mode` and sorts by `ship_by`.
- The [tool inventory](docs/catalog-tools.md) and `docs/tool-catalog.json` list all 1,137 tools.

## Message template lists are light (22 December 2026)

- `list_message_templates` and `list_message_template_types` no longer carry each row's `data_schema`, which made them too large to return. Read one template with `get_message_template` for its schema, or pass `include: data_schema`.
- Both take `channel`, `type`, `limit` (1 to 100, default 25) and `page`, and return `total`.

## Customer messages, Content Studio and Integrations permissions (22 December 2026)

- Email Marketing is now three permissions. **Customer messages** (`customer_messages`): customer emails and their design, email history, SMS and WhatsApp channels, templates and history, and customer notification settings. **Marketing** (`marketing`): campaigns, the campaign library, cart links and Ad assets. **Content Studio** (`content_studio`): social posts and the Content Studio library. Each tool asks for its own one.
- **Integrations** (`settings.integrations`) now covers support email too: `get_inbox_email` and `update_inbox_email` ask for it, and `list_integrations` returns every integration with it.
- File tools for the Content Studio library ask for Content Studio; Ad assets stay with Marketing.
- Connections approved before keep what they could do: they hold the new permissions too.

## Headless permission (22 December 2026)

- Headless storefront tools (`list_headless_storefronts`, `get_headless_storefront`, `create_headless_storefront`, `update_headless_storefront`, `delete_headless_storefront`, `create_headless_key`, `revoke_headless_key`, `get_headless_key_usage`) now ask for the Headless permission (`settings.headless`) instead of Storefronts. The Store API scopes stay `read_headless` and `write_headless`.
- The `read_translations` and `write_translations` scopes are described as what they cover: the stores languages, and the translations of every resource, each with that resources own scope.

## Inbox email: only forwarded email is kept (21 December 2026)

- A new email reaches the Inbox only when the store's support mailbox forwarded it (Gmail, Google Workspace or Microsoft 365 forwarding from the support address). Replies to emails sent from the Inbox are always kept. Anything else is held as spam without its attachments, up to 200 a day, and dropped after that. Nothing is bounced.
- `update_inbox_email` no longer takes `forwarded_only`, and `get_inbox_email` no longer returns it.
- `get_inbox_email` returns `support_address_required` (no support address is set, so new email is held as spam) and `held_today` (new emails held today).

## Integrations: two more statuses (21 December 2026)

- `list_integrations` can return `quiet` (support email worked, but no forwarded email has arrived for 30 days; check forwarding) and `plan_required` (the store’s plan doesn’t include the integration; its `action` is `upgrade`).
- `needs_reconnect` is labelled "Reconnect needed".
- A Facebook Page and its Instagram account connect to one store at a time.

## Inbox: email only (21 December 2026)

- The Inbox holds email and contact-form messages only: Instagram and Messenger conversations are removed. `list_inbox_messages` no longer takes a `channel` filter, and `channel` is `email` or `contact_form`.
- Removed from conversations: `reply_window_ends_at` and `contact_avatar_url`. `can_reply` now says whether the conversation has an email address a reply can go to.
- `reply_to_inbox_message` replies by email only; `INBOX_REPLY_PERSON_ONLY` and the Instagram and Messenger attachment limits are removed, and `get_inbox_limits` no longer returns them.
- The `direct_messages/create` webhook topic covers email and contact-form messages.
- The tool inventory now lists package profiles and rules, exchange settings, metaobject definition translations, content checks, integrations, `preview_product` and `preview_order_number`.

## Image jobs are crop jobs; product shots removed (19 December 2026)

- `create_image_job` and `estimate_image_job` take one action, `crop`: one rectangle per image in `crops`. A crop job costs no AI credits, and the job no longer reports `credits_per_image`, `credits_used` or an estimate `cost`.
- Removed product shots: the `product_shot` job action, `product_shot_scenes_file`, `list_product_shot_recent_scenes` and `remove_product_shot_recent_scene`, and the `product_shot_*` fields of `get_file_limits`.
- Removed the `remove_background`, `edit`, `reframe` and `slideshow` job actions, and `{file_id, trim: true}` items in crop jobs. Edit, remove the background of, reframe or trim one image at a time with `edit_image`, `remove_background`, `reframe_image` and `crop_image`.
- `generate_image` and `estimate_image_generation` no longer take `reference_file_ids`, and `image_actions` no longer lists `reference` or `slideshow`. `get_file_limits` no longer returns `image_reference_max` or the `image_slideshow_*` fields.

## Inbox: last-activity dates and long conversations — 17 December 2026

- `list_inbox_messages` takes `date_from` and `date_to` (`YYYY-MM-DD`, days in the store's time zone, both included) to list conversations by the date of their last message; an invalid date, or `date_to` before `date_from`, is refused with `INVALID_INPUT`.
- `get_inbox_message` returns a conversation's latest 500 messages (oldest first) and `older_messages: true` when it has more.
- `get_inbox_message` takes `before` (a message id in the conversation) for the 500 messages before it, so a long conversation can be read in full; `older_messages` again says whether more remain.

## Headless key usage: custom date range — 17 December 2026

- `get_headless_key_usage` takes `from` and `to` (`YYYY-MM-DD`, days in the store's time zone within the last 90) for a custom range; `days` (7, 30 or 90) is no longer required. A range that is not two such days with `from` on or before `to` is refused with `HEADLESS_USAGE_RANGE_INVALID`.

## Returned shipments: search, filters and resends — 14 December 2026

- `list_rtos` takes `q` (order, shipment or tracking number, or the customer's name or email), `resolution` and `customer_fault`.
- Returned shipments carry `customer_id`, `customer_phone`, `order_placed_at`, `delivery_attempts`, `delivery_choice`, `resend` and `refund_amount`.
- `customer_fault` starts true only when a delivery attempt failed first; `close_rto` can set it either way.
- `reship_rto` sends the units again in a new fulfillment order (`resend_of_fulfillment_order_id`, with the customer's `delivery_corrections`) instead of reopening the old one; a fulfillment order left with nothing to send becomes `returned`.

## Customer cancellation simplified — 14 December 2026

- `update_order_cancellation_settings` takes `enabled`, `window_hours` (null removes the time limit) and `refund_to` (`original_payment` or `store_credit`). A customer's cancellation happens at once, and never once a parcel has left. Rules, market rules, reasons, the per-customer limit and requests are gone.
- Removed `delete_order_cancellation_market_rules`, `list_order_cancellation_requests`, `get_order_cancellation_request`, `approve_order_cancellation_request` and `decline_order_cancellation_request`.

## Returned shipment settings simplified — 13 December 2026

- `update_returned_shipment_settings` takes `mode` (`merchant`: shipments wait for you; `refund`: refunded automatically; `customer`: the customer chooses to have it sent again or refunded), `no_answer` (with `customer`, what happens when they don't answer: `merchant` or `refund`), `decision_hours`, `refund_method` (`original_payment` or `store_credit`; every refund goes there), `keep_shipping` and `restock`. `customer_answers`, `default_action` and `reship_enabled` are gone, and `customer_choice` is no longer a refund destination.
- Removed `get_undelivered_shipment_settings` and `update_undelivered_shipment_settings`: `restock` in returned shipment settings also covers an order closed as undelivered.
- A cash-on-delivery order's delivery problem only offers another attempt.

## Delivery problems: mark as handled — 13 December 2026

- `resolve_order_delivery_issues` closes a delivery problem whose courier takes no customer answers (`handle_with_courier`) once you sorted it out with the courier. One waiting for the customer is answered for them with `answer_order_delivery_issues`.
- Delivery problems carry `offer` (what can be answered now), `dates` (the days that can be asked for, with a `label`) and `limits` (the longest phone, address line and note).

## Request a review from an order — 13 December 2026

- `request_order_review` asks an order's customer to review what was delivered, on top of the automatic request after delivery. It takes `send_without_consent` and `idempotency_key`. The email needs the customer's marketing email consent; `send_without_consent` sends it to a customer who never agreed (never to one who unsubscribed), with its own unsubscribe link. A request can go 7 days after the last one, 3 times per order.
- Orders carry `review_requests` (whether a review can be requested now, why not, and the consent per channel) and `customer_summary` (marketing consent, account, orders, total spent and Store Credit of the order's customer).

## Repeat customer on orders — 11 December 2026

- Orders carry `repeat_customer`: true when the order's customer placed an earlier order that counts as a sale (paid, or cash on delivery once placed; not cancelled, not a test order). A checkout left unpaid never counts.
- `list_orders` takes `repeat_customer` (`true` or `false`) to list only repeat customers' orders, or the rest.

## AI Studio and Product Studio removed — 11 December 2026

- Removed the 12 AI Studio tools (`get_ai_studio_limits`, `scan_ai_studio_seo` and the `*_ai_studio_job*` tools) and the 15 Product Studio tools (`get_product_studio_contract` and the `*_product_studio_*` blueprint, design and job tools). Both features are gone; the other AI tools (image generation and edits, product shots, alt text, translations) are unchanged.
- File type `product_studio_design` no longer exists.

## Headless storefront tools — 11 December 2026

- Added `list_headless_storefronts`, `get_headless_storefront`, `create_headless_storefront`, `update_headless_storefront` and `delete_headless_storefront` (`store:online_store.storefronts:read` / `write`): the store's headless storefronts, each its own sales channel, with their allowed origins and keys.
- Added `create_headless_key` and `revoke_headless_key`: a storefront key (`kind: public`, `tfpk_`) for browser and app code, or a server key (`kind: private`, `tfsk_`), whose token is returned only once. A revoked key is refused within about 10 seconds.
- Added `get_headless_key_usage`: each key's requests per day over 7, 30 or 90 days, on the store's calendar days.

## Consent banner and general settings tools — 10 December 2026

- Added `get_consent_banner`, `get_consent_banner_limits` and `update_consent_banner` (`store:settings.compliance:read` / `write`): read and replace the store-wide consent banner, whether it is on, `show_to` (`all` or `selected_countries`) and `countries`. `get_consent_banner` also reports whether the privacy and cookie policies are published with content, which turning the banner on requires. Send `expected_revision` to refuse a change made in between.
- Listed `get_general_settings`, `get_general_settings_limits` and `update_general_settings` (`store:settings.general:read` / `write`) in the tool inventory.

## Email history search — 9 December 2026

- `list_email_history` and `get_email_statistics` take `search`: part of the recipient address or the subject, any case.
- Each `list_email_history` page also carries `total` (the sends every filter matches), `status_counts` (sends per status for the other filters), `page_size_options` and `search_max_length`.

## Product shots straight to a product; Stop — 9 December 2026

- `create_image_job` and `estimate_image_job` take `add_to_product_id` for a `product_shot` job: each finished shot is added to that product's images at once. Leave it out to review the shots first and add the ones you keep with `update_product`.
- `cancel_image_job` stops a job at once: images already finished are kept, and an image still being made is skipped with `error_code` `cancelled`, saved nowhere and not charged.

## Product Studio: designs, blueprints and product jobs — 9 December 2026

- Fifteen Product Studio tools: `get_product_studio_contract` (every option, limit and price), blueprint list, get, create, update and delete, design list, get, add (from uploads with type `product_studio_design`, or PNG and JPEG images from Media and Site assets) and delete, and job estimate, create, list, get and cancel.
- A design is a private print file: it has no public URL. Read it with `get_file` for a short-lived download link.
- `create_product_studio_job` generates designs, or creates products from a blueprint with template mockups (free), optional AI lifestyle photos and text written from the mockup. New designs cost 1.5 AI credits (3 in HD), lifestyle photos the same, each product's text 0.1. It needs `store:ai.image_generation:write`, `max_credits` and an idempotency key.

## AI Studio: SEO and product descriptions — 9 December 2026

- `scan_ai_studio_seo` counts missing and weak SEO titles, meta descriptions, list-page social sharing text and image alt text per resource type. `get_ai_studio_limits` gives the choices, sizes and price.
- `estimate_ai_studio_job` counts and prices a job; `create_ai_studio_job` writes a sample of 3 for review; `list_ai_studio_job_items` shows each field's current value beside the AI copy; `generate_ai_studio_job` writes the rest; `update_ai_studio_job_items` leaves items out; `apply_ai_studio_job` writes them to the store as a batch and `undo_ai_studio_job` puts the newest batch back. `get_ai_studio_job`, `list_ai_studio_jobs` and `cancel_ai_studio_job` follow and stop jobs.
- Each written item costs 0.1 AI credits; failed items and applying or undoing cost nothing. Spending tools take `max_credits` and need `store:ai.image_generation:write`.

## Delete every matching blog category, author, menu or custom content type — 9 December 2026

- Blog categories, blog authors, menus and custom content types get background bulk operations, like pages and blog tags: `create_blog_category_bulk_operation`, `create_blog_author_bulk_operation`, `create_menu_bulk_operation` and `create_metaobject_definition_bulk_operation`, each with `get_`, `cancel_` and `acknowledge_` tools. The only action is `delete`.
- Categories take `params.reassign_to_category_id` or `params.remove_from_posts`; a category with posts and neither choice is reported in `failures` with `BLOG_CATEGORY_HAS_POSTS` while the others are deleted. Authors take `params.reassign_to_author_id`, required when any selected author has posts (`BLOG_AUTHOR_BULK_REASSIGN_REQUIRED`).
- Menus and custom content types filter by `search` or by `ids` (at most 100). A custom content type that still has entries, belongs to an app, or that a field points to is reported in `failures` with its reason.
- Each failure's `reason` now reads in full, with its count or name.

## Delete every matching brand, vendor, tag, category or attribute — 9 December 2026

- `create_brand_bulk_operation`, `create_vendor_bulk_operation`, `create_tag_bulk_operation`, `create_category_bulk_operation` and `create_attribute_bulk_operation` delete every item matching a list filter in the background, with `action` `delete`: `search` for brands, vendors and tags; `search`, `parent_id`, `ancestor_id`, `has_children` and `has_images` for categories; `search`, `sub_type` and `in_use` for attributes. The first request asks for one confirmation covering the whole selection when anything else changes (products, collection rules, cash on delivery rules, subcategories, discounts, menu links, theme places); attributes need none. Each step deletes as the list's bulk delete does.
- `get_*_bulk_operation` (an operation id or `current`), `cancel_*_bulk_operation` and `acknowledge_*_bulk_operation` follow, stop and dismiss it, like the content lists' bulk operations. Failed items carry integer ids. All use `store:products:write`.

## Policy version history and comment sorting — 9 December 2026

- `list_policy_revisions` lists a policy's saved versions, newest first: every save that changes its title or content, including a restore, with `author_name`, `created_at` in the store's time zone, `content_hash` and `matches_current`. The newest 100 are kept. `get_policy_revision` reads one with its `content`; to restore it, call `update_policy` with its `title` and `content` and the current `expected_revision`. Both use `store:pages:read`.
- `list_blog_comments` takes `sort_by` (`created_at`) and `sort_direction` (`desc`, newest first, the default, or `asc`). `get_blog_comment_counts` takes `post_id` and `search` to count only the comments that list would show.
- Changing the slug of a draft page or a draft, scheduled or archived blog post no longer creates a redirect: only a published item had a public old address.

## Product shots: transparent background, style and recent scenes — 9 December 2026

- `create_image_job` and `estimate_image_job` with `action` `product_shot` take the `transparent_background` scene, a PNG cut-out of the product. A shot that comes back without a transparent background fails with `error_code` `not_transparent` and costs nothing.
- `mood` (`clean_studio`, `warm_natural` or `minimal`) and `brand_colors` (up to 3 `#RRGGBB` colours) style the scene around the product; the product keeps its own colours. An invalid value returns `STORAGE_PRODUCT_SHOT_STYLE_INVALID`.
- The store's own scenes are kept, the latest 6: `list_product_shot_recent_scenes` lists them and `remove_product_shot_recent_scene` removes one. Both use `store:ai.image_generation:write` and charge nothing.
- To review shots before they reach a live product, leave out `add_to_product_id` and add the shots the merchant keeps with `update_product`.
- The inventory also lists the storefront selling mode and app links tools.

## Partner review edits — 1 December 2026

- `update_partner_review` edits stay instant and public. Each real edit is kept as the review's next version: `version` goes up, `edited_at` is set, the partner is told and the public listing shows the review as edited. A request that changes nothing returns the review as it is.
- A review Tringify has hidden can't be edited (`PARTNER_REVIEW_HIDDEN_LOCKED`; `can_edit` is false and `edit_blocked_reason` says why). It can still be deleted.
- Reviews carry `created_display` and `edited_display`, written in the store's time zone; a `reply` with `earlier_version` true answered a version before the current one.

## Partner reviews — 30 November 2026

- `list_partner_reviews` lists the partner organizations that handed the store over or worked on it as collaborators, current and past, with whether each can be reviewed and the store's review of it.
- `create_partner_review`, `update_partner_review` and `delete_partner_review` write, change and remove the store owner's review: 1 to 5 stars and 10 to 2,000 characters, optionally signed with the store's name. Reviews appear on the partner's Partner Directory listing at once.
- Only the store owner can review partners (`PARTNER_REVIEW_OWNER_ONLY`). They use `store:reviews:read` and `store:reviews:write`.

## Customer addresses, privacy requests and journey — 29 November 2026

- Customer addresses: `list_customer_addresses`, `get_customer_address`, `create_customer_address`, `update_customer_address`, `set_default_customer_address` and `delete_customer_address`. Addresses follow their country's address rules; one default per address type. Changes send the `customer_addresses/create`, `customer_addresses/update` and `customer_addresses/delete` webhooks.
- Privacy requests: `get_privacy_request_limits`, `list_privacy_requests`, `get_privacy_request` (history in `events`; an approved deletion that cannot run yet is `processing` with `waiting`: `reason`, `reason_display`, `since` and, for `open_orders`, the open orders), `record_privacy_request`, `approve_privacy_request`, `decline_privacy_request`, `extend_privacy_request`, `hold_privacy_request` and `release_privacy_request_hold`. They use `store:customers:read` and `store:customers:write`.
- `list_customer_journey` reads a customer's timeline. `update_customer_store_credit_settings` replaces the Store Credit checkout policy.
- `list_customers` filters by `rto_count_min` and `rto_count_max` and sorts by `rto_desc` and `rto_asc`; customers carry `email_verified_at` and `last_login_at`.

## Resend the Order Placed notification — 29 November 2026

- `resend_order_confirmation` sends an order's Order Placed email or message to its own customer again, with the store's current Order Placed email or message. It takes `email`, `message` (at least one true) and `idempotency_key`.
- Only orders that are sales, not cancelled and not imported, from a channel that allows contacting the customer, can be resent; each requested channel must be on in customer notification settings and have an address, and a message needs a ready SMS or WhatsApp channel. Refusals are `ORDER_CONFIRMATION_RESEND_UNAVAILABLE` with `error.details.reason` (`not_a_sale`, `cancelled`, `imported`, `channel_forbids`, `notification_disabled`, `no_email`, `no_phone`, `message_channel_not_ready`, `test_order_contact`).
- Each channel can be resent once every 5 minutes (`ORDER_CONFIRMATION_RESEND_TOO_SOON`, `error.details.retry_after`) and an order 10 times (`ORDER_CONFIRMATION_RESEND_LIMIT`).
- `get_order` returns `confirmation_resends`: `count`, `max`, `remaining`, `last_at`, `next_available_at`, and per channel (`email`, `message`) `available`, `reason`, `reason_display`, `last_at` and `next_available_at`.

## Returns and exchanges — 29 November 2026

- Returns are back: `get_return_settings`, `update_return_settings`, `list_returns`, `get_return`, `list_order_returns`, `create_order_return`, `create_return`, `approve_return`, `mark_return_in_transit`, `decline_return`, `receive_return` and `close_return`.
- A return can come back by courier pickup (`pickup`) or prepaid return label (`return_label`) when the fulfillment app that delivered the order arranges it and the store allows it (`allow_pickup`, `allow_return_label`). The app books it; `booking_status`, `booking_error`, `return_label_url`, `return_qr_url` and `label_expires_at` report the booking. A failed booking is handled with `retry_return_booking` or `switch_return_to_self_ship`.
- `update_return_settings` changes only the fields sent, and `return_address` set to null clears it. Request bodies with trailing data are refused.
- An exchange's replacement shipment is numbered after its order (`1022-EX1`).
- `get_storefront_page_seo_limits` reads the storefront page SEO limits.

## No cancellation fee — 29 November 2026

- `get_order_cancellation_settings` and `update_order_cancellation_settings` no longer carry a cancellation fee (`fee_type`, `fee_amount`, `fee_percent`, `fee_free_hours`, `clear_fee_free_hours`) or a channel choice (`channels`, `channel_options`). Customers can cancel only orders placed on the Online Store, a headless storefront or through an AI agent.
- Cancellation requests no longer carry `fee_amount` or `currency`.

## Failed deliveries offer only what the courier takes — 28 November 2026

- Delivery issues carry `actions`: what the shipment's courier takes after a failed delivery attempt, as its fulfillment app declares it (`reattempt` with `date.max_days_ahead`, `phone`, `address_lines` and `note`, and `return`). `answer_order_delivery_issues` accepts only those, within the store's Delivery issues settings; anything else is refused with `RTO_CHOICE_UNAVAILABLE` and `error.details.field`.
- `choice` is `reattempt` or `return` (it was `cancel`). `reattempt_on` is sent only when the courier takes a day, up to `max_days_ahead` days ahead.
- A shipment whose courier takes nothing (fulfilled by the merchant, or by an app that declares nothing) opens its issue as `handle_with_courier`, with `answer_by` null: the customer is offered nothing. `list_delivery_issues` filters by it and `counts.handle_with_courier` counts it.
- An answer is a request: `forwarding` is `sending` until the shipment's app reports what the courier said, then `accepted` or `rejected` (with `forwarding_message`), or `unconfirmed` after an hour without a report.
- `list_delivery_issues` lists the store's delivery issues with `total`, `has_previous`/`previous_cursor` and `limits`.
- Order notes: `list_order_notes`, `add_order_note`, `update_order_note` and `delete_order_note`. `list_orderable_countries` lists the countries an order can ship to. The Returns tools are gone, as returns are.

## Three shipment settings — 28 November 2026

- Returned shipment settings are now three settings, each with its own tools: `get_delivery_issue_settings` and `update_delivery_issue_settings` (`/delivery-issues/settings`: `customer_answers`, `answer_hours`, `allow_details`, `allow_cancel`), `get_returned_shipment_settings` and `update_returned_shipment_settings` (`/returned-shipments/settings`: `customer_answers`, `decision_hours`, `default_action`, `refund_method`, `reship_enabled`, `keep_shipping`, `restock`), and `get_undelivered_shipment_settings` and `update_undelivered_shipment_settings` (`/undelivered-shipments/settings`: `restock`). `get_rto_settings` and `update_rto_settings` are gone.
- Returned shipments have their own `customer_answers`: whether a prepaid order's customer chooses on the Returned shipment and Undelivered portals. Failed deliveries follow the Delivery issues `customer_answers`.
- Closing an order as undelivered restocks by the Undelivered shipments `restock`; refunding or closing a returned shipment by the Returned shipments `restock`.
- `message_answers` is gone: the Delivery Attempt Failed and Shipment Returned messages no longer carry answer buttons. The Cash on Delivery Order Confirmation keeps its buttons.

## Trim transparent edges — 27 November 2026

- `crop_image` takes `trim` `true` without a rectangle: the image is cropped to the smallest rectangle that holds every visible pixel, cutting away transparent edges (a logo, a cut-out). It costs no AI credits and keeps the transparency. `image_actions` lists `trim` for PNG, WebP and GIF images; a JPEG has none.
- An image with no transparent edge is refused with `STORAGE_TRIM_NO_TRANSPARENT_EDGE`, a fully transparent one with `STORAGE_TRIM_EMPTY`.
- Crop jobs (`create_image_job` with `action` `crop`) take `{file_id, trim: true}` items; an image with no transparent edge is skipped.

## Orderable countries — 27 November 2026

- New `list_orderable_countries` (`GET /markets/orderable-countries`): every country an active market serves, with its `market_id`, `market_name` and the `currency_code` an order there is placed in. It needs `markets:read` or `orders:write`, so an agent that creates orders can read it without market access.
- Creating an order for a country no active market serves is refused with `MARKET_COUNTRY_NO_ACTIVE_MARKET`; `MARKET_COUNTRY_NO_CURRENCY_MAPPING` and `MARKET_COUNTRY_INVALID` are now listed on order creation too.

## Cash on delivery is zones only — 26 November 2026

- COD settings now hold `is_enabled`, `unavailable_display` and the fee waiver message only. `mode`, `fee_type`, `percent_value`, the amount maps, `tax_class_id`, `tax_code`, `confirmed` and `confirmation_token` are gone from them, with the `COD_MODE_*_WARNING` confirmations.
- Every market has a default COD zone, Everywhere, created with the market. It holds the fee and limits for every address no other zone covers, and cannot be deleted or stop being the default (`COD_ZONE_DEFAULT_DELETE_LOCKED`, `COD_ZONE_DEFAULT_UNSET_LOCKED`; `COD_ZONE_ONLY_DELETE_LOCKED` is gone).
- Zones no longer take `min_order_enabled`, `max_order_enabled`, `waive_fee_enabled`, `unavailable_display` or the fee waiver texts. An empty `min_order_amounts`, `max_order_amounts` or `waive_fee_over_amounts` is no such rule. The unavailable display and the waiver message on COD settings apply in every zone.
- The postcode check no longer answers `simple`, and currency data removal no longer reports `cod_settings_amounts`.

## Price notes are tax and duty — 26 November 2026

- Prices no longer carry a shipping note: the `PRICE_NOTE_SHIPPING` and `PRICE_NOTE_SHIPPING_FREE` Storefront Messages are gone, and `price_notes` has no `shipping` field: it holds `tax` and `duty` only.
- With `duty_collection_mode` `collect_at_checkout`, duties are collected only for a destination with an enabled duty rule in the shopper's currency. Elsewhere checkout, the order and the duty note say import duties may be due on delivery, and the order has `duty_incomplete` true.

## Refunds give discount uses back — 26 November 2026

- Discounts no longer take `refund_restores_usage`. A fully refunded order (every item a discount reduced, or the whole order) always gives that discount's use back, like a cancellation.

## Shipping is zones and methods — 26 November 2026

- `get_market_shipping_settings` and `update_market_shipping_settings` are removed, with the `shipping_settings/update` webhook. Shipping has no simple or advanced mode: every market has an Everywhere zone (its default zone) and ships through zones and methods. A new market starts with Everywhere and one free method. Free shipping from an amount is a `price` method with a paid tier from zero and a free tier from the threshold.
- Currency data removal no longer reports `shipping_settings_amounts`.

## One per-item shipping rate — 26 November 2026

- The `per_item` shipping rate type is merged into `item`: each quantity tier's price is charged for every shippable item (one tier from 0 with no upper bound is a single price per item).
- A shipping method's `show_when` countries must be in its zone; otherwise `SHIPPING_METHOD_COUNTRY_OUTSIDE_ZONE`.

## Simpler checkout fees — 26 November 2026

- Checkout fees no longer take `show_calculation`, `calculation_texts` or `counts_toward_customs_value`. A per-item or percentage fee always shows its calculation line, worded by the store's Storefront Messages; checkout fees never join the customs value duty is charged on. The `CHECKOUT_FEE_CALCULATION_*` text errors are gone.

## Duty rules apply when enabled — 26 November 2026

- `update_market` no longer takes `duties_enabled`, and markets no longer return it. An enabled duty rule estimates duties for its country; `duty_collection_mode` alone says who pays, and `collect_at_checkout` can be chosen at any time (`MARKET_DUTY_COLLECT_NEEDS_ESTIMATES` and `MARKET_DUTY_ACTIVE_DESTINATION_REQUIRED` are gone).
- Orders carry `duty_incomplete`: true when a duty rule could not price every imported item. `duty_total` leaves those items out, and the customer was told import duties may be due on delivery.

## Fewer market settings — 26 November 2026

- Part-paid cash on delivery is removed: COD settings and zones no longer take `advance_type`, `advance_amounts`, `advance_percent`, `advance_min_amounts`, `advance_max_amounts` or `advance_includes_fee`, and orders no longer carry `cod_advance_amount` or `cod_advance_paid`. Returned shipments are `cod` or `prepaid`, and closing one as undelivered refunds anything paid online (`keep_advance` is gone).
- `update_market` no longer takes `tax_basis` or `use_default_tax_class`. An order that ships is taxed at its shipping address and one that does not at its billing address; a product without a tax class always uses the market's default class.
- `get_market_customer_notes` and `update_market_customer_notes` are removed. The tax, shipping and duty sentences shoppers read are storefront messages, worded per language with the rest of the storefront.
- Orders carry `duty_statement`: who pays import duties, as checkout said it in the order's language.

## One switch for showing offers — 26 November 2026

- `create_market_discount`, `update_market_discount`, `create_market_payment_adjustment` and `update_market_payment_adjustment` take one `show_to_shoppers` in place of `show_in_cart`, `show_on_product_page` and `show_on_product_cards`. A shown discount appears on the product pages and product cards it applies to while it is for everyone; a shown code is also suggested in the cart and at checkout to shoppers it can apply to, at most `cart_max_shown` codes in priority order.
- `offer_conditions` and `offer_note` are removed: Tringify words every offer's conditions and how it applies. `offer_label` stays the only translatable offer text.
- `DISCOUNT_SHOWN_LIMIT` replaces the product page and product card limit errors; the audience errors are gone. The discount limits carry `shown_max_per_market`, `product_page_max_shown`, `product_cards_max_shown` and `cart_max_shown`.
- The `tiered` discount type is removed, with `tier_value_kind`, `tiers` and the tier limits and errors. For bigger savings on bigger orders, create one discount per level with its own `min_subtotal` and set the market's discount stacking to `single`.
- The `bundle` discount type is removed, with `bundle_value_mode`, `bundle_percentage` and `bundle_prices`. A `percentage` or `fixed_amount` discount takes `together_items` and `together_max_sets` instead: it then applies only to complete sets of those items, the percentage or amount off each set. The limits carry `supports_together` per type and `together_items_min`, `together_items_max`, `together_item_quantity_max`, `together_max_sets_min`, `together_max_sets_max` and `together_item_types`.
- `list_order_channel_prefixes` and `set_order_channel_prefix` are removed, and order settings keep only a prefix, a suffix and the next order number.

## Online payment discounts on product cards — 23 November 2026

- `create_market_payment_adjustment` and `update_market_payment_adjustment` take `show_on_product_cards`: the online payment discount appears on every product card (collections, search, product rails) after the card's discounts, at most two offers per card, worded as on product pages (for example "5% off with UPI"). It shows while the discount is enabled and the payment method is offered in the shopper's market and currency, independently of `show_on_product_page`.

## Offers on product cards — 22 November 2026

- `create_market_discount` and `update_market_discount` take `show_on_product_cards`: the discount appears on the product cards of the products it applies to (collections, search, product rails), at most two per card, worded in the shopper's language. Only discounts for everyone (`DISCOUNT_PRODUCT_CARDS_AUDIENCE`), up to `product_cards_max_per_market` per market (`DISCOUNT_PRODUCT_CARDS_LIMIT`, read `get_market_discount_limits`). It works independently of `show_on_product_page`.

## Inbox, Content Studio posts and price history — 22 November 2026

- Inbox tools read and answer the store's customer messages from email, contact forms, Instagram and Messenger: `get_inbox_limits`, `list_inbox_messages`, `get_inbox_counts`, `get_inbox_message`, `update_inbox_message`, `bulk_update_inbox_messages`, `reply_to_inbox_message`, `create_inbox`, `create_inbox_attachments`, `get_inbox_email`, `update_inbox_email`, `delete_inbox_message` and `bulk_delete_inbox_messages`. Replies and new messages reach the customer: show the merchant the exact text first, and check `can_reply` and `reply_window_ends_at` before replying.
- Content Studio post tools plan and publish posts to Instagram and a Facebook Page: `get_social_posts_limits`, `channels_social_posts`, `list_social_postss`, `get_social_posts`, `validate_social_posts`, `create_social_posts` (draft, schedule or publish now), `update_social_posts`, `publish_social_posts`, `cancel_social_posts`, `delete_social_posts`, `bulk_cancel_social_posts` and `bulk_delete_social_postss`.
- The file tools take the Content Studio library (`library: "content_assets"`). Its files are private: no `cdn_url`, and their links are signed and stop working at `url_expires_at`.
- `update_email_reply_to_modes` chooses where replies to transactional and marketing emails go (`support`, `inbox` or `none`); `get_email_reply_to` returns `transactional_reply` and `marketing_reply`.
- `get_product_price_history` reads a product's price history; `bulk_delete_search_synonyms` deletes up to `bulk_delete_max` synonym groups in one transaction.
- `list_products` sorts by `in_carts`, `units_sold_30` and `views_30`. Collection `price` and `regular_price` rules take a `currency`, title rules also match translated titles, and best-seller and most-viewed rules rank only products shoppers can browse on the Online Store.
- Message templates return WhatsApp `buttons`, and `get_message_template` takes `locale`. `list_store_fonts` returns `preview_url` and `used_in`. A refused DNS change leaves its verification code valid.
- The catalog lists 982 tools.

## Bulk recommendation exclusions — 22 November 2026

- `bulk_add_recommendation_exclusions` and `bulk_remove_recommendation_exclusions` exclude, or allow again, up to `exclusions_max_per_store` products in one call. The change is one transaction and is safe to repeat: the result lists `succeeded` ids, how many it `changed`, each `failed` product with its error code, and the store's exclusion `total` afterwards.
- `list_recommendation_exclusions`, `list_recommendation_pins` and `get_recommendation_pins` return each product's `image_url` (its main image, null without one); `list_recommendation_pins` also returns `pin_count`.
- The catalog lists 954 tools.

## Email changes wait for the merchant's review — 21 November 2026

- `update_email` no longer changes what customers receive. It saves your pending change of the email and returns `review` (`id`, `status` `awaiting_review`, `url`, `message`). `review.url` opens the change in Store Admin's Canvas view next to the live email, where the merchant publishes or discards it, the same way theme changes wait for review. Give the merchant that link.
- `get_email` and `list_emails` read your pending change while it waits; saving again replaces it. `send_test_email` without code tests it.

## Reframe, and undoable Replace original — 20 November 2026

- `estimate_image_reframe` and `reframe_image` replace `estimate_image_extension` and `extend_image`. Reframe places an image in a frame of `aspect_ratio` and fills the empty space with AI. Place it with `direction` (`down` keeps the photo at the top and extends the bottom; `up`, `left`, `right`, `center`) or with `zoom` (1 fits the photo; smaller pulls the camera back, larger moves it closer and is redrawn with real detail) and `offset_x`/`offset_y`. The estimate returns `cuts_subject` and the product's `subject` box; `get_image_subject` returns the box on its own. `image_actions` lists `reframe` instead of `extend`.
- `create_image_job` takes the action `reframe` with `aspect_ratio` and `direction` instead of `extend`.
- Replacing an image (`save_as` `replace` on edits, background removal, reframe and now `crop_image`) keeps the replaced image as an earlier version. `list_file_versions`, `restore_file_version` and `delete_file_version` manage them; `get_file_usage` lists where a file is used, to show before a replace.
- The catalog lists 946 tools.

## Support cases — 20 November 2026

- Merchants can ask the developer of an app or theme on their store, or Tringify Support, through the store connection: `list_support_subjects`, `preview_support_case`, `create_support_case`, `list_support_cases`, `get_support_case`, `reply_support_case`, `solve_support_case`, `escalate_support_case` and `rate_support_case`. Preview first and show the merchant what is shared with the developer; `create_support_case` takes the preview's `snapshot_hash`, and is refused when the developer has turned off cases from AI assistants.
- Developers answer them through the developer connection: `list_dev_support_cases`, `get_dev_support_case`, `reply_dev_support_case`, `add_dev_support_note`, `set_dev_support_case_status`, `assign_dev_support_case` and `draft_dev_support_reply`, with the `organization:support:read` and `organization:support:write` access.
- The inventory also lists the checkout protection, order rule and cart insight tools, `preview_blog_post` and `product_shot_scenes_file`, which were missing from it.
- The catalog lists 941 tools.

## Which images each image tool works on — 19 November 2026

- `get_file` and `list_files` return `animated` and `image_actions` for every image: the image tools it can take (`remove_background`, `edit`, `extend`, `crop`, `reference`, `slideshow`). Offer the user only those.
- Animated images take only `slideshow` (Make a GIF shows their first frame). Edits, crops, extensions and references refuse other images with `STORAGE_IMAGE_ANIMATED`.
- `estimate_image_job` and `create_image_job` skip such images with the reason `animated` or `frames_unknown` (an older GIF or WebP still being checked, for a few minutes after this release).

## One GIF from several images — 19 November 2026

- `create_image_job` takes the action `slideshow`: one looping GIF that steps through 2 to 20 selected images in the order of `file_ids`, saved as a new file. It uses no AI and costs no credits. `frame_duration_ms` is how long each image shows.
- Every image is shown whole on a canvas the first image shapes, at most 640 pixels on its longer edge.

## Extend an image, and make one from references — 18 November 2026

- `estimate_image_extension` and `extend_image` extend an image to a new `aspect_ratio`: the image model keeps what is in the picture and continues the scene into the added space, so nothing is cropped. Priced like a generated image; `save_as` chooses a new file (`copy`, the default) or the original's place (`replace`).
- `generate_image` and `estimate_image_generation` take `reference_file_ids`: up to 4 images of the store the model is shown beside the prompt, such as a product photo, a logo and a style to follow. The references are never changed and the price is the same.
- `create_image_job` takes the action `extend` with `aspect_ratio`, to extend every selected image to one shape.
- The catalog lists 902 tools.

## Work on many images at once — 18 November 2026

- `create_image_job` runs one action on up to 100 selected images of one library in the background: `remove_background`, `edit` (one instruction in `prompt` for every image) or `crop` (one rectangle per image in `crops`). A store runs one job at a time.
- `estimate_image_job` says, without starting anything, how many of the selected files are images the action can work on, which are skipped and why, and the credit cost. Show the user the cost and ask where results go (`save_as` `copy` or `replace`) before you start; pass the cost as `max_credits` with an `idempotency_key`. A crop job costs no credits and always saves new files.
- `get_image_job` reads progress, credits used and each image's result (`current` reads the store's latest job); `cancel_image_job` stops a job, keeping the images already finished.
- Credits are charged per finished image, never for one that fails or is skipped. A job that runs out of credits stops and keeps what it finished.
- The catalog lists 900 tools.

## Remove background, and keep or replace the original — 18 November 2026

- `estimate_background_removal` and `remove_background` cut out an image's subject on a transparent background (a PNG), priced like a transparent generated image.
- `edit_image` and `remove_background` take `save_as`: `copy` (default) saves the result as a new file; `replace` puts it in place of the original's image, with the same file and link everywhere, and cannot be undone. Ask the user which before you start.
- The catalog lists 896 tools.

## Edit and crop images — 18 November 2026

- `estimate_image_edit` and `edit_image` (`store:ai.image_generation:write` plus the file's library permission) change an existing image from an instruction in your own words, such as "remove the background" or "put it on a marble table", and save the result as a new file in the same library; the original is never changed. An edit costs the same as generating an image of that mode and quality. Estimate first, show the cost and get the user's approval, then pass it as `max_credits` with an `idempotency_key`.
- `crop_image` (the library's write permission, no AI credits) cuts a rectangle out of an image at its full resolution, after an optional quarter turn (`rotate` 0, 90, 180 or 270), and saves it as a new file. `x`, `y`, `width` and `height` are pixels of the rotated image.
- The [tool inventory](docs/catalog-tools.md) and `docs/tool-catalog.json` list all 894 tools.

## Ad assets — 18 November 2026

- File tools take `library: "ad_assets"` for Ad assets, the Marketing library for images and videos made for ads. It needs `store:marketing:read` or `store:marketing:write`; AI image and video generation can save into it.

## GIFs filter for files — 18 November 2026

- `list_files` takes `media_type: "gif"` to list only GIF images. A GIF is still reported with `media_type` `image`.

## AI video — 15 November 2026

- New tools (`store:ai.image_generation:write` plus the library's permission): `estimate_video_generation`, `generate_video` and `get_video_generation`. Videos are 5, 8 or 15 seconds, 16:9 or 9:16, 720p (7 credits/s) or 1080p (10 credits/s), with sound, from a prompt and an optional starting image. Estimate first, show the cost and get the user's approval; `generate_video` answers a job at once and `get_video_generation` reads it until it ends. Credits are charged only for a saved video.
- `get_file_limits` now includes the video choices, the price per second and the store's caps (`video_gen_*`, `credit_cost_video_per_second`).
- The [tool inventory](docs/catalog-tools.md) and `docs/tool-catalog.json` list all 891 tools.

## Returns, returned shipments and order cancellation — 10 November 2026

- New order cancellation tools (`store:orders:read` / `store:orders:write`): `get_order_cancellation_settings`, `update_order_cancellation_settings` and `delete_order_cancellation_market_rules` for the rules that let customers cancel their own orders, and `list_order_cancellation_requests`, `get_order_cancellation_request`, `approve_order_cancellation_request` and `decline_order_cancellation_request` for cancellations customers ask for.
- Returns: `get_return_settings`, `update_return_settings`, `list_returns`, `get_return`, `get_return_options`, `create_return`, `approve_return`, `decline_return`, `cancel_return`, `set_return_shipment`, `receive_return`, `refund_return` and `exchange_return`.
- Returned shipments and delivery issues: `get_rto_settings`, `update_rto_settings`, `list_rtos`, `get_rto`, `get_rto_report`, `refund_rto`, `reship_rto`, `close_rto_undelivered`, `close_rto`, `customer_choice_rtos`, `list_order_delivery_issues` and `answer_order_delivery_issues`.
- Orders: `retry_order_refunds`, `redirect_order_refunds` and `update_fulfillment_status`.
- Markets: translations of payment providers and payment adjustments, `get_market_cod_blocked_postcodes`, `update_market_cod_blocked_postcodes` and `check_market_cod_address`.
- Also new: site verification tags, `list_product_deleteds`, `list_variant_deleteds`, `bulk_set_product_metafield` and `bulk_set_product_variant_metafield`.
- The [tool inventory](docs/catalog-tools.md) and `docs/tool-catalog.json` now list all 885 tools of the hosted connector, including order, order tag and customer settings tools the inventory had left out.

## Emails built from sections — 5 November 2026

- An email template is a list of sections (`document`) styled by the store's email brand; `template_document`, `editor_mode`, `code_html` and `convert_email_template_to_code` are gone.
- New tools: `get_email_design` (sections, brand, the email's `data_schema` and `sample_variants`), `update_email_brand`, `get_email_section`, `save_email_section` and `delete_email_section` (the store's own sections in Vascula, used as `custom:<name>`).
- Translation keys of section texts are `section.<id>.<setting>`.

## Customer email templates — 3 November 2026

- New tools to read and write customer email templates: `list_email_types` (each type's `data_schema` and `sample_variants`), `list_email_templates`, `get_email_template`, `get_email_template_limits`, `create_email_template`, `update_email_template`, `delete_email_template`, `list_email_starter_templates`, `convert_email_template_to_code`, `list_email_type_settings` and `update_email_type_settings` (assign a template to an email type), plus `list_message_template_types`.
- `preview_email_template` renders an unsaved template as a send would, with the type's sample data (`sample_variant`) or a translation (`locale`), and returns `subject`, `html`, `issues` and `compat`. `send_test_email` queues a `[TEST]` email to the connected merchant's own address only.
- Templates are visual (`template_document`) or code (`editor_mode` `code`, `code_html`); an update that omits `editor_mode` keeps the template's mode.
- Email translations by text: `get_email_template_translation`, `set_email_template_translation` (`values` by text key), `delete_email_template_translation` and `get_email_template_translation_coverage`.
- `list_email_types` takes `type` (one key or several, comma-separated) and `summary`; without `type` it lists every type briefly (all types in full are too large for one tool response).
- The server instructions say customer emails are live and to preview, test and get the merchant's approval before saving.

## Checkout fee conditions and items-per-order limits — 2 November 2026

- `create_market_checkout_fee` and `update_market_checkout_fee` take `applies_to` (`all`, `products` or `collections`) with `target_product_ids` (product ids as strings) or `target_collection_ids`, up to `max_targets_per_fee` (100); the fee then applies only when the cart holds a targeted item, a per-item fee counts only those items and a percentage fee takes only their discounted amount. `min_subtotal_enabled`/`min_subtotal_amounts` and `max_subtotal_enabled`/`max_subtotal_amounts` limit the fee to a discounted merchandise subtotal from or below an amount; `percent_cap_enabled`/`percent_cap_amounts` cap a percentage fee. Each enabled one needs an amount for every market currency. An optional fee can ask the customer for text: `collect_text`, `text_required`, `text_max_length` (1 to 500, default 150) and `text_prompts` per storefront language. Updates replace the whole definition: a setting left out is turned off and cleared. New errors: `CHECKOUT_FEE_APPLIES_TO_INVALID`, `CHECKOUT_FEE_TARGETS_REQUIRED`, `CHECKOUT_FEE_TARGETS_LIMIT`, `CHECKOUT_FEE_TARGET_NOT_FOUND`, `CHECKOUT_FEE_SUBTOTAL_RANGE_INVALID`, `CHECKOUT_FEE_PERCENT_CAP_NOT_PERCENT`, `CHECKOUT_FEE_TEXT_NOT_OPTIONAL`, `CHECKOUT_FEE_TEXT_MAX_LENGTH_INVALID`, `CHECKOUT_FEE_TEXT_PROMPT_TOO_LONG`, `CHECKOUT_FEE_TEXT_PROMPT_LANGUAGE`.
- Fees returned by `list_market_checkout_fees` and `get_market_checkout_fee` carry these fields and `targets` (each product or collection with its title). The `checkout_fee_catalog` adds `hsn_code_applies` (true when the market sells to India; only then ask for `hsn_code`), `applies_to_options`, `max_targets_per_fee`, `condition_types`, the text limits and each language's default `text_prompt`.
- `update_market_checkout_settings` takes `min_quantity_enabled`/`min_quantity` and `max_quantity_enabled`/`max_quantity`: inclusive limits on the order's total item quantity (`CHECKOUT_QUANTITY_INVALID`, `CHECKOUT_QUANTITY_RANGE_INVALID`).

## Address formats from one address library — 2 November 2026

- `get_address_format` and `list_address_formats` return each country's address form in a new shape: `country_code`, `country_name`, `layout` (the field rows in the country's writing order; ask for the country first, then these rows), `required` (the fields an address there must have), `labels` (each field's label in the request language, such as PIN code or Prefecture), `province` (`kind` and `options`, each a `code` and `name`, or null when the country's addresses name no province) and `postal` (`kind`, `placeholder`, `pattern`, `max_length`, `input_mode`, `required`, or null when the country has no postal codes). The old fields (`format`, the `required` letter string, `zip_regex`, `zip_example`, `state_label`, `subdivisions`, `updated_at` and the rest) are gone.
- `list_subdivisions` is removed. A country's provinces are the `province.options` of `get_address_format`.
- Addresses store the province `code` (ISO 3166-2, such as `IN-MH`, or `CC-NAME` where ISO assigns none); names are not accepted, and a retired code is saved as its current code. Postal codes are saved in the country's standard written form, so `sw1a1aa` becomes `SW1A 1AA`.

## List a theme's templates — 1 November 2026

- New `list_theme_templates` (`store:online_store.storefronts:read`): a theme's resource templates, the default template and the alternates of each resource that has templates (`product`, `collection`, `category`, `brand`, `vendor`, `page`, `blog` for blog posts, `blog_category`), or of `resource_type` only. Each template has `page_type` (what `get_template` and the section and block tools take, such as `product__summer`), `handle` (what `template_handle` takes: `default_<resource_type>` for the default template, such as `default_vendor`, otherwise the alternate's handle), `name`, `resource_type` and `is_default`. Required `storefront_id` and `theme_id`.
- `get_template` says `list_theme_templates` lists each resource template's `page_type`.
- The `template_handle` field of the create and update tools for products, Gift Card products, collections, categories, brands, vendors, pages, blog posts and blog categories says its values are the `handle` of the resource's templates in `list_theme_templates`. Which permissions a template assignment needs is unchanged.

## Checkout fees explain how they were calculated — 1 November 2026

- `create_market_checkout_fee` and `update_market_checkout_fee` take `show_calculation` (default `true`) and `calculation_texts`. A fixed fee charged per item or a percentage fee shows its calculation under the fee name at checkout, for example `₹100.00 per item × 3` or `5% of ₹1,000.00`; a fixed fee charged once per order has none. `calculation_texts` words the line per storefront language (an enabled store language); a language left out uses the platform default. A per-item fee's text may use `{{amount}}` and `{{quantity}}`, a percentage fee's `{{rate}}` (without the % sign) and `{{base}}`. New errors: `CHECKOUT_FEE_CALCULATION_NOT_AVAILABLE`, `CHECKOUT_FEE_CALCULATION_TEXT_EMPTY`, `CHECKOUT_FEE_CALCULATION_TEXT_TOO_LONG`, `CHECKOUT_FEE_CALCULATION_PLACEHOLDER_INVALID`, and `STOREFRONT_LANGUAGE_NOT_ENABLED` for a language the store does not have.
- `list_market_checkout_fees` returns the fees with both fields; its `checkout_fee_catalog` lists `calculation_kinds` (which fees have a line and their placeholders), `calculation_text_max_length` and `calculation_defaults` (the default wording in each storefront language, with the language's name).
- `get_order` returns `checkout_fee_lines[].calculation` (`kind`, `unit_amount` and `quantity` or `rate` and `base`, and `text`, the line the customer read) for each fee that showed one. Orders keep it, even when the fee changes later.

## COD per-zone unavailable reason and fee waiver message — 1 November 2026

- `create_market_cod_zone`, `update_market_cod_zone`, `get_market_cod_zone` and `list_market_cod_zones` carry `unavailable_display`, `unavailable_message` and `unavailable_message_translations`, with the same rules as the market's. In Advanced mode, a zone that matched the shipping address (the default zone and a zone with COD turned off included) decides for every reason COD is unavailable; the market's setting applies in Simple mode and in Advanced mode when no zone matched. A zone created without `unavailable_display` uses `hide`; existing zones start with their market's current values.
- COD settings and COD zones carry `waiver_notice_enabled` (default `true`), `waiver_notice_waived` and `waiver_notice_remaining`: checkout shows "Cash on delivery fee waived." or "Add {{.amount}} more to have the cash on delivery fee waived." on the COD option when Waive Fee Over applies, in every storefront language, with optional overrides per store language (the default language included). Only the remaining text may use `{{.amount}}`; anything else is refused with `COD_WAIVER_NOTICE_PLACEHOLDER_INVALID`. Reads add the read-only `waiver_notice_defaults`. Simple mode uses the market's settings, Advanced mode the matched zone's.

## COD unavailable reason per language — 1 November 2026

- `get_market_cod_settings` and `update_market_cod_settings` carry `unavailable_message_translations`: the reason checkout shows under disabled cash on delivery, per store language other than the default. Checkout now shows the merchant's reason (it showed the standard one); an empty reason shows the standard reason in the shopper's language.
- `unavailable_message` and its translations can print the minimum or maximum order value for COD with `{{.amount}}`; any other placeholder is refused with `COD_UNAVAILABLE_MESSAGE_PLACEHOLDER_INVALID`.

## Sort products by stock — 1 November 2026

- `list_products` and `list_gift_card_products` take `sort_by: total_stock`: products in order of available stock (quantity minus reserved) summed across all of the store's locations. A variable product sums its tracked variants, and an inventory group shared by several variants counts once. Untracked products sort last in both directions. `get_product_limits` lists `total_stock` in `sort_columns`.
- The `sort_by` description now says equal values are ordered by product ID in the sort's direction.

## Catalog re-export — 1 November 2026

The tool catalog is re-exported from the hosted server and now includes every shipped tool:

- New `bulk_upsert_product` (`store:products:write`): create or update up to `bulk_upsert_max` products in one call, matched by SKU.
- New `create_file_remote_uploads` (`store:files:write` for Media, `store:online_store.site_assets:write` for Site Assets): Tringify fetches images from URLs into the library; poll the returned intents for the file ID.
- New `get_market_customer_notes` (`store:markets:read`) and `update_market_customer_notes` (`store:markets:write`): a market's tax, shipping and duty notes to shoppers, per storefront language.
- `create_location` and `update_location` take `ships_to_countries`, the countries a location ships online orders to.
- `create_market_tax_zone` says zones match states by their subdivision code, whatever spelling an address was sent with; `preview_order_edit` and `apply_order_edit` say the same state sent under another name or as its code keeps tax pins.
- Updated descriptions: Gift Cards are bearer cards (recipient fields describe delivery, not who can redeem), `get_order` lists `original_payment_methods`, `list_order_gift_cards` for orders of only Gift Cards, `create_export` for Gift Cards, `rebuild_search_index` (one rebuild per hour), payment provider limits, the `gift_card` menu link type, `show_in_cart` (Show in cart and checkout), `duty_collection_mode` and Gift Card expiry settings.
- The [tool inventory](docs/catalog-tools.md) lists the new tools and the order status tools.

## States and provinces are ISO codes — 1 November 2026

- Every state or province is now its ISO 3166-2 code, such as `US-CA`, `IN-UP`, `JP-13` or `AE-DU` (`CC-KEY` where ISO 3166-2 has none). Location `state_province`, order address `state`, customer address `province` and tax, shipping and cash-on-delivery zone `subdivisions` store and return the code; reads add the name in the request language in `state_province_display`, `state_display`, `province_display` and `subdivisions_display`.
- `list_subdivisions` returns `{code, name, local_name}` for each state or province, and `get_address_format` embeds the same list. Send a code from it, or any name of it (English, German, Spanish, French, Italian or the local language), its suffix or a short form such as `NSW`: it is stored as the code. A value that matches nothing is refused with `SUBDIVISION_INVALID`, which replaces `LOCATION_SUBDIVISION_INVALID` and `ZONE_SUBDIVISION_INVALID`. For a country without subdivisions, leave the state empty.
- Customer addresses no longer have `province_code`; `province` holds the code.
- The catalog's descriptions for `list_subdivisions`, `get_address_format`, `create_location`, `update_location`, `create_order` and the tax, shipping and cash-on-delivery zone tools are updated to match.

## Store fonts — 30 October 2026

- New tools for the fonts a merchant uploads to their own store: `list_store_fonts` (`store:online_store.storefronts:read`) and `create_store_font_upload`, `upload_store_font`, `update_store_font`, `delete_store_font` (`store:online_store.storefronts:write`).
- To add a font: call `create_store_font_upload` with the file's exact `size_bytes` (at most 2 MB), PUT the file to the returned `url` yourself, then call `upload_store_font` with the `upload_id`. WOFF2, WOFF, TTF and OTF files are accepted and checked with the same sanitizer browsers use; weight, style and family name are read from the file. A store has at most 20 fonts with up to 4 files each.
- Every upload needs the merchant's own confirmation of the licence statement that `list_store_fonts` returns: show it word for word, and send `licence_accepted: true` with its `version` only after the merchant confirms. Each acceptance is recorded with the connected user.
- A font's `handle` (`store:<id>`) is a value for a theme's `font_picker` setting and the checkout font. `delete_store_font` refuses a font still selected in a theme or the checkout with `FONT_IN_USE`, listing where.

## Gift Card code safety — 29 October 2026

- `adjust_gift_card_balance` now sends the `gift_cards/adjust` webhook (an `adjustment` movement with a signed amount, `balance_after` and the reason) instead of `gift_cards/update`. Gift Card webhook payloads carry `recipient_name`, `recipient_phone`, `recipient_message` and `delivery_scheduled_at`, and `gift_cards/update` names what changed in `changed_fields`.

- Clarified for `issue_gift_card`, `get_gift_card` and `list_gift_cards`: anyone with the code can redeem an eligible card. Recipient details control delivery, and checkout does not match the recipient email or customer. Keep the code and view link safe; disable or cancel a card if its code leaks.

## Gift Card delivery permissions — 29 October 2026

- Card responses expose server decisions for editing delivery details and resending, with display reasons. Sent, in-flight or used cards lock recipient details, message, language and schedule; expired, depleted, cancelled and disabled cards cannot be edited or resent.
- Saving a schedule creates or moves a real waiting delivery; clearing it cancels the send. Resend uses saved recipient details and language. The catalog includes the Gift Card tools and current schemas.

## Gift Cards — 29 October 2026

- New Gift Card tools covering every Gift Card operation of the Store API: `get_gift_card_limits`, `list_gift_card_languages`, `get_gift_card_settings`, `list_gift_cards`, `get_gift_card`, `list_gift_card_history`, `list_gift_card_products` (`store:gift_cards:read`, new) and `update_gift_card_settings`, `issue_gift_card`, `update_gift_card`, `set_gift_card_status`, `bulk_set_gift_card_status`, `resend_gift_card`, `reveal_gift_card_code`, `create_gift_card_product` (`store:gift_cards:write`). Write access does not include read. `reveal_gift_card_code` is for an explicit request from the merchant only; every call is recorded in the card's history and the audit log with the connected user.
- New `adjust_gift_card_balance` (`store:gift_cards:write`): add (`credit`) or remove (`debit`) balance with a reason and an `idempotency_key`. Only active or depleted cards that have not expired (`can_adjust_balance`); never below zero or above `balance_max`; at most `adjustment_max` per adjustment (`get_gift_card_limits`, which also lists `adjustment_direction_options`). Recorded as an `adjustment` movement with its `reason`, a `balance_adjusted` event, an audit entry and a `gift_cards/update` webhook.
- New `list_order_gift_cards` (`store:orders:read`) and `retry_order_gift_card_issuance` (`store:orders:write`): an order's purchased Gift Cards and retrying one whose issuing stopped.
- `create_product` takes `is_gift_card`; `true` creates a Gift Card product and needs `store:gift_cards:write`, like editing or deleting one.
- The CSV tools accept import and export type `gift_cards`.
- Existing connections approve the new Gift Cards read access before the read tools appear.
- The tool catalog is re-exported from the hosted server.

## Order status names in every language — 29 October 2026

- Translation CSV import/export now includes Message Templates (`message_template`), Emails (`email_template`, one editor text per row), custom Order statuses (`order_status`), Files (`file`) and Product media (`product_media`). Existing import/export tools keep the same preview, errors, confirmation, limits and progress contract. Template values/tags and email layout remain protected.


- `list_order_statuses`: `name` is the status in the request language. Tringify words the four system statuses (`pending` — Pending payment, `processing`, `completed`, `cancelled`) in every language, for staff and customers alike; one of the store's own statuses shows its translation in that language, else its own name. New `source_name`: a custom status's own name in the store's default language (`null` for system statuses).
- New tools for the names of the store's own statuses in other store languages: `get_order_status_translation`, `set_order_status_translation`, `get_order_status_translations` and `set_order_status_translations` (`store:orders:read` + `store:settings.languages:read` / `store:orders:write` + `store:settings.languages:write`). A status is addressed by the `id` (a UUID) that `list_order_statuses` returns; the only field is `name`, under the same rules as a status name; an empty string clears the translation. A translation written against an earlier name is reported outdated (`is_outdated`). System statuses refuse translations with `ORDER_STATUS_TRANSLATION_SYSTEM`.
- The tool catalog is re-exported from the hosted server.

## Plainer tool descriptions — 29 October 2026

- `list_currencies`, `update_market`, `assign_all_market_country_currencies` and `verify_domain` have shorter descriptions that say what each tool does. Inputs, outputs and behaviour are unchanged.

## Order statuses and their triggers — 29 October 2026

- New tool `list_order_statuses` (`store:orders:read`): the store's order statuses in display order — the four system statuses (`pending`, named Pending payment, `processing`, `completed`, `cancelled`) and the merchant's own labels — with `slug` (what `create_order` takes as `status_slug`), `name`, `color`, `sort_order` and `is_system`.
- Each status carries `triggers`: the events that move an order to it automatically, each with `event` (for example `fulfillment_shipped`, `fulfillment_delivered`, `order_paid`), `scope` (`first_fulfillment`, `all_fulfillments` or `order`) and `label` in the request language, for example `{"event":"fulfillment_shipped","scope":"first_fulfillment","label":"Shipment sent (first fulfillment)"}`. A trigger moves an order once, only changes its status and never notifies the customer. System statuses have none. Triggers are managed in Store Admin.
- The tool catalog is re-exported from the hosted server.

## Message templates and their translations — 28 October 2026

- New tools for SMS and WhatsApp templates: `list_message_templates`, `get_message_template`, `update_message_template` and `reset_message_template` (`store:marketing:read` / `store:marketing:write`), and their translations `get_message_template_translation`, `set_message_template_translation`, `get_message_template_translations` and `set_message_template_translations` (also `store:settings.languages:read` / `write`). A template row carries `id` (what the translation tools take), `default_locale`, `default_label`, `translations` (each other store language with `status` `translated`, `outdated` or `not_translated`) and `translations_updated_at`.
- A translation keeps the original's values and tags exactly; otherwise `MARKETING_TRANSLATION_VARIABLES_MISMATCH` with `details.variables`. Blank text is `MESSAGE_TEMPLATE_CONTENT_REQUIRED`, too long `MESSAGE_TEMPLATE_CONTENT_TOO_LONG` with `details.max`; an empty string clears the translation.
- Existing connections approve the new Marketing access (`store:marketing:read`, `store:marketing:write`) before these tools appear.
- The tool catalog is re-exported from the hosted server.

## SEO overrides name their language and country — 28 October 2026

- `list_storefront_seo_overrides` and `set_storefront_seo_override` return `locale_label` and `country_name` on each override: the language's and country's display names in the request language, for example `"locale_label":"German"`, `"country_name":"Switzerland"` (`country_name` is empty for the every-country override). They are set also for an override whose language the storefront no longer publishes. The title preview in `update_storefront_seo` carries `locale_label` for its language.
- The tool catalog is re-exported from the hosted server.

## Go-live blockers name the missing address fields — 28 October 2026

- `get_storefront` `go_live.blockers[].missing_fields` (and the same `blockers` in `error.details` of `STOREFRONT_NOT_READY_TO_GO_LIVE` from `update_storefront_mode`) is a list of objects instead of field keys: each blank field's `field` (`line1`, `city`, `postal_code` or `country`) and its `label` in the request language, for example `{"field":"postal_code","label":"Postal code"}`. A primary location in India names its postal code "PIN code"; the location's country decides it. Show `label` as is.

## Import, export and DNS job status names — 28 October 2026

- `create_import`, `get_import`, `list_imports`, `confirm_import` and `cancel_import` return `status_display` (for example "Ready", "Processing", "Completed") and `type_display` (the type's `label` from `list_import_types`) beside `status` and `type`, in English; an import's `job` carries `status_display` too. `create_export`, `get_export`, `list_exports` and `cancel_export` return the same two fields.
- `list_dns_jobs` and `cancel_dns_job` return `status_display` and `type_display` (Import or Export) on each job, in the request language. `get_dns_job_limits` returns `status_options` (each status `value` with its `label`) in place of `statuses`, and each `job_kinds` entry carries its `label`.

## Store time everywhere, datetime metafield values, global examples — 28 October 2026

- These times are now RFC 3339 in the store's timezone with its offset (for example `2026-10-28T09:15:00-04:00`) instead of UTC: `get_storefront` `cache.last_cleared_at`/`next_available_at` and `clear_storefront_cache` (also `error.details` of `STOREFRONT_CACHE_CLEAR_TOO_SOON`); packing-slip `expires_at`; customer group `membership.evaluated_at`/`valid_until`, `get_customer_group_membership_snapshot` `last_evaluated_at` and `list_customer_group_membership_changes` `revisions[].recorded_at`; campaign audience preview `evaluated_at`/`previewed_at` and a campaign's `audience_definition` times; `get_text_marketing_consent` and `set_text_marketing_consent` `consented_at`/`updated_at`.
- Also in store time with offset: `create_alt_text_job`, `get_alt_text_job` and `cancel_alt_text_job` `created_at`/`finished_at`; `list_custom_pixels`, `get_custom_pixel`, `create_custom_pixel` and `update_custom_pixel` `created_at`/`updated_at`; `bulk_moderate_reviews`, `bulk_delete_reviews` and `get_review_bulk_operation` `created_at`/`finished_at`.
- A `datetime` metafield value is returned in the same form by every metafield tool, for every owner (products, variants, customers, orders, order items, brands, vendors, categories, collections, pages, blog posts, blog categories and the store), instead of UTC. A `date` value stays `YYYY-MM-DD`. Writes accept the same values as before.
- Tool examples use a US store (`-04:00`, USD, New York addresses, `+1` phone numbers; Canada/CAD and EUR where a second country or currency is needed).

## Translation writes that only met busy rows — 28 October 2026

- `set_<resource>_translations` and `set_metafield_definition_translations` return `TRANSLATIONS_NOT_SAVED_RETRY` when no row saved and every row failed only with `TRANSLATION_WRITE_BUSY` (other translation changes were saving the same items): call again with the same arguments after `error.details.retry_after_seconds`. `TRANSLATIONS_NOT_SAVED` is returned when at least one row failed for a reason that calling again will not fix. Both carry `totals` and `results` in `error.details`.
- The `set_metafield_definition_translations` tool description now lists every outcome, `TRANSLATIONS_NOT_SAVED_RETRY` included, as the other translation batch tools do.

## Inventory list limits: commitments, inventory group lists, locations — 28 October 2026

- `get_inventory_limits` returns a `commitments` section with the same seven paging and sorting keys, used by `list_inventory_commitments` and `list_inventory_commitment_activitys` (store-wide, per item and per inventory group). A `limit` above `commitments.list_max_limit` is refused with `VALIDATION_LIST_INVALID_LIMIT`. Commitments page by cursor, newest first, so `sort_columns` is `created_at` only.
- `get_inventory_group_limits` returns the group list's `default_sort` and `default_sort_direction`, and `stock`, `movements`, `products` and `variants` sections with the seven keys for each group's own lists.
- `get_location_limits` returns `request_caps.default_sort` and `request_caps.default_sort_direction` for the location list.

## Translation outcomes, argument errors, CSV import tools — 28 October 2026

- Every `set_<resource>_translations` tool and `set_theme_text_translations` return a top-level `code` and `message` with the unchanged per-row `results`: `TRANSLATIONS_SAVED` (every row saved), `TRANSLATIONS_PARTIALLY_SAVED` (`success: true`; the message counts saved and failed rows and names the failure reasons, e.g. "2 saved, 1 failed. No source text found for the requested fields (description).") or `TRANSLATIONS_NOT_SAVED` (`success: false`, HTTP 422; `error.details` carries `totals` and `results`).
- A call with an unexpected property, a missing required one or a wrongly typed value returns `CONNECTOR_TOOL_ARGUMENTS_INVALID`; its message and `error.details.properties` list the tool's allowed and required properties, and those of each object or list of objects (`translations[]`).
- The CSV import and export tools are listed in the catalog (`list_import_types` … `cancel_export`). `finalize_import_upload` and `get_import_upload_status` take `type` and `intent_ids` only: the upload keeps the `resource` given to `create_import_upload`.
- A translation CSV import or export started while another one runs is refused with `TRANSLATION_CSV_JOB_IN_PROGRESS`, which now says the limit is one job per store and names the job holding it ("One translation CSV job runs per store at a time, and the Brands export is running."). An analyzed translation import that is not yet confirmed or discarded holds the slot too; confirm or discard it to free the slot.
- `get_import` of an attributes import counts attributes in `total_rows`/`processed_rows` and the file's option rows in `job.option_rows` (`total`, `processed`).

## Product filter webhooks — 28 October 2026

- `list_webhook_topics` and `get_webhook_topic_schema` include the Product filters topics: `product_filters/create`, `product_filters/update`, `product_filters/delete`, `product_filters/reorder` (scope `read_products`), and `product_filters/translations/update` and `product_filters/translations/delete` (`read_products` and `read_translations`).
- `create_product_filter`, `update_product_filter`, `reorder_product_filters`, `delete_product_filter` and the filter translation tools name the event each write publishes. Saving unchanged values or the current order publishes nothing.

## Metafield definition names, the Metafield block, definition management — 28 October 2026

- Added `get_metafield_definition_translation`, `get_metafield_definition_translations` (up to 100 definitions in one language) and `set_metafield_definition_translations` (up to 100 rows `{id, locale, fields: {name}}` for any enabled non-default languages, per-row results, `totals` and the `TRANSLATIONS_SAVED` / `TRANSLATIONS_PARTIALLY_SAVED` / `TRANSLATIONS_NOT_SAVED` outcome). A definition's name is the label shoppers see next to its value. Names of app-owned definitions the merchant cannot edit return `TRANSLATION_FIELD_NOT_TRANSLATABLE`. Name translations send no webhooks, like choice labels.
- `add_block` places the platform Metafield block (`theme:metafield`) in any slot that accepts app blocks or theme blocks: settings `owner` (`product`, `collection`, `category`, `vendor`, `brand`, `page`, `blog_post` or `store`), `field_<owner>` (`namespace.key` of a storefront-visible definition), `label` (empty shows the definition name in the shopper's language) and `show_label`. `list_section_types` lists it under `theme_blocks` with `platform: true`.
- A store connection creates, updates and deletes the merchant's own metafield definitions with `create_metafield_definition`, `update_metafield_definition` and `delete_metafield_definition` (never an app's definitions or an `app:` namespace). The Store API itself has no definition create, update or delete endpoints; the docs now say so for every token. Behaviour is unchanged.

## Low-stock thresholds without a product update — 28 October 2026

- New `set_product_threshold` and `set_product_variant_threshold` set or clear one low-stock threshold of a simple product or a variant: at a location (`location_id`) or overall across all locations (omit `location_id`). `low_stock_threshold` is required; null clears it and 0 is valid. They need no `expected_revision` and change nothing else on the product. A changed location threshold sends `inventory_levels/update` (reason `threshold_updated`); a changed overall threshold sends `products/update` or `variants/update` with `changed_fields` `["overall_low_stock_threshold"]`. Inventory groups keep `set_inventory_group_threshold`.
- `update_product` states that each `variants` entry takes `overall_low_stock_threshold` (number sets, null disables, omitted keeps; tracked variants only); `create_product` says it can be changed later.
- `list_inventory_low_stocks` says which staff members get low-stock notifications is each staff member's own preference in Store Admin or the Tringify app and is not available to tools; apps use the `inventory/low_stock` webhook.
- `get_inventory_limits` returns the same paging and sorting keys in every section (`list_page_size`, `list_max_limit`, `page_size_options`, `search_max_length`, `sort_columns`, `default_sort`, `default_sort_direction`); `transfers.status_actions` gives each action's label and confirmation text in the request language.
- `get_inventory_limits` returns `low_stock.alert_cooldown_hours`: while an item stays at or below its threshold, the `inventory/low_stock` webhook alerts again only after that many hours; once available stock rises above the threshold, the next drop alerts at once.

## Timestamps in store time, metafield write rules, variant order — 27 October 2026

- Tools that returned display-text times now return them as RFC 3339 in the store's timezone with its offset (for example `2026-10-28T01:16:00+05:30`). This covers orders (and their items, payments, refunds, fulfillments), discounts, shipping, COD, checkout and duty settings, campaigns and templates, email history, statistics, suppressions, reply-to and domains, inventory low stock, movements and restock requests, DNS jobs, domains, webhook endpoints, deliveries and attempts, and sales channels. `request_verification_code` returns `expires_at` and `resend_available_at` in that form and no longer returns `*_iso` copies.
- The `set_*_metafield` tools state who may write which definitions: an app connection writes its own app's definitions; a merchant connection (connected AI tools, store admin tokens) writes merchant-owned definitions, and app-owned ones whose `merchant_access` is `read_write`. Behaviour is unchanged.
- `create_product` returns each variant's attribute values with `attribute_name`, `attribute_slug` and option label/value, as `list_product_variants` does, and its stored `sort_order`. A variant sent without `sort_order` is stored at its position in `variants` (`update_product`: after the variants the product keeps).

## Translation writes during a translation import — 27 October 2026

- Translation tools no longer wait for a running translation CSV import. Writes of other items, types and languages never wait; a write of an item or a name or slug the import's current batch is writing waits at most 2 seconds and then fails with `TRANSLATION_WRITE_BUSY` (HTTP 503, nothing saved) with `error.details.retry_after_seconds`; send it again after that. Every row or call either saved or reports an error; none times out with an unknown outcome.

## One uniqueness rule for translations; retryable busy rows — 27 October 2026

- Every `set_<resource>_translation` and `set_<resource>_translations` tool states its type's uniqueness rule, the same rule translation CSV preview and import use: per language, a translated category name must be unique among categories with the same parent (like source names; the same name under different parents is fine); slugs, and vendor, brand, blog category and blog tag names, must be unique among the values shown in that language; tag and attribute names among translated names. Of two rows of one call sharing a value, the earlier row keeps it and the later row fails with the duplicate code and `details.existing_id`.
- A row (or a single save) that fails with `TRANSLATION_WRITE_BUSY` (HTTP 503) saved nothing because another change to the same item was saving at the same time; send it again. Several languages of one item in one call no longer collide.

## Translations in one call, compact bulk results — 27 October 2026

- Every `set_<resource>_translations` batch tool (products, collections, categories, attributes, attribute options, tags, brands, vendors, pages, policies, blog posts, categories, tags and authors, menu items, locations, product filters, list-page and storefront page SEO) takes rows `{id, locale, fields}` (`page_type` instead of `id` for page SEO) for any enabled non-default languages in one call, up to 100 rows (one row = one item in one language). The `locale` argument is gone. Each row is saved on its own; the result has `totals` (`rows`, `saved`, `failed`) and one `{id, locale, status}` per row, with the full `error` on failed rows (new code `TRANSLATION_ROW_DUPLICATE` for a second row for the same item and language).
- `finalize_file_uploads` and `get_file_upload_status` return `totals` (`ready`, `in_progress`, `failed`) and per intent only `intent_id`, `status`, `file.id` when ready, `reused` and `error`. Get the file for its URLs.
- Bulk creates (`bulk_create_brands`, `bulk_create_categories`, `bulk_create_tags`, `bulk_create_vendors`, `bulk_create_customer_tags`) return `totals` and `created` as `{id, name}`; `skipped` and `row_errors` are unchanged. Gift Card and transfer bulk status, manual currency bulk create, market currency bulk add, currency data bulk removal, inventory adjustments and fulfillment event batches return `totals` plus id/status rows.

## Email setup steps — 27 October 2026

- Added `get_email_overview`: the store's email setup in order (sending domain, sender address, default sender, reply-to), the single `next_action` with the `tool` and `arguments` to call, and sending health (bounce rate, spam complaint rate, addresses Tringify no longer emails, each problem with its cause and fix).
- Added `get_email_domain`. Every sending domain now carries `badge`, `actions`, `setup` (path, five steps, the six records with what public DNS shows, last and next check, `poll_after_ms`), `next_action` and `issue`. When Tringify hosts the domain's DNS it writes every record itself.
- Removed `get_email_domain_records`: the records are `setup.records` on the domain.
- `verify_email_domain` returns the sending domain (code `EMAIL_LIFE_CHECKED`) and never fails while DNS is still updating. Don't call it in a loop; look again after `next_action.after`.
- Added `check_email_domain_removal` and `check_email_sender_removal`: `confirm`, `impacts`, `verification` and `next_action` (`request_verification_code`). Removing the default sender, or a sending domain that holds it, is allowed; the Tringify address takes over. `EMAIL_ADDRESS_DELETE_DEFAULT` and `EMAIL_DOMAIN_DELETE_WITH_DEFAULT` are gone.
- Removed the sending provider details and other raw fields from every email result (including `provider`, `sending_provider`, `can_delete`, `permanent`, `dns_records` and `status`), and the `provider` argument.

## Email times and send history — 27 October 2026

- `verify_email_domain` returns `next_check_at` as RFC 3339 in the store's timezone with its offset, and `next_check`, the same time as text to show. Sending domains return `last_check_at` and `verified_at` in the same form; the earlier raw UTC copies of these times were removed.
- Each send in `list_email_history` carries `submission_label`, the text to show for its `submission_state`. Emails sent before submission states were recorded now carry a derived state; `no_provider_record` means no record of the email provider's answer remains.

## Domain lifecycle — 27 October 2026

- Every domain now carries `badge`, `role_label`, `actions`, `next_action` (the single next step with the `tool` and `arguments` to call) and `issue` (HTTPS blocked by a CAA record or another Cloudflare account, certificate timed out, DNS warning with its deadline, disconnected, primary address handed over), the same values Store Admin and the mobile app show.
- `connect_domain` (`action: discover`) explains each way to connect the address (`options`, `chosen`) and returns `domain` (ASCII) and `domain_display` (Unicode); a failed provider lookup is `DOMAIN_DISCOVERY_FAILED`.
- `check_domain_removal` returns `confirm`, `impacts`, `verification` and `next_action` (the `request_verification_code` call); its refusals carry `details.next_action`. Every missing or rejected verification code returns `details.next_action` with the exact `request_verification_code` arguments.
- `verify_domain` on a domain in a DNS warning runs the health re-check at once.
- DNS zones carry `view.state_label`, `tone`, `in_setup`, `working` and `operation`.
- `get_dns_operation` takes `operation_id`, `delete_email_sender` and `set_default_email_sender` take `address_id`, and `get_review_bulk_operation` / `acknowledge_review_bulk_operation` take `operation_id` (were camelCase).
- Catalog table lists the 13 email settings tools it was missing; fixed the note that only some domain tools need a code.

## Domain setup steps — 27 October 2026

- `get_domain`, `list_domains` and `create_domain` return `setup` on each domain: the same step list Store Admin shows (`path`, `state`, `summary`, `current_step`, `steps`, the `nameservers` to set or the `records` to add with what public DNS shows, `last_checked`, `next_check`, `expires`, `actions`). Labels and messages are in the request language.
- `verify_domain` now runs the domain's next setup step at once (code `DOMAIN_SETUP_CHECKED`, or `DOMAIN_VERIFIED` when it connects) and never marks a domain failed while DNS is still updating; `DOMAIN_DNS_TXT_LOOKUP_FAILED` and `DOMAIN_DNS_TXT_MISMATCH` are gone. Tringify keeps checking in the background, so there is no need to call it in a loop.

## Verification codes — 27 October 2026

- Added `request_verification_code`: it emails the merchant the verification code a tool with `otp_code` needs, for the exact `action`, `target_type` and `target_id` that tool names. Until now the code could only be requested in Store Admin.
- Every tool that takes `otp_code` now names those three values and points to `request_verification_code`.
- Synced the machine-readable catalog (715 tools).

## Domain and DNS management — 27 October 2026

- Added 19 domain and DNS tools: `create_domain`, `verify_domain`, `check_domain_removal`, `delete_domain`, `connect_domain`, `create_dns_zone`, `refresh_dns_zone`, `scan_dns_zone`, `cancel_scan_dns_zone`, `retry_dns_zone`, `bulk_delete_dns_records`, `preview_dns_import`, `import_dns_records`, `export_dns_records`, `list_dns_jobs`, `get_dns_job_limits`, `list_dns_job_errors`, `get_dns_export_download` and `cancel_dns_job`, plus `list_email_domain_candidates`. A connection can now do everything Store Admin › Settings › Domains does.
- Removing a domain, setting up hosted DNS and record changes need the merchant's `otp_code`, exactly as in Store Admin. Installed apps still cannot hold domain access.
- Synced the machine-readable catalog (714 tools).

## Metafield value clear tools

- Documented the 13 `delete_<owner>_metafield` tools in the catalog table and README. The variant tool is `delete_product_variant_metafield`, matching `set_product_variant_metafield` (it was briefly listed as `delete_variant_metafield`).

## Metafield follow-up — 26 October 2026

- Added order, order-item, and store metafield list/set tools, plus store translation get/set: eight tools, 660 total.
- Product and variant metafield translations now require owner access and Languages access at the matching read/write level; store translations preserve both permissions too.
- Synced the hosted tool catalog and documented scopes, immediate writes, and translation clearing.

## Deleting email subscribers

- Added `delete_marketing_subscriber` (`store:customers:write`). Every delete asks for confirmation first: it returns the warnings and impact (proof-of-consent records deleted, a linked customer that stops email marketing) and a single-use token for the retry with `confirmed: true`.
- Synced the machine-readable catalog entry (638 tools).


## Email subscribers and storefront passwords

- Added `list_marketing_subscribers` and `get_marketing_subscriber` (`store:customers:read`, read-only). Filter by `source: coming_soon` for Coming Soon page sign-ups; the detail returns the proof of consent stored with the sign-up (`consent`, `consent_records`).
- `update_storefront_password`: a new password needs at least 8 characters (`STOREFRONT_PASSWORD_TOO_SHORT`); `get_storefront_limits` returns `password_min_length`.
- Synced the machine-readable catalog from the live catalog (637 tools).


## Pixels

- Added `list_custom_pixels`, `get_custom_pixel`, `create_custom_pixel`, `update_custom_pixel`, `delete_custom_pixel`, `list_app_pixels` and `set_app_pixel` (Online Store storefront permissions; apps can never use them).
- Lists are minimal: custom pixels without their code, app pixels without URLs or settings. `set_app_pixel` needs `acknowledge_privileged: true`, after the merchant confirmed, to turn on a full-page-access pixel that is not enabled yet.
- `get_storefront_limits` describes the custom pixel limits.
- Synced the machine-readable catalog from the live catalog (635 tools).


## Files

- Added `request_file_preview` to start or retry a video or 3D preview. It needs the selected library's write permission.
- `list_files` now lists the accepted `media_type` and `sort` values and the `limit` range in its input schema.
- AI alt text, AI image generation and AI credits are not exposed through MCP.


## Catalog lists, brands and vendors

- Added `get_brand_limits`, `get_vendor_limits`, `search_brands`, `search_vendors`, `list_brand_metafields`, `list_vendor_metafields`, `set_brand_metafield` and `set_vendor_metafield`.
- Brand, vendor, category and attribute lists hold at most 100 rows; `list_attributes` returns a 6-option preview unless `include` is `options` (replaces `summary`).
- Category, attribute, brand and vendor creates accept `idempotency_key`.
- Results are returned once as JSON text; a result over 256 KiB returns `LIST_RESPONSE_TOO_LARGE`, so repeat the call with a lower `limit`.
- Regenerated the tool inventory and machine-readable catalog from the live catalog.


## Currencies and reference data

- Documented the 14 Currencies tools and their `store:settings.currencies:read` / `store:settings.currencies:write` permissions.
- Documented the connection-only reference data tools; `list_available_languages` needs only `connection:read`.
- Regenerated the tool inventory and machine-readable catalog from the live catalog.


## Content resources

- Added all supported Pages, Policies, Blog Posts, Tags, Categories, and Authors API operations to MCP, including their available translations, bulk actions, and metafields.
- Added independent Pages/Blog permissions and content metafield discovery.


## Uniform Store API operations

- Routed every store-data tool through its Store API handler, including file uploads and attribute summaries.
- Added individual and batch Tag, Brand, and Vendor translations, plus Brand/Vendor metafield translations.
- Documented the user and connected-tool identity shown in audit logs.


## Languages

- Added five Languages tools with current plan limits and the existing confirmation rules.
- Clarified which resources expose content translations.


## 2026-09-28 — Catalog and Files

- Added Brand and Vendor tools alongside Tags, plus documented merchant-authorized Product, Collection, Category and Attribute operations.
- Added catalog metafield definition discovery, translations, bulk operations, collection rules and attribute ordering.
- Added separate Media and Site Assets access, file metadata/deletion, and direct-upload preparation, finalization and status.
- Preserved partial updates, deletion impact, attribute revision checks and image-reference permissions.

## 2026-09-28 — Codex connection

- Added Codex app and CLI connection instructions, an OAuth setup example, and a read/write walkthrough.
- Documented the hosted server's tag tools and connection management.
