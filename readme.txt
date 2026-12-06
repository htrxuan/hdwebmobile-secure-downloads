=== HDWebmobile Secure Downloads ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: downloads, digital downloads, download links, lost download, digital products
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Let customers recover their download links using their order number and order key, without logging in, and without ever exposing a file path.

== Description ==

HDWebmobile Secure Downloads gives customers a way to get back to their downloadable products after checkout. Download links appear automatically on the order confirmation page, and a `[hdsd_my_downloads]` shortcode lets anyone who lost the email or closed the tab look them up again using their order number and order key -- no WordPress account required.

Every download link shown is exactly the one WooCommerce's own core already generated for that order. This plugin never builds, guesses, or serves a file itself -- it only displays links WooCommerce is already willing to hand out, after confirming the requester actually owns the order.

= Key Features =
* Download links shown automatically on the order confirmation ("thank you") page
* A `[hdsd_my_downloads]` shortcode: customers recover their links later with just their order number and order key, no account needed
* Optional reminder line in order emails pointing at your lookup page
* Every link is WooCommerce's own, unmodified -- expiry and remaining-download limits are respected automatically
* Rate-limited lookups; identical, non-revealing error message for any invalid attempt

= Technical & Security Highlights =
* **Order number and key both required,** the same check WooCommerce uses for guest order pages.
* **Download links from WooCommerce.** The plugin never serves files itself. Every link is WooCommerce's own, re-checked when clicked.
* **Lookup protection.** Lookups are rate-limited, and wrong numbers or keys get the same generic message.
* **Block and classic Checkout.** Download links appear on the order-received page and in order emails after both the block-based and the classic Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* This plugin does not add downloadable-product functionality -- it surfaces links to files already configured as downloads on your products via WooCommerce's own built-in downloadable-product feature
* No email-based "resend my link" flow in this version; recovery is via the order number + order key lookup only
* The optional email reminder is a plain line of text pointing at your lookup page, not a full resend of the actual links

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-secure-downloads/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-secure-downloads/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-secure-downloads` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Secure Downloads** to configure it.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Download links appear on the order-received page and in order emails after both the block-based and the classic Checkout.

= Will it work with my theme? =
The lookup form is placed with a shortcode on any page, and links also appear in order emails, on classic and block themes.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Automatic display =
With "Show download links on the order confirmation page" enabled (the default), a customer's downloads for downloadable products appear right on the thank-you page after checkout.

= 2. Manual recovery =
Add the `[hdsd_my_downloads]` shortcode to any page. A customer enters their order number and order key (both shown on their order confirmation and in their order emails) to see their downloads again.

= 3. (Optional) Email reminder =
Set "Lookup page URL" to the page where you placed the shortcode, and order emails to the customer will mention it as a way to recover a lost download link.

== Screenshots ==

1. Download links shown automatically on the order confirmation page.
2. The [hdsd_my_downloads] lookup form and results.
3. The Secure Downloads settings tab under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.0 =
* Initial release: automatic download display on the order-received page, a manual order-number-and-key lookup shortcode, and an optional order-email reminder -- every link sourced directly from WooCommerce's own download registry, never a file path handled by this plugin.
