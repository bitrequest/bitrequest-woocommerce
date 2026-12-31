=== Bitrequest for WooCommerce ===
Contributors: bitrequest
Tags: cryptocurrency, bitcoin, lightning, monero, payment gateway
Requires at least: 5.8
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 0.1.3
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Accept Bitcoin, Lightning, Monero, Ethereum and more on WooCommerce. Non-custodial, no KYC, no fees — payments go straight to your own wallet.

== Description ==

Bitrequest is a non-custodial cryptocurrency payment gateway for WooCommerce. You configure your own wallet addresses (or an xpub for a fresh address per order), and payments arrive directly in your wallet. No middleman ever holds the money — not a processor, not Bitrequest.

Payment detection runs client-side through the open-source Bitrequest payment app. The plugin records the transaction against the order and links you straight to a block explorer so you can verify on-chain before fulfilling.

**Supported currencies**

Bitcoin, Lightning Network, Litecoin, Dogecoin, Dash, Bitcoin Cash, Kaspa, Monero, Nano, Nimiq, and Ethereum — plus any ERC-20 token (USDT, USDC, and others) on Ethereum, Arbitrum, Polygon, BNB Smart Chain, and Base.

**Key features**

* Non-custodial — funds go directly to your wallet, never through a third party.
* No fees charged by the plugin; you pay only standard network fees.
* No account, no sign-up, no KYC.
* HD wallet (xpub) support — a fresh receiving address for every order.
* Per-order payment verification with block-explorer links and confirmation guidance.
* Compatible with WooCommerce HPOS and the Block Checkout, as well as classic checkout.

Source code: https://github.com/bitrequest/bitrequest-woocommerce

== External services ==

This plugin relies on the following external services. No customer data is sent to any of them.

**1. Bitrequest payment app (bitrequest.github.io)**

What it is: the open-source Bitrequest payment application, which performs cryptographic address derivation and detects incoming payments by reading public blockchain data. It provides the checkout the customer interacts with.

What is sent and when: when a customer reaches the payment step, the plugin loads the app's JavaScript and CSS from this origin and opens the app in a checkout window. The request URL carries the order number, the store name, the amount, the chosen cryptocurrency and the receiving address derived for that order. No customer name, email, address or other personal data is transmitted. Loading the assets exposes the visitor's IP address and user agent to the host, as with any externally hosted resource.

Why it is required: the app and its libraries must be served from the same origin the checkout window points at, because the plugin verifies the window's origin before accepting a payment result from it. Splitting them would break that check.

Self-hosting: the "Bitrequest URL" setting accepts any host serving an unmodified build, so you can point the plugin at your own copy and remove this dependency entirely.

Provider: Bitrequest. Terms and conditions: https://github.com/bitrequest/bitrequest.github.io/wiki/Terms-and-conditions - Privacy / disclaimer: https://www.bitrequest.io/privacy/

**Token list (app.bitrequest.io)**

On the gateway settings screen, the administrator's browser requests the ERC-20 token list from the Bitrequest proxy, at most once a week. This exposes the administrator's IP address and user agent to the host. No order, store or customer data is sent. Terms: https://github.com/bitrequest/bitrequest.github.io/wiki/Terms-and-conditions - Privacy: https://www.bitrequest.io/privacy/

**2. CoinMarketCap image CDN (s2.coinmarketcap.com)**

What it is: a public CDN serving cryptocurrency logo images.

What is sent and when: coin and token icons are loaded in the WordPress admin only - on the gateway settings screen, the orders list, the order edit screen and the payments overview. Loading an image exposes the logged-in administrator's IP address and user agent to CoinMarketCap. No order, store or customer data is sent, and no request is made from any customer-facing page. Your server also downloads the icon of each ERC-20 token you add, once, and serves it to customers from your uploads folder.

Why it is required: the ERC-20 token picker covers roughly a thousand tokens, so their icons cannot practically be bundled with the plugin. Customer-facing pages use only icons bundled inside the plugin, so a shopper's browser never contacts this service.

Provider: CoinMarketCap Mgmt Limited. Terms of use: https://coinmarketcap.com/terms/ - Privacy policy: https://coinmarketcap.com/privacy/

**3. Lightning proxy (optional, merchant-configured)**

Only used if you enable Lightning. The plugin sends invoice status lookups to the proxy URL you enter in the settings - a host you choose and control, such as your own node or a service you have an account with. Requests contain the Lightning payment identifier for the order and nothing else. No proxy is contacted if Lightning is left disabled, and the plugin has no default proxy.

