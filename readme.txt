=== Block Roles ===
Contributors: shanerounce
Tags: blocks, roles, permissions, editor, gutenberg
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 0.43
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

A plugin to restrict block usage based on user roles.

== Description ==

Easily manage and restrict access to WordPress editor blocks based on user roles. Choose which blocks each role can see in the block editor, keeping the inserter focused for editors and contributors while administrators keep the full set.

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/`, or install the zip from Plugins > Add New.
2. Activate it through the Plugins screen.
3. Configure it from the plugin's settings screen where one exists.

== Frequently Asked Questions ==

= Where do I report a bug or ask for a feature? =

Open an issue on the plugin's GitHub repository.

== Changelog ==

= 0.43 =
* The release ZIP unpacks into acemedia-block-roles, matching the text domain and the earlier release, so uploading it upgrades the plugin in place.
* Security: only administrators (manage_options) can save or import block role settings. Before, the save and import requests checked the security token but not the user's role.
* Settings are cleaned the same way wherever they are saved.
* Plugin Check clean-up: direct file access guard, a script version, translator comments and escaped output. Tested up to WordPress 7.2.

= 0.42 =
* Initial public release.
