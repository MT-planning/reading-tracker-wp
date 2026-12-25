=== MTP Reading Tracker – Reading Guide for Dyslexia ===
Contributors: junyabuki
Tags: accessibility, reading, reading guide, dyslexia, a11y
Requires at least: 6.3
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 0.2.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Helps visitors with dyslexia and other reading difficulties keep their place: the page is dimmed except for a reading band that follows the pointer.

== Description ==

MTP Reading Tracker adds a small button to your site. Visitors who find long text hard to follow – for example people with dyslexia, attention difficulties or low vision – can turn on a reading guide: the page is dimmed except for a band that follows the mouse pointer or finger, so they can keep their place line by line.

Visitors can adjust the guide from its panel:

* Four color themes, or your own colors and opacity for the reading band and the mask
* Thickness of the reading band
* Line-by-line mode (beta): move one line at a time with the arrow keys or on-screen buttons
* Double-click the band to keep it in place
* "Sharper text" mode (multiply blending)
* Vertical writing mode (for Japanese vertical text)
* Text size, line spacing and font of the post content
* Keyboard shortcuts: Alt + Shift + G (show / hide), Alt + Shift + F (full screen), Esc (hide)

As the site owner you can choose, under Settings > MTP Reading Tracker:

* Where the guide is available: all pages, or only single pages of selected content types
* Per post / page override: show or hide the guide from the edit screen
* Button position, which features are available, and the content area that text changes apply to
* The initial guide settings visitors see first

The guide is drawn in its own Shadow DOM, so it does not interfere with your theme's styles. The script is bundled with the plugin; nothing is loaded from external servers.

= Privacy =

This plugin does not collect personal data, does not use cookies and does not send anything to external servers. Visitors' own guide settings are stored only in their browser (localStorage and sessionStorage).

= Third-party library =

This plugin bundles [@mt-planning/reading-tracker](https://github.com/MT-planning/reading-tracker) (MIT License, © MT-planning, Ltd.). `assets/js/reading-tracker.js` is its unminified source build; `assets/js/reading-tracker.min.js` is the minified version that is loaded on the front end.

== Installation ==

1. Install the plugin from Plugins > Add New, or upload the `mtp-reading-tracker` folder to `/wp-content/plugins/`.
2. Activate the plugin.
3. Adjust the settings under Settings > MTP Reading Tracker if needed.

== Frequently Asked Questions ==

= Text size does not change. =

The text size is changed by scaling the root font size (`html { font-size }`). If your theme sets font sizes in fixed `px`, the text will not get larger.

= The layout breaks when line spacing or font is changed. =

By default, line spacing and font changes apply to the whole page. Set "Content area" to a selector that matches only your post content, for example `.entry-content, .wp-block-post-content`, which fits most classic and block themes.

= Can I control where the guide appears from code? =

Use the `mtp_rt_enabled` filter (return `false` to disable it on the current request), and the `mtp_rt_library_options` filter to change the options passed to `ReadingTracker.init()`.

== Changelog ==

= 0.2.0 =
* Bundles @mt-planning/reading-tracker 0.2.0.
* New: four color themes, with a "Customize" section for your own colors.
* New: line-by-line mode (beta), off by default. It can be turned on in the guide panel or on the settings screen.
* New: double-click the reading band to keep it in place. Move the pointer out of the band and back to release it.
* Changed: clicking the guide button opens the panel and also turns the guide on.
* Changed: new initial colors and band size (50 px). If you have already saved the settings screen, your values are kept.
* Changed: the reading band can now be up to 800 px.

= 0.1.0 =
* First release. Bundles @mt-planning/reading-tracker 0.1.1.