**Note on block explorers**

Explorer links shown in the admin and in order emails are ordinary hyperlinks. Nothing is sent to a block explorer unless someone clicks one.

== Installation ==

1. Upload the plugin to `/wp-content/plugins/`, or install it through the WordPress Plugins screen.
2. Activate the plugin through the "Plugins" screen.
3. Go to WooCommerce → Settings → Payments → Bitrequest → Manage.
4. For each coin you want to accept, enter a wallet address or an xpub, then tick "Enable".
5. Save changes. Use the "Test" link next to a coin to preview the customer checkout and confirm the address is yours.

Lightning requires a connection to a Lightning node or proxy (LND, Core Lightning, LNbits, Spark, or Nostr Wallet Connect). It can be left disabled if you only want on-chain payments.

== Frequently Asked Questions ==

= Does the plugin charge fees? =

No. Payments go directly from the customer's wallet to yours. You pay only standard blockchain network fees.

= Is it custodial? =

No. You configure your own wallet addresses or xpub. Bitrequest never holds, routes, or has access to your funds.

= What data is sent to Bitrequest? =

None about your orders or customers. The payment app runs in the customer's browser and reads the public blockchain to detect payments. There is no analytics or telemetry. You can also self-host the app.

= Can I accept stablecoins? =

Yes. Add USDT, USDC, or other ERC-20 tokens in the settings, on Ethereum mainnet or a Layer 2 (Arbitrum, Polygon, BSC, Base).

= Does Monero need my private key? =

It needs your secret *view* key, which can only read incoming transactions — it can never spend funds. Because it is included in the checkout page, treat it as public and consider using a dedicated Monero account for your shop. No other supported currency requires a key.

= Does the plugin send anything to third parties? =

Customer-facing pages contact only the Bitrequest payment app, which is required to display the checkout and detect payment; it can be self-hosted to remove even that. Coin icons in the WordPress admin are loaded from CoinMarketCap. See the "External services" section for full details.

= Can customers see my xpub? =

Yes. It is included in the payment page so the address can be derived in the browser. It can't spend funds, but it reveals the receiving history of that account, so use a dedicated account for your shop.

= How are refunds handled? =

Manually, from your wallet to an address the customer provides. Because funds are non-custodial, only you can move them.

= Do I need to wait for confirmations before shipping? =

The plugin shows a recommended confirmation count per coin on each order and links you to a block explorer to verify before you fulfill.

== Changelog ==

= 0.1.3 =
* Security: a transaction hash can't be reused for another order by adding a suffix to it. Thanks to quietguardian for reporting it.
* Security: orders for Lightning, Nano and Dash are no longer labelled "safe to fulfill"; check the payment and amount first.
* Security: the confirmation dialog now also covers Lightning, Nano and Dash, and asks you to check the amount received.
* Removed: the spynano.org block explorer, which no longer exists.
* Docs: corrected the shipping advice for instant coins and removed the reference to the old webhook API.

= 0.1.2 =
* Removed: the plugin's webhook option. WooCommerce's own webhooks can be used instead.
* New: token icons at checkout, served from your own site.
* Security: a Lightning payment can't be reused for a second order. Thanks to Ifan Setiawan for reporting it.
* Security: the Lightning status check no longer marks orders as paid; verify the amount first.
* Fix: stock is restored when an unpaid order is cancelled.
* New: the ERC-20 token picker loads an up-to-date token list.

= 0.1.1 =
* Fix: checkout no longer fails for store names with characters outside Latin-1 (e.g. €, emoji, non-Latin scripts).
* Fix: HTML entities in the store name (e.g. &amp;) are decoded before they are sent to the payment app.
* Security: optional webhook secret; webhooks are signed with an X-Bitrequest-Signature header (HMAC-SHA256).
* Security: webhook payload marks the data as unverified ("verified": false).
* Security: a recorded transaction can't be replaced or re-sent for an order on hold; a retry with the same transaction is a no-op.
* Hardening: the coin preview at checkout is built without innerHTML.
* Tested with WordPress 7.1.

= 0.1.0 =
* Initial public release.

== Upgrade Notice ==

= 0.1.3 =
Fixes a transaction reuse bypass and misleading "safe to fulfill" advice. Update recommended.

= 0.1.2 =
The plugin's webhook option has been removed.
Security fixes for Lightning payments and a stock restore fix. Update recommended.

= 0.1.1 =
Fixes checkout for store names with non-Latin characters and adds optional webhook signing.

= 0.1.0 =
Initial public release.
