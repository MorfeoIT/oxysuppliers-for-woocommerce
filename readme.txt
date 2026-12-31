=== OxySuppliers – Suppliers & Purchase Orders for WooCommerce ===
Contributors: oxysoft
Tags: woocommerce, suppliers, purchase orders, inventory, stock
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 0.1.3
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Know what to reorder, from which supplier and how much. Suppliers, purchase orders and goods receipts, inside WooCommerce.

== Description ==

WooCommerce handles selling. OxySuppliers handles buying: who you buy from, what
they charge, what is running low, and what to order next.

It answers one question, and the whole plugin is arranged around it:

**What do I need to order, from which supplier, and how much?**

= What it does =

* **Suppliers.** Names, addresses, contacts, payment terms, lead times and
  minimum order values, kept in WooCommerce rather than in a spreadsheet.
* **Supplier price lists.** Each product or variation can be linked to one or
  more suppliers, each with their own code, cost, minimum quantity, order
  multiple and lead time.
* **Reordering.** A single screen showing what is below its reorder level, who
  supplies it, what it costs and how many to buy.
* **Purchase orders.** Create them by hand or from the reordering screen, which
  groups the lines by supplier for you.
* **PDF and email.** A purchase order becomes a document you can send, with the
  sending recorded.
* **Goods receipts.** Receive a whole order or part of one, more than once, with
  stock and costs updated and every movement written down.
* **Goods on the way.** What has been ordered and not yet arrived is subtracted
  from what you need to reorder, and shown on the product screen with the date
  to expect it, so nothing is bought twice.
* **What things really cost.** Every delivery records the price actually paid,
  and nothing in that record is ever rewritten.
* **Reports.** Money committed, open orders, articles below their reorder point,
  and orders that are late.
* **Importing a price list.** A CSV from a supplier or a spreadsheet, read with
  its semicolons and comma decimals, shown to you in full before anything is
  written.

= What it is not =

It is not an ERP, and it does not try to be. No supplier accounting, no purchase
invoices, no payments, no MRP, no warehouse management. What it does is the
short path from "this is running out" to "it is on its way".

= Free and Pro =

The free plugin is a complete tool, not a trial: a shop with one supplier can
run its buying on it and never pay anything. The Pro add-on is for shops that
need forecasting from sales history, automatic draft orders, weighted average
cost, cost history, supplier comparison, approval workflow and notifications.

== Installation ==

1. Install and activate WooCommerce.
2. Install and activate OxySuppliers.
3. Go to WooCommerce → Purchasing and add your first supplier.

== Frequently Asked Questions ==

= Does it work with HPOS? =

Yes. The plugin never touches WooCommerce's order tables and reads sales orders
only through the official API, so it works with the high performance order
storage turned on or off.

= Does receiving goods change my stock? =

Yes, unless you turn that off in the settings, and only for products that have
WooCommerce stock management enabled. Every change is recorded with the value
before and after, and a receipt can be reversed by an opposite movement rather
than by deleting anything.

= Can I receive part of an order? =

Yes, as many times as the deliveries arrive. The plugin will not let the same
receipt be recorded twice, even if the page is reloaded or submitted twice.

= What happens to my data if I uninstall the plugin? =

Nothing is removed unless you have explicitly asked for it in the settings. A
purchase order is a document, and documents should not disappear because a
plugin was deleted.

= I use OxyProfit. Do the two work together? =

Yes, and you do not have to do anything: OxyProfit picks up what your suppliers
actually charged, which beats a cost typed into a product screen months ago. If
OxyProfit is not installed, nothing changes and nothing breaks.

= Will importing a price list overwrite what I have? =

Not before you have seen it. The file is read, and you are shown what would be
created, what would be changed and which rows have something wrong with them.
Nothing is written until you say so.

== Screenshots ==

