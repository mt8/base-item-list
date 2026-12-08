=== BASE Item List ===
Contributors: mt8.biz, shimakyohsuke, masakawai
Donate link: https://mt8.biz
Tags: BASE,ec,shortcode
Requires at least: 5.9
Tested up to: 7.2
Stable tag: 3.0.1
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Display BASE(https://thebase.in/) Item List by shortcode [BASE_ITEM]

== Description ==

Adds the shortcode [BASE_ITEM], which displays a list of items from your BASE (https://thebase.in/) shop.

= Shortcode parameters =

* q: Search keyword.
* fields: Fields to search, comma separated. Any of title, detail and categories (default: title,detail,categories).
* order: Sort key. Either list_order or modified (default: keyword relevance).
* sort: Sort direction. Either asc or desc (default: desc).
* limit: Number of items to display, up to 100 (default: 10).
* cache: How long the API result is cached, in seconds (default: 60).
* name: Cache name. Set a different name for each place you use the shortcode; the cache is stored under this name (default: cache).

= Output template =

The default template is `/template/base_items.php` in the plugin directory.

Copy this file into your active theme's directory to customize the output.

= Settings =

Enter your BASE API application details under BASE Item List in the admin menu.

Note: you need to apply for BASE API access beforehand. https://developers.thebase.in/

== Installation ==

1. Upload `base-item-list.zip` to the `/wp-content/plugins/` directory
2. Activate the plugin through the 'Plugins' menu in WordPress

== Screenshots ==

== Frequently Asked Questions ==

Not yet.

== Changelog ==

= 1.0.0 =
* Initial release

= 1.0.1 =
* Fixed readme.txt

= 1.0.2 =
* Bug fixes

= 1.0.3 =
* Tested with 4.8
* Documented shop_id

= 1.0.4 =
* Tested with 5.2
* Bug fixes
* Updated the descriptions on the admin screen

= 1.1.1 =
* Added the default CSS feature

= 1.1.2 =
* Tested with 5.6

= 1.1.3 =
* Added the sort parameter
* API failures are now written to the error log
* Tested with 5.7

= 1.1.4 =
* Added sorting by list_order

= 1.1.5 =
* CI/CD with GitHub Actions

= 1.1.6 =
* Removed unused files

= 1.1.7 =
* Removed unused files

= 1.1.8 =
* Code cleanup

= 1.2 =
* Released API authentication as a beta feature

= 1.2.2 =
* Updated the beta feature

= 2.0.0 =
* Removed the discontinued search API

= 2.0.1 =
* Added a security check to BASE authentication

= 2.0.2 =
* Tested up to 6.2

= 2.0.3 =
* Added the fields shortcode parameter: https://docs.thebase.in/docs/api/items/search Props to masakawai

= 3.0.0 =
* Replaced the admin screen with a React UI built on @wordpress/components
* Settings are saved and authentication is started through the REST API (base-item-list/v1)
* Added unit tests (PHPUnit, PHPCS, Jest) and CI
* Merged the duplicated submenus into one
* The error log now shows when the error occurred
* Tested up to 6.9.4

= 3.0.1 =
* Tested up to 7.2
* The access token is no longer written to the error log when an API request fails
* Added the License header and a version to the default stylesheet
* Translated readme.txt into English