1. What to reorder: what is running low, who supplies it, what it costs, how many to buy — and what is already on its way, so nothing is bought twice.
2. The purchase orders, with what each one is worth and what stage it has reached.
3. One order: the lines, the supplier's own codes, and the totals that go on the document.
4. Receiving what has arrived, part of an order at a time, with the price actually charged next to the price that was ordered.
5. The suppliers, with their terms and lead times.
6. The Suppliers tab on a product: who sells it, at what price, with what minimum, multiple and pack size — and which of them is the preferred one.
7. The four reports the free plugin gives you.

== External services ==

This plugin is not in the WordPress.org directory, so it asks the site it is distributed from, oxywp.com, whether a newer version exists.

* What is requested: one small file, https://oxywp.com/downloads/oxysuppliers-for-woocommerce.json, when WordPress checks for updates (about twice a day) and when you open the Updates screen. When you choose to update, the new package is downloaded from the same site and compared with its published checksum before it is installed.
* What is sent: the plugin's name and version, in the User-Agent of the request. Nothing about your site: no address, no email, no usage data. As with any request, the server sees the IP address it comes from.
* How to switch it off: add `define( 'OXYWP_DISABLE_UPDATE_CHECKS', true );` to wp-config.php. The plugin then asks nothing at all, and new versions are installed by hand.

oxywp.com is run by Oxysoft. Privacy policy: https://oxywp.com/privacy.html

== Changelog ==

= 0.1.3 =
* Updates arrive on their own. This plugin is not in the WordPress.org directory, so until now a site was never told that a new version existed: from this one on WordPress shows it on the Plugins screen like any other update, and the package is checked against its published checksum before it is installed. "External services" below says exactly what is asked and how to switch it off.
* The package carries its PDF engine again. The 0.1.2 download was built without it, so a purchase order could not be printed as a PDF or attached to the email on sites installed from that zip. Orders, suppliers and stock were never affected; the PDF comes back with this update.
* The HTML parser bundled with the PDF engine is updated to masterminds/html5 2.15.1, which closes the security advisories published against the earlier version.
* The Italian translation is loaded on WordPress 6.5 and 6.6 as well: there the plugin stayed in English, because those versions do not look inside a plugin for its language files.
* Tested with WordPress 7.2 and WooCommerce 11.4.

= 0.1.2 =
* Italian translation included: 320 strings, in the words a warehouse already uses.
* The version number now says the same thing in all three places it is declared. The header and the readme said 0.1.1 while the plugin told itself 0.1.0.

= 0.1.1 =
* Extension API 1.4: the paid add-on can now read, order by order, the date a supplier promised against the date the goods arrived. Both were already being recorded; nothing new is stored.

= 0.1.0 =
* First public release.
* Suppliers, with addresses, contacts, payment terms, lead times and minimum order values.
* A price list per product and per variation: several suppliers, each with their own code, cost and terms, and one of them preferred.
* Minimum order quantity, order multiple and pack size applied together, so a suggested quantity is one the supplier will actually accept.
* One reordering screen: what is below its reorder point, who supplies it, what it costs, how many to buy — the same seven queries whether it shows five rows or two hundred.
* Goods already ordered and not yet arrived subtracted from what needs buying, and shown on the product screen with the date to expect them.
* Purchase orders by hand, or built from the reordering screen and grouped by supplier.
* A PDF document for each order, and an email you send from the screen, with the sending recorded.
* Goods receipts, whole or partial, as many times as the deliveries arrive — defended four times over, so the same form sent twice moves the stock once.
* A delivery entered by mistake is undone by an opposite entry, never by deleting one: both stay, and the stock goes back.
* What was really paid recorded on every delivery, in a record nothing ever rewrites.
* Four reports: money committed, open orders, articles below their reorder point, and orders that are late.
* Price list import from a CSV file, with a preview before anything is written: byte order marks, semicolons and comma decimals all read.
* A read-only REST API under oxysuppliers/v1, each route with its own permission check.
* An audit trail of every order, every delivery and every stock movement, with the value before and after.
* Compatible with WooCommerce high performance order storage; the plugin never touches its order tables.
* Nothing is deleted on deactivation, and nothing on uninstall unless you switch it on first.
* No telemetry: the plugin sends nothing about the shop to any server of ours.
