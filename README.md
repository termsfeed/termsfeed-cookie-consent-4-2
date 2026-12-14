# TermsFeed Free Cookie Consent 4.2

[TermsFeed Free Cookie Consent](https://www.termsfeed.com/cookie-consent/) is a free cookie consent banner script. You generate its code on the TermsFeed website, paste it into your pages, and tag the scripts that wait for the visitor's consent. This README documents version 4.2.0, the version the generator gives.

**For a consent log, rules that follow each visitor's location, and vendor changes with no code edit, use [TermsFeed Privacy Consent](https://www.termsfeed.com/privacy-consent/) (CMP).** It is a hosted consent management platform: you set it up in the TermsFeed app and add 1 script to the head of every page. Privacy Consent records every answer in a consent log you export as CSV, detects each visitor's country and applies the rules for it, honors Global Privacy Control (GPC) with no code from you, holds videos, maps, and social posts behind a placeholder, and sends the Google Consent Mode v2 signals of the vendors you add from its Google templates.

## Quick install and configure

**Set up Free Cookie Consent in 5 steps: create the code, paste it on every page, tag your scripts, set your options, and check that optional scripts wait for consent.** Each step links to its full section in the documentation below.

**1. Create the code.** Open the generator at [termsfeed.com/cookie-consent](https://www.termsfeed.com/cookie-consent/) and choose the consent type, your website name, the layout, the color palette, the language, and your Privacy Policy link. Keep express consent for any site with visitors from the European Union, the United Kingdom, or Switzerland.

**2. Paste the code before `</body>` on every page.** Use the site-wide slot of your platform, such as `layout/theme.liquid` on Shopify or **Code Injection** > **Footer** on Squarespace ([Install](#install)). Keep both script tags and the `<noscript>` line, and keep the "Update cookies preferences" link with the id `open_preferences_center`, so visitors change or withdraw consent from any page.

```html
<script type="text/javascript" src="https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js" charset="UTF-8"></script>
<script type="text/javascript" charset="UTF-8">
document.addEventListener('DOMContentLoaded', function () {
cookieconsent.run({"notice_banner_type":"headline","consent_type":"express","palette":"light","language":"en","page_load_consent_levels":["strictly-necessary"],"website_name":"Example Store","website_privacy_policy_url":"https://www.example.com/privacy-policy"});
});
</script>
<noscript>Free cookie consent management tool by <a href="https://www.termsfeed.com/">TermsFeed Generator</a></noscript>

<a href="#" id="open_preferences_center">Update cookies preferences</a>
```

**3. Tag your scripts.** Set `type="text/plain"` and add `data-cookie-consent` with one of the 4 categories, `strictly-necessary`, `functionality`, `tracking`, or `targeting`, on each third-party script. A tagged script runs only after the visitor accepts its category, and an untagged script runs before consent ([Tag your scripts](#tag-your-scripts)).

```html
<script type="text/plain" data-cookie-consent="tracking" async src="https://analytics.example.com/script.js"></script>
```

**4. Set your options.** Every setting is a key of the object you pass to `cookieconsent.run()`. Change a value in the second script tag, then publish the page. These are the options most sites change; every option is in [Configuration options](#configuration-options).

| Option | Values | Default | What it changes |
| --- | --- | --- | --- |
| `consent_type` | `"express"`, `"implied"` | `"express"` | Which tagged scripts run before the answer, and which buttons show ([Express and implied consent](#express-and-implied-consent)) |
| `notice_banner_type` | `"headline"`, `"simple"`, `"interstitial"`, `"standalone"` | `"headline"` | The layout of the consent banner ([Banner layouts](#banner-layouts)) |
| `palette` | `"light"`, `"dark"` | `"light"` | The colors of the consent banner and the Preferences Center ([Colors and custom CSS](#colors-and-custom-css)) |
| `language` | A language code, such as `"de"` | Not set: the browser language, then English | The language of every text ([Languages](#languages)) |
| `website_privacy_policy_url` | An absolute URL | None | The Privacy Policy link in the Preferences Center |
| `notice_banner_purposes_levels` | A list of categories | All 4 categories | The categories the consent banner and the Preferences Center show ([The 4 cookie categories](#the-4-cookie-categories)) |
| `cookie_domain` | A domain, such as `"example.com"` | The page hostname only | Shares one answer across your subdomains, when every subdomain sets the same value ([Subdomains](#subdomains)) |
| `cookie_duration` | Whole days | `365` | How long an answer lasts ([How long consent is stored](#how-long-consent-is-stored)) |

**5. Check that optional scripts wait.** Publish the page and clear any page cache. Open a private window, open DevTools, select the Network tab, type the host of a tagged script in the filter box, and load your site. The consent banner shows and no request to that host appears; after a click on "I agree", requests to that host appear with no page reload ([Check the installation](#check-the-installation)).

Send Google Consent Mode v2 signals with [Google Consent Mode v2](#google-consent-mode-v2), and copy the code of common tools from [Vendor recipes](#vendor-recipes).

## Contents

- [How Free Cookie Consent works](#how-free-cookie-consent-works)
- [Install](#install)
  - [Hosted by TermsFeed](#hosted-by-termsfeed)
  - [Self-host](#self-host)
  - [WordPress](#wordpress)
  - [Shopify](#shopify)
  - [Wix](#wix)
  - [Squarespace](#squarespace)
  - [Webflow](#webflow)
  - [Static site](#static-site)
  - [Other platforms](#other-platforms)
  - [Check the installation](#check-the-installation)
- [Tag your scripts](#tag-your-scripts)
  - [The 4 cookie categories](#the-4-cookie-categories)
- [Configure](#configure)
  - [Configuration options](#configuration-options)
  - [Banner layouts](#banner-layouts)
  - [Banner text](#banner-text)
  - [Colors and custom CSS](#colors-and-custom-css)
  - [Languages](#languages)
  - [Express and implied consent](#express-and-implied-consent)
  - [How long consent is stored](#how-long-consent-is-stored)
  - [Preferences center link](#preferences-center-link)
  - [Reload after consent](#reload-after-consent)
  - [Subdomains](#subdomains)
- [Integrations](#integrations)
  - [Google Consent Mode v2](#google-consent-mode-v2)
  - [Category mapping](#category-mapping)
  - [Embeds and iframes](#embeds-and-iframes)
  - [Vendor recipes](#vendor-recipes)
- [Developers](#developers)
  - [API reference](#api-reference)
  - [Callbacks and DOM events](#callbacks-and-dom-events)
  - [Read the consent state](#read-the-consent-state)
  - [Content Security Policy](#content-security-policy)
  - [DOM and CSS reference](#dom-and-css-reference)
  - [Single-page applications](#single-page-applications)
  - [Versions and upgrades](#versions-and-upgrades)
- [Compliance](#compliance)
  - [Cookie banner laws in the EU, UK, and US](#cookie-banner-laws-in-the-eu-uk-and-us)
  - [Reject button and cookie walls](#reject-button-and-cookie-walls)
  - [Prove consent with your own log](#prove-consent-with-your-own-log)
  - [Google AdSense and the IAB TCF](#google-adsense-and-the-iab-tcf)
  - [What Cookie Consent does not do](#what-cookie-consent-does-not-do)
- [Troubleshooting](#troubleshooting)
  - [The banner does not appear](#the-banner-does-not-appear)
  - [Ad blockers and CSP hide the banner](#ad-blockers-and-csp-hide-the-banner)
  - [The banner covers content or shifts the layout](#the-banner-covers-content-or-shifts-the-layout)
  - [The banner reappears on every page](#the-banner-reappears-on-every-page)
  - [The banner reappears on a subdomain](#the-banner-reappears-on-a-subdomain)
  - [Callbacks do not fire or fire twice](#callbacks-do-not-fire-or-fire-twice)
  - [Google Consent Mode stays denied](#google-consent-mode-stays-denied)
  - [Accents and special characters look garbled](#accents-and-special-characters-look-garbled)
  - [The preferences center does not open](#the-preferences-center-does-not-open)
  - [Scripts run before consent](#scripts-run-before-consent)
  - [2 cookie banners appear](#2-cookie-banners-appear)
- [FAQ and support](#faq-and-support)
- [Credits link](#credits-link)
- [Disclaimer](#disclaimer)
- [License](#license)

## How Free Cookie Consent works

**[TermsFeed Free Cookie Consent](https://www.termsfeed.com/cookie-consent/) is a free cookie banner script that, by default, holds each optional script you tag until the visitor accepts its category.** You create the code in the TermsFeed generator and paste it into every page. Every setting is an option of one JavaScript object that you pass to `cookieconsent.run()`, with no dashboard and no account. The address `https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js` serves version 4.2.0, and the 4.2.0 in it is the version your site runs.

The EU ePrivacy Directive and the UK Privacy and Electronic Communications Regulations (PECR) require consent before a site stores or reads information on a device, unless it is strictly necessary. Setup takes about 35 minutes: install the code, tag your scripts, and run the checks.

**What a visitor sees.** A visitor who has not answered sees the consent banner, titled "We use cookies", on every page until they answer. In express mode with the generator defaults, its 3 buttons read "I agree", "I decline", and "Change my preferences". It has no close button and ignores the Escape key. "I agree" accepts every category you use, and "I decline" rejects every category except `strictly-necessary`.

**The Preferences Center.** "Change my preferences" opens a dialog titled "Cookies Preferences Center", with a "Your privacy" tab, one tab and switch per category you use, and a "More information" tab. "Save my preferences" saves the switches as the visitor left them, untouched ones included. By default, the close button or the Escape key closes the dialog and discards unsaved changes.

**What the browser stores.** Cookie Consent writes 3 first-party cookies and nothing else: no `localStorage` and no server record. `cookie_consent_level` holds the choice for each of the 4 categories, `cookie_consent_user_accepted` reads `true` once the visitor answers, and `cookie_consent_user_consent_token` holds a 12-character token. Consent lasts 365 days (12 months) by default, counted from the last write, and 7 days in Safari, which caps cookies written by JavaScript. No change to an option other than `demo` shows the consent banner again to visitors who answered.

**How tagged scripts wait.** A tagged script is a `<script>` element with `type="text/plain"` and a `data-cookie-consent` attribute that names 1 of the 4 categories. The browser does not run a `text/plain` script, so it waits in the page. In express mode, only `strictly-necessary` tagged scripts run before the answer, unless the `page_load_consent_levels` option lists more categories. A click on "I agree" runs the waiting scripts at once, by default with no page reload. Untagged scripts run before consent.

**What a withdrawal does.** Tagged scripts stop from the next page load. Scripts that already ran keep running on the current page, unless `page_refresh_confirmation_buttons` reloads it. Cookie Consent does not delete cookies other scripts set.

Cookie Consent does not send consent signals of its own, so your callback code passes the choice to each vendor, as [Category mapping](#category-mapping) shows. It shows the same consent banner to every visitor, wherever the visitor is, and keeps no record of consent on a server. Check every limit before you start in [What Cookie Consent does not do](#what-cookie-consent-does-not-do).

## Install

**Installing Cookie Consent takes 4 steps and about 15 minutes: create the code, keep the preferences link, tag your scripts, and confirm that optional ones wait for consent by default.** Without tagged scripts, the consent banner shows but every script still runs before consent. The code is the same on every platform, and only the place you paste it changes: the site-wide slot of your platform, so it prints on every page.

| Platform | Where the code goes | Paid plan for site-wide code |
| --- | --- | --- |
| Shopify | `layout/theme.liquid` in the theme code editor | A plan with the theme code editor |
| WordPress | The footer box of a code plugin, or `wp_footer` in a child theme | No on self-hosted WordPress; WordPress.com needs a plan that allows plugins |
| Wix | **Settings** > **Custom Code**, **Body - end**, all pages | Yes, a Premium plan with a connected domain |
| Squarespace | **Code Injection** > **Footer** | Yes, Core, Plus, or Advanced |
| Webflow | **Site settings** > **Custom code** > **Footer code** | Yes, a Site plan or a paid Workspace plan |
| Static site generators | The base layout of Hugo, Jekyll, Eleventy, Gatsby, or Docusaurus | No |
| Other platforms | The site-wide slot of Drupal, Ghost, Framer, HubSpot CMS, BigCommerce, or Blogger | Depends on the platform |

A JavaScript framework takes the code in its HTML shell or root layout, and `cookieconsent.run()` runs once per page load. Set up React, Next.js, Vue, Nuxt, Angular, SvelteKit, Astro, or Turbo Drive with [Single-page applications](#single-page-applications).

### Hosted by TermsFeed

**Load Cookie Consent from `www.termsfeed.com` with the code the TermsFeed generator writes, so your pages get every fix TermsFeed ships to 4.2.0.** You need write access to your site template and a list of the third-party scripts it loads, such as Google Analytics 4, the Meta Pixel, or a chat widget. The checks name the tabs of Chrome DevTools; Firefox and Safari show cookies on a tab named Storage instead of Application.

**Step 1: Create the code and paste it before `</body>`.** Create the code in the generator at [termsfeed.com/cookie-consent](https://www.termsfeed.com/cookie-consent/), which asks for the consent type, your website name, the layout, the color palette, the language, and your Privacy Policy link. Keep express consent for any site with visitors from the European Union, the United Kingdom, or Switzerland. The generator writes 2 script tags, plus any script you add in its optional step.

```html
<!-- Cookie Consent by TermsFeed https://www.TermsFeed.com -->
<script type="text/javascript" src="https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js" charset="UTF-8"></script>
<script type="text/javascript" charset="UTF-8">
document.addEventListener('DOMContentLoaded', function () {
cookieconsent.run({"notice_banner_type":"headline","consent_type":"express","palette":"dark","language":"en","page_load_consent_levels":["strictly-necessary"],"notice_banner_reject_button_hide":false,"preferences_center_close_button_hide":false,"page_refresh_confirmation_buttons":false,"website_name":"Example Store"});
});
</script>

<noscript>Free cookie consent management tool by <a href="https://www.termsfeed.com/">TermsFeed Generator</a></noscript>
<!-- End Cookie Consent by TermsFeed https://www.TermsFeed.com -->

<!-- Below is the link that users can use to open Preferences Center to change their preferences. Do not modify the ID parameter. Place it where appropriate, style it as needed. -->

<a href="#" id="open_preferences_center">Update cookies preferences</a>
```

The generator writes the address without `https:`, and it loads the same file either way. Keep both scripts, because Cookie Consent stops working when one is missing, and keep the `<noscript>` line and `charset="UTF-8"`. `www.termsfeed.com` sends the script as UTF-8, so translations render correctly whatever your page encoding.

The generator writes `page_load_consent_levels` as `["strictly-necessary"]` for express consent and as all 4 categories for implied consent. It always writes `language`, which overrides the browser language, and `palette`, while Cookie Consent without that option uses the light palette. Change any option with [Configuration options](#configuration-options).

**Step 2: Keep the link that reopens the Preferences Center.** Keep the "Update cookies preferences" link on every page, so visitors change or withdraw consent as easily as they gave it. A click on any element with the id `open_preferences_center` opens the Preferences Center, content added after the page loads included, because Cookie Consent checks the id on every click. Move, reword, and style the link, but keep the id. Open the Preferences Center from a menu item, a button, or a class with [Preferences Center link](#preferences-center-link).

**Step 3: Tag your third-party scripts.** Set `type="text/plain"` and add `data-cookie-consent` with its category on each third-party script, and replace the scripts your platform or plugins add with tagged copies where the platform allows it. Keep the `async` of an external script unless inline code after it uses the library.

```html
<script type="text/plain" data-cookie-consent="tracking" async src="https://analytics.example.com/script.js"></script>
```

Google Analytics 4 takes the same 2 attributes for basic consent mode, or loads untagged for advanced consent mode. Tag every other script with [Tag your scripts](#tag-your-scripts), and copy the Google tag from [Google Analytics 4](#google-analytics-4).

**Step 4: Confirm that optional tagged scripts wait.** Publish the template and clear any page cache. With express consent and `page_load_consent_levels` at its default, check one tagged script in Chrome. Leave out an untagged Google tag under Consent Mode, which sends `collect` requests with `gcs=G100` before the answer by design.

1. Close every private window, open a new one, open DevTools, and select the Network tab.
2. Type the host of the tagged script in the filter box, then load your site.
3. Confirm that the consent banner shows and that no request to that host appears.
4. Click the "I agree" button, and confirm that requests to that host appear with no page reload.

**Where the code goes in the page.** The code works anywhere in the page, above or below the scripts you tag, because the generated code calls `run()` on `DOMContentLoaded`. Before `</body>`, the page content renders first. The generator text says right after the opening `<body>` tag, which works as well. Cookie Consent reads the tagged scripts once, when it starts, so a tagged script your code adds later never runs.

Keep a single copy of the code on each page. A second copy or a second `cookieconsent.run()` call does nothing, and the first Cookie Consent keeps its own options. A code box on a single page covers that page only.

### Self-host

**TermsFeed does not recommend self-hosting Cookie Consent, because a copy on your server does not get the updates and bug fixes TermsFeed ships.** TermsFeed ships each fix to 4.2.0 in place, under the same version number, and a copy stays as it was on the day you downloaded it. Replace a text without a copy with [Banner text](#banner-text).

| What changes | Hosted by TermsFeed | Copy on your server |
| --- | --- | --- |
| Fixes to 4.2.0 | Reach your pages on the next page load | Reach them only after you download the file again |
| Requests to `www.termsfeed.com` | The loader, the script, and a ping with the page hostname | None, so a DNS blocklist of `www.termsfeed.com` does not stop it |
| Return value of `cookieconsent.run()` | Lost, because the loader runs it later | The Cookie Consent object |

1. Download `https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent-code.js` and save it as `cookie-consent.js`.
2. Upload it to a folder your site serves, such as `/js/cookie-consent.js`, as `text/javascript` with UTF-8, because the file holds the translations as UTF-8 text.
3. Replace the TermsFeed address in the first `<script>` tag of the generator block with the address of your file. Keep `charset="UTF-8"`, and do not add `async`, so the file runs before `run()`.
4. Publish, clear your page cache, and in a new private window filter the Network tab for `termsfeed`. No request appears.

A Content Security Policy then lists your own host in `script-src` instead of `https://www.termsfeed.com` ([Content Security Policy](#content-security-policy)). To upgrade, download the file again and apply your text changes to it again.

### WordPress

**Paste the Cookie Consent code into the WordPress footer, move your tracking code out of plugins, and tag it.** WordPress core does not show a consent banner or add tracking, and plugins add the tracking. Setup takes 5 steps and about 15 minutes. Log in as an Administrator, and use a header and footer code plugin such as WPCode, or a child theme, because a theme update replaces edits to the parent theme. The TermsFeed AutoTerms plugin loads the same script through its Cookie Consent kit, so use the kit instead of a second copy where you run it.

1. Paste the code site-wide. In WPCode, open **Code Snippets** > **Header & Footer**, paste the block into the **Footer** box, and click **Save Changes**. In a child theme, print it from a `wp_footer` action at the end of `functions.php`. Add `"open_preferences_center_selector":"#open_preferences_center, .open-cookie-preferences"` to `run()`, which the generator never writes, so the menu link of step 4 works.
2. Turn off the tracking plugins print. In Site Kit by Google, MonsterInsights, a tag manager plugin, or a pixel plugin, turn off the setting that prints its script. In Site Kit, turn off "Place Google Analytics code" under **Settings** > **Connected Services** > **Analytics** > **Edit**. Turn off "Let Site Kit place code on your site" for Tag Manager, and disconnect Ads. Leave its "Consent mode" off, because it needs the WP Consent API, which Cookie Consent does not implement. Paste each snippet, tagged, into the footer code from the [Vendor recipes](#vendor-recipes).
3. Tag a script a plugin enqueues. Use the `script_loader_tag` filter for a plugin with no off setting. A script printed with `id="example-analytics-js"` has the handle `example-analytics`.
4. Add a menu link. WordPress menus take no id, so add a "Cookie settings" Custom Link with the URL `#` and the CSS class `open-cookie-preferences`. In a classic theme, tick **CSS Classes** in **Screen Options** of **Appearance** > **Menus**. In a block theme, use **Advanced** > **Additional CSS class(es)** of the link in the Navigation block.
5. Clear every cache and test. Purge your caching plugin, hosting cache, and CDN, then run [Check the installation](#check-the-installation) in a private window, because page caches skip logged-in users.

```php
add_filter( 'script_loader_tag', function ( $tag, $handle, $src ) {
	$handles = array(
		'example-analytics' => 'tracking',
		'example-ads'       => 'targeting',
	);
	if ( ! isset( $handles[ $handle ] ) ) {
		return $tag;
	}
	$tag = preg_replace( '/\stype=("|\')[^"\']*\1/', '', $tag );
	return str_replace( '<script', '<script type="text/plain" data-cookie-consent="' . $handles[ $handle ] . '"', $tag );
}, 10, 3 );
```

The filter tags the inline code WordPress adds before and after the script too. A plugin that prints its script without enqueueing it never reaches the filter, so turn that output off.

A page speed plugin that delays scripts shows the consent banner only after the first scroll, click, or key press. Exclude `www.termsfeed.com/public/cookie-consent/` and `cookieconsent.run` under "Delay JavaScript execution" > "Excluded JavaScript Files" in WP Rocket, or in "JS Deferred / Delayed Excludes" in LiteSpeed Cache. WP Rocket "Combine JavaScript files" runs a tagged external script without consent, so add its address to "Excluded JavaScript Files" under "Minify JavaScript files".

### Shopify

**Paste the Cookie Consent code into `theme.liquid`, tag the scripts in your theme, and grant consent in the Shopify Customer Privacy API.** Setup takes 5 steps and about 15 minutes, with permission to edit themes. The [Shopify Starter plan](https://help.shopify.com/en/manual/intro-to-shopify/pricing-plans/plans-features/shopify-starter-plan) comes with the Spotlight theme only, and Shopify states that other themes and customization options are not available on it.

1. Paste the code. Go to **Online Store** > **Themes**, select **Duplicate** in the menu of your current theme to keep a backup, then **Edit code**. Open `layout/theme.liquid`, paste the code directly above `</body>`, and click **Save**. Every storefront page of an Online Store 2.0 theme shares this layout, apart from the password page and the checkout.
2. Tag the theme scripts. Tag each tracker in `theme.liquid` and the **Snippets** folder, such as `googletagmanager.com`, `connect.facebook.net`, or `clarity.ms`. App embeds add scripts outside the theme code, under **Edit theme** > **App embeds**.
3. Remove the Shopify consent banner. In **Settings** > **Customer privacy**, click "Cookie banner", then "Remove cookie banner" in the horizontal menu, and **Remove**. Then select every region with "Set custom banner regions", or **Edit** in the Regions section, and click **Save**, so Shopify tools wait for consent everywhere. The [Shopify customer privacy settings](https://help.shopify.com/manual/privacy-and-security/privacy/customer-privacy-settings/privacy-settings) list the option for stores with a third-party consent banner, though not every store shows it.
4. Forward consent to the Customer Privacy API. Paste the helper script before the inline `run()` script, and add the `callbacks` and `callbacks_force` keys to your `run()` call. `analytics` follows `tracking`, `marketing` and `sale_of_data` follow `targeting`, and `preferences` follows `functionality`.
5. Place the preferences link. Move the generator link into the footer section in the **Sections** folder, keep the id, and relabel it "Cookie settings".

```html
<script type="text/javascript">
function setShopifyConsent(consent) {
  if (!window.Shopify || !window.Shopify.loadFeatures) {
    return;
  }
  window.Shopify.loadFeatures(
    [{ name: 'consent-tracking-api', version: '0.2' }],
    function (error) {
      if (error) {
        throw error;
      }
      window.Shopify.customerPrivacy.setTrackingConsent(consent, function () {});
    }
  );
}
</script>
<script type="text/javascript" charset="UTF-8">
document.addEventListener('DOMContentLoaded', function () {
cookieconsent.run({
  /* your generator options, then: */
  "callbacks": {
    "scripts_specific_loaded": function (level) {
      switch (level) {
        case 'functionality':
          setShopifyConsent({ preferences: true });
          break;
        case 'tracking':
          setShopifyConsent({ analytics: true });
          break;
        case 'targeting':
          setShopifyConsent({ marketing: true, sale_of_data: true });
          break;
      }
    },
    "user_consent_saved": function (details, reason) {
      if (reason !== 'choice') {
        return;
      }
      var refused = {};
      if (!details.functionality) { refused.preferences = false; }
      if (!details.tracking) { refused.analytics = false; }
      if (!details.targeting) { refused.marketing = false; refused.sale_of_data = false; }
      if (Object.keys(refused).length) {
        setShopifyConsent(refused);
      }
    }
  },
  "callbacks_force": true
});
});
</script>
```

`callbacks_force: true` makes `scripts_specific_loaded` grant every accepted category, those with no tagged script included, and `user_consent_saved` sends `false` for each refused category, withdrawals included. After "I agree", `Shopify.customerPrivacy.currentVisitorConsent()` in the Console reads `yes` for every key; after "I decline", `no`. An empty value means `callbacks_force` is missing.

Cookie Consent does not control the checkout, which never loads `theme.liquid`, or apps and app embeds. The pixels in **Settings** > **Customer events** follow the Customer Privacy API, and server-side events such as the Meta Conversions API bypass every consent banner. A Google Analytics 4 tag in the theme and the Google & YouTube app together count each page view twice, so keep one.

### Wix

**Add the Cookie Consent code through Custom Code, tag the scripts you add there, and decide on the Wix consent banner.** Cookie Consent does not control Wix analytics, Wix session cookies, or the trackers in Marketing Integrations. Google Analytics, Google Tag Manager, the Meta Pixel, and the TikTok Pixel run only through Marketing Integrations. The [Wix Custom Code help page](https://support.wix.com/en/article/embedding-custom-code-on-your-site) says they "do not work through custom code". Custom Code needs a Premium plan with a connected domain (a Studio plan in Wix Studio). Setup takes 3 steps and about 20 minutes.

1. Add the code. Open **Settings** > **Custom Code** (**Development & integrations**), click **+ Add Custom Code**, and paste the code with the generator link. Select **All pages**, load the code once per visit, place it at **Body - end**, keep the code type **Essential**, and click **Apply**. Wix loads an Essential entry before any consent, which the consent banner needs.
2. Tag the scripts you add. Add each optional script as its own entry with the same settings, and only tools whose install guide supports Custom Code, such as HubSpot. HubSpot asks for an entry that loads on each new page, so with the entry loaded once it records the first page of each visit only. Copy the other HubSpot steps from [HubSpot](#hubspot).
3. Decide on the Wix consent banner. Keep it on, under **Privacy & Cookies**, when you use Wix Analytics or Marketing Integrations, and visitors answer 2 consent banners. Otherwise turn it off with its "Show banner" toggle, and Wix tools run under the default consent policy of the site, which allows every cookie type. Keep the Cookie Consent entry on **Essential** either way, because Wix loads an entry of another type only after the visitor accepts that type in the Wix consent banner.

```html
<script type="text/plain" data-cookie-consent="tracking" id="hs-script-loader" async defer src="https://js.hs-scripts.com/HUB_ID.js"></script>
```

Test the published site on its connected domain, because the Editor preview loads no `cookie-consent.js`. An entry that loads on each new page adds a second copy that does nothing, and its tagged scripts never run. An Embed HTML element runs its code in an iframe, which Cookie Consent never reads.

### Squarespace

**Paste the Cookie Consent code into Footer Code Injection, turn off the Squarespace cookie banner, and clear the built-in analytics field.** Code Injection is part of the Core, Plus, and Advanced plans and some legacy plans, not Basic. Squarespace runs no code on checkout pages. Setup takes 4 steps and about 20 minutes.

1. Paste the code. In **Pages** > **Custom Code** > **Code Injection** (**Website Tools** > **Code Injection** on 7.0), paste the code without the generator link into **Footer**, and click **Save**.
2. Turn off the Squarespace consent banner. In "Cookies & visitor data", switch off "Cookie Banner", select **Restrict** next to "Non-essential Cookies", and click **Save**, as the [Squarespace cookies article](https://support.squarespace.com/hc/en-us/articles/360001264507) shows. This stops Squarespace analytics cookies such as `ss_cvr` and `ss_cvt`, and leaves some Squarespace analytics data incomplete.
3. Clear the built-in Google Analytics field. In **Developer tools** > **External API keys**, delete the `G-` ID and click **Save**, because Squarespace prints that tag outside your code. Paste tagged copies into **Footer** after the Cookie Consent code.
4. Add a footer link. Add a **Code** block to the site footer with `<a href="#" id="open_preferences_center">Cookie settings</a>`.

Run [Check the installation](#check-the-installation), and confirm that no `ss_cvr` cookie exists before you answer.

### Webflow

**Paste the Cookie Consent code into the Footer code of your site settings, clear the built-in analytics integration, and add a preferences link.** Site-wide custom code needs an active Site plan or a paid Workspace plan (Core, Growth, Agency, or Freelancer) and the Site manager or Designer role. Setup takes 3 steps and about 20 minutes.

1. Paste the code. In **Site settings** > **Custom code**, paste the code without the generator link into **Footer code**, click **Save**, and publish to every domain. Custom code goes live on publish. Preview runs it only with its "Enable custom code" toggle on, from a `canvas.webflow.com` address.
2. Clear the Google Analytics integration. In **Site settings** > **Apps & Integrations** > **Google Analytics**, delete the measurement ID, save, and publish. Remove the Google site tools app too, which places the Google tag the same way. Paste tagged copies into **Footer code**, and tag scripts in Embed elements.
3. Add a preferences link. Add a **Text Link** "Cookie settings" with the URL `#` to the footer, type `open_preferences_center` in the **ID** field of **Element settings**, and publish. For a second link, use a class and `open_preferences_center_selector`, because an id belongs on one element only.

Webflow Analyze and Optimize track visitors through Webflow itself, with no script to tag. Select "Don't track by default" under **Insights** > **Settings** > **Tracking** and publish, as the [Webflow tracking settings article](https://help.webflow.com/hc/en-us/articles/33620965657107) shows, then add these keys to your `run()` call.

```js
"callbacks": {
  "scripts_specific_loaded": function (level) {
    switch (level) {
      case 'tracking':
        if (window.wf && window.wf.ready) {
          wf.ready(function () {
            wf.allowUserTracking({ activate: true });
          });
        }
        break;
    }
  },
  "user_consent_saved": function (details, reason) {
    if (reason === 'choice' && !details.tracking && window.wf && window.wf.ready) {
      wf.ready(function () {
        wf.denyUserTracking();
      });
    }
  }
},
"callbacks_force": true
```

Test on your published domain: an answer on the `webflow.io` address does not carry over, because the cookies belong to each hostname.

### Static site

**Paste the Cookie Consent code into the base layout of your static site generator, and every page you build carries the consent banner.** Static site generators ship no consent banner of their own, and Cookie Consent needs no plugin or build step.

| Generator | File that holds `</body>` | Theme analytics to turn off |
| --- | --- | --- |
| Hugo | `layouts/baseof.html` (0.146 and later) or `layouts/_default/baseof.html`, copied from the theme | Set `privacy.googleAnalytics.disable` to `true`; put the tagged copy in your own partial in `<head>` |
| Jekyll with Minima | `_layouts/base.html` (Minima 3) or `_layouts/default.html` (Minima 2.5), copied from the theme | Remove `google_analytics` from `_config.yml`; put the tagged copy in `_includes/custom-head.html` (Minima 3) or a copy of `_includes/head.html` |
| Eleventy | Your base layout, such as `_includes/layouts/base.njk` | Edit the include that holds the script |
| Gatsby | `setPostBodyComponents` in `gatsby-ssr.js` | Remove `gatsby-plugin-google-gtag`; pass the tagged copy to `setHeadComponents` |
| Docusaurus | The `scripts` option and a client module | Remove the `gtag` preset option or `@docusaurus/plugin-google-gtag`; add the tagged copy with `headTags` |

Gatsby places the block before `</body>`, outside the React tree it hydrates.

```jsx
// gatsby-ssr.js
const React = require("react")

const cookieConsentConfig = {
  notice_banner_type: "headline",
  consent_type: "express",
  palette: "dark",
  language: "en",
  page_load_consent_levels: ["strictly-necessary"],
  website_name: "Example Site",
}

exports.onRenderBody = ({ setPostBodyComponents }) => {
  setPostBodyComponents([
    <script key="cookie-consent-loader" type="text/javascript"
      src="https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js" charSet="UTF-8" />,
    <script key="cookie-consent-run" type="text/javascript" charSet="UTF-8"
      dangerouslySetInnerHTML={{
        __html: `document.addEventListener('DOMContentLoaded', function () { cookieconsent.run(${JSON.stringify(cookieConsentConfig)}); });`,
      }} />,
    <noscript key="cookie-consent-credits">
      Free cookie consent management tool by <a href="https://www.termsfeed.com/">TermsFeed Generator</a>
    </noscript>,
  ])
}
```

Docusaurus 3 loads the loader from `docusaurus.config.js` and runs `run()` from a client module, which checks for a browser because Docusaurus runs it during the build too.

```js
// docusaurus.config.js (excerpt)
export default {
  scripts: [{ src: 'https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js', charset: 'UTF-8' }],
  clientModules: ['./src/cookie-consent.js'],
};

// src/cookie-consent.js
import ExecutionEnvironment from '@docusaurus/ExecutionEnvironment';

if (ExecutionEnvironment.canUseDOM) {
  const startCookieConsent = function () {
    window.cookieconsent.run({ consent_type: 'express', language: 'en', page_load_consent_levels: ['strictly-necessary'] });
  };
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', startCookieConsent);
  } else {
    startCookieConsent();
  }
}
```

Move the generator link into your footer partial; in Docusaurus, use a `themeConfig.footer.links` item with an `html` key. Test the deployed build, because a development server leaves out production-only output such as the Jekyll analytics include. Search the built HTML for `googletagmanager.com`, and confirm that every matching `<script` tag carries `type="text/plain"` and that no minifier dropped the 2 attributes. Gatsby and Docusaurus switch pages without a reload, so follow [Single-page applications](#single-page-applications) for scripts a later page adds.

Cookie Consent writes host-only cookies unless you set `cookie_domain`, so a deploy preview on Netlify, Vercel, or Cloudflare Pages keeps its own answer. Set `cookie_domain` only in the production build, through `hugo.Environment` or `jekyll.environment`: on a preview hostname it stores no answer, and the consent banner returns on every page.

### Other platforms

**Paste the Cookie Consent code into the site-wide slot of your platform, turn off its consent banner, and replace its built-in tracking with tagged copies.**

| Platform | Where the code goes | What the platform adds |
| --- | --- | --- |
| Drupal 10 and 11 | `html.html.twig` of your theme or subtheme, before `</body>`, then clear the cache | The Google Tag or Google Analytics module: remove it, paste a tagged copy |
| Ghost | **Settings** > **Advanced** > **Code injection** > **Site footer** | None |
| Framer | Custom code, "End of `<body>`" placement | The **Google Analytics Measurement ID** field: clear it |
| BigCommerce | **Storefront** > **Script Manager** | A consent banner and analytics integrations |
| HubSpot CMS | **Settings** > **Content** > **Pages** > **Templates** > **Site footer HTML** | The HubSpot consent banner and tracking code |
| Blogger | **Theme** > **More** > **Edit HTML**, before `</body>` | A cookie notice, the Google Analytics field, ad gadgets |
| Kajabi | **Settings** > **Site details** > **Page scripts** > **Header Page Scripts** | None |
| Duda | **More** > **Settings** > **Body End HTML**, Team plan or higher | A cookie notification; turn it off in **Privacy Settings** |
| Weebly | **Settings** > **SEO** > **Footer Code** | A cookie notification; Weebly Support turns it off |
| Carrd | An Embed element, type "Code", style "Hidden", at "Body End", Pro Standard or higher | None |

Kajabi has only a header field, which works because `run()` waits for the page to finish parsing. Kajabi offer checkout and upsell pages run no page scripts. Paste the code and tagged scripts into **Settings** > **Payment settings** > **Checkout** > **Footer tracking code**, and turn off trackers on upsell pages. Duda warns that consent tools do not hold code in **Header HTML**, so use **Body End HTML**.

**HubSpot CMS.** HubSpot adds its tracking code outside the code you edit. Paste `<script>window.disableHubSpotCookieBanner = true;</script>` at the top of **Site header HTML**, and send each answer with Approach 1 of [HubSpot](#hubspot). Before you answer, the Application tab lists no `__hstc` cookie; after "I agree", `hubspotConsent` in the Console reads `true` for what you accepted. A `__hstc` cookie before the answer means the tracking code stores cookies before your grant, so use the HubSpot consent banner in place of Cookie Consent.

**Blogger.** Remove the Blogger cookie notice, which blocks no script, with `cookieChoices = {};` right after `<head>`. Blogger themes are XML, so wrap this script, and the inline `run()` script, in `CDATA` lines. Clear the Google Analytics field in **Settings**, remove the ad gadgets, and paste tagged copies.

```html
<script type="text/javascript">
//<![CDATA[
cookieChoices = {};
//]]>
</script>
```

**BigCommerce.** Run either the BigCommerce consent banner or Cookie Consent, never both. Keep the BigCommerce one, and remove Cookie Consent, when your trackers live in control panel integrations, such as its Google Analytics 4 integration that sends Google Consent Mode signals. Otherwise, clear **Cookie consent tracking** in **Settings** > **Security & Privacy**. Then create a Script Manager script with the placement "Footer", the location "All pages" (which covers the checkout), the category "Essential", and the type "Script". Paste the generator block and the tagged copies of your integrations into it.

**No site-wide slot.** Cookie Consent reads only the document it runs in, so code in a frame holds nothing in the page around it. GoDaddy Websites + Marketing places code inside a frame, Google Sites takes code only in a per-page embed, and Notion Sites documents no custom code field. Move such a site to a platform or plan with a site-wide slot.

Move the generator link into the site footer; a menu builder without an id field takes a class from [Preferences Center link](#preferences-center-link). Purge the platform cache, then run [Check the installation](#check-the-installation) on the home page and an inner page.

### Check the installation

**Run these checks in Chrome DevTools before launch and after each change to your scripts, in about 10 minutes.** Use a private window for every check, because a saved answer hides the consent banner. Private windows share their cookies while any of them is open, so close every one before you open a new one. The checks assume express consent with `page_load_consent_levels` at `["strictly-necessary"]` or left out.

Add `"debug": true` to your `run()` options while you test. The Console tab then shows lines such as these, each after a timestamp and a type.

| Console line | What it tells you |
| --- | --- |
| `JavaScript script with valid data-cookie-consent tag found, but not loaded yet: tracking` | Cookie Consent holds a tagged script of that category |
| `Invalid cookie-consent tag level for JavaScript script: <value>` | A misspelled or empty category, which never runs |
| `JavaScript script of the category "<category>" never runs: the category is not in notice_banner_purposes_levels` | The category is not one you use |

A `type="text/plain"` script without `data-cookie-consent` logs nothing, because Cookie Consent ignores it. Read every console line in [API reference](#api-reference).

1. **The consent banner appears.** Load 2 pages in a new private window, and confirm the 3 buttons on each. Filter the Network tab for `termsfeed.com` and reload: the loader `cookie-consent.js`, the script `cookie-consent-code.js`, and the ping appear. A missing request points to a wrong address or a Content Security Policy. A request missing only in your normal window points to an ad blocker, because a private window runs no extensions by default.
2. **Optional tagged scripts wait.** Filter on the host of each tagged script, such as `google-analytics.com`, `facebook.com`, or `clarity.ms`, and reload: nothing appears. Filter on `-domain:example.com -domain:*.termsfeed.com` with your hostname to list every other host. A tracker request before the answer, other than one a recipe expects, comes from an untagged, mistagged, or plugin-added script.
3. **Accepting runs them.** Click "I agree". The requests appear at once, with no reload, and the Elements tab shows each released script at the end of `<head>` with an `initial-data-cookie-consent` attribute.
4. **The browser stores the answer.** The Application tab lists the 3 cookies. Tick "Show URL-decoded" on `cookie_consent_level` to read `{"strictly-necessary":true,"functionality":true,"tracking":true,"targeting":true}`. In a new private window, click "I decline": `cookie_consent_level` reads `true` only for `strictly-necessary`, and a second page sends no request to the tagged host.
5. **The preferences link works.** Accept, click the link, and confirm the Preferences Center shows your saved answer. Turn off "Tracking cookies", click "Save my preferences", and load another page: the `tracking` host sends no request.

Under Google Consent Mode, an untagged Google tag sends `collect` requests with `gcs=G100` before the answer by design. After "I agree", they carry `gcs=G111` with `targeting` in use, or `gcs=G101` without it. Check the `_ga` cookie in the Application tab instead, which appears only after you accept.

Remove `"debug": true` once every check passes, then confirm these points on the live hostname over HTTPS. Every on/off option turns on with `true` or `"true"`.

| Check | How to confirm |
| --- | --- |
| `debug` and `demo` are off | Demo mode writes no cookies and shows the consent banner on every page load |
| `language` matches your pages | It holds the page language, such as `"de"`, or is removed so the browser language decides |
| Legal URLs are absolute | `website_privacy_policy_url` and `website_impressum_url` start with `https://`; a relative URL shows no link |
| `cookie_domain` fits | Set the parent domain, such as `"example.com"`, on every subdomain, or leave it out on a single hostname; a value for your live domain never matches `localhost` |
| `cookie_secure` | `true` only on a site served over HTTPS |
| Every optional script is tagged | Except a Google tag in advanced consent mode and a vendor whose recipe sends a consent command |
| No untagged copies | Your platform, plugins, apps, and tag manager no longer load the scripts you tagged |
| One copy on every page | The home, content, form, and account pages show the consent banner, and each source holds one `cookie-consent.js` tag and one `run()` call |

Fix a failed check with [The banner does not appear](#the-banner-does-not-appear), [Scripts run before consent](#scripts-run-before-consent), or [The Preferences Center does not open](#the-preferences-center-does-not-open).

## Tag your scripts

**Tag a script with `type="text/plain"` and `data-cookie-consent`, and Cookie Consent runs it only after the visitor accepts its category, in its default express mode.** Scripts tagged `strictly-necessary` run on every page load without an answer, as do the categories `page_load_consent_levels` lists. Tagging changes only `type` and `data-cookie-consent`: the script keeps its code and its other attributes. The Google Analytics 4 tag is 2 scripts, both tagged.

```html
<script type="text/plain" data-cookie-consent="tracking" async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script type="text/plain" data-cookie-consent="tracking">
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

**Find the scripts to tag.** Tag every script that sets a cookie, stores data in the browser, or sends data to another company, unless your site fails without it. A Google tag in advanced consent mode, and a vendor whose recipe sends a consent command, run untagged by design.

- **The page source.** Search for `<script`.
- **The Network tab.** In a new private window, filter on `-domain:example.com` with your hostname to list requests to other hosts.
- **The Application tab.** Before you answer, every cookie apart from the Cookie Consent cookies and your own login or cart comes from a script to tag, or from your server.
- **Your platform and tag manager.** Both add scripts the template does not show.

Cookie Consent releases a tag manager snippet as one script, and the tag manager then fires its tags by its own triggers. The categories are separate switches, so a container tagged `targeting` runs its `tracking` tags for a visitor who accepts `targeting` alone. Keep one category per container.

**Tag inline and external scripts.** Add both attributes to the opening tag and replace any `type`, such as `type="text/javascript"`. On an external script, keep `async`, `defer`, `id`, `integrity`, `crossorigin`, and every `data-*` attribute.

```html
<script type="text/plain" data-cookie-consent="functionality">
  console.log('This line runs only after the visitor accepts functionality.');
</script>
<script type="text/plain" data-cookie-consent="targeting" async src="https://example.com/ads.js"></script>
```

The generator tags scripts for you in its optional "Add your JavaScript scripts" step: select the category in "Type", paste the code into "Code", and click "Add this script". Replace your Cookie Consent code with the new code, and remove the untagged copy.

**Order and nonces.** Tagged scripts of one category run in page order, each added to the end of `<head>`. An external script without `async` holds the scripts after it in its category until it loads, fails, or 10 seconds pass. Leave `async` off a library that later inline code uses. Under a nonce-based Content Security Policy, write the page nonce on each tagged script as `nonce` or `data-nonce`, because Cookie Consent never lends the page nonce to a tagged script. Read every attribute rule in [Attributes of a tagged script](#attributes-of-a-tagged-script).

**What tagging does not hold.** Cookie Consent holds only `<script>` elements in the page when it starts, and runs each one as a classic script, so a tagged module that uses `import` or `export` fails. An iframe, image, or tracking pixel loads at once. Hold an embed behind a placeholder with [Embeds and iframes](#embeds-and-iframes).

### The 4 cookie categories

**Cookie Consent has 4 fixed categories, `strictly-necessary`, `functionality`, `tracking`, and `targeting`, and every script you tag belongs to exactly one of them.** Visitors accept or refuse a whole category at once. Each category has a Preferences Center tab and a purpose in the consent banner text.

| Category ID | Preferences Center tab | What it covers | Examples |
| --- | --- | --- | --- |
| `strictly-necessary` | Strictly necessary cookies | Services the visitor asked for, which your site does not work without | Login session, shopping cart, checkout payment script |
| `functionality` | Functionality cookies | Features the visitor uses and choices the site remembers | YouTube, Calendly, a remembered language |
| `tracking` | Tracking cookies | Traffic and usage analysis, and performance measurement | Google Analytics 4, Microsoft Clarity, HubSpot |
| `targeting` | Targeting and advertising cookies | Advertising based on browsing habits | Meta Pixel, Google Ads, the LinkedIn Insight Tag |

A category covers scripts, not only cookies: a script that uses `localStorage`, or profiles visitors from requests alone, takes the category of a cookie with the same purpose. A script your site needs, such as a cart, works untagged and runs even when an ad blocker stops Cookie Consent.

Ask these questions in order. A yes at question 1 means `strictly-necessary`. Otherwise, pick the last category you answer yes for, so a script that fits 2 optional categories waits, by default, for the later one.

1. Does the page fail to deliver what the visitor asked for without the script?
2. Does the script run a feature the visitor uses on the page, such as a chat or a booking form?
3. Does the script measure visits, clicks, or performance?
4. Does the script show ads, measure ad conversions, or follow the visitor to other sites?

Write the ID exactly, in lowercase and with the hyphen: `strictly_necessary`, `Tracking`, or `marketing` never runs, and `debug` logs a warning for it. Find the category of common tools in [Vendor recipes](#vendor-recipes).

The `strictly-necessary` switch is locked on, labeled "Always active", and the others read "Active" or "Inactive". Before an answer, the switches show which categories run on page load, and after it they show the saved answer. No option changes the tab names and texts.

**Show only the categories you use.** Set `notice_banner_purposes_levels` to the categories your tagged scripts use, such as `["strictly-necessary", "tracking"]`. A missing or empty list gives all 4.

- **The Preferences Center shows a tab for each listed category.** The "Strictly necessary cookies" tab always shows, and `strictly-necessary` scripts run, listed or not.
- **The consent banner text names only the listed purposes, in your order.**
- **An optional category left out never runs.** Its scripts stay blocked after "I agree", in implied consent, through `page_load_consent_levels`, and for a cookie that holds `true` for it.
- **`scripts_specific_loaded` never runs for it.** `user_consent_saved` reports it as `false`.

A category added later asks no one again: earlier visitors read `false` for it until they accept it in the Preferences Center. Ask everyone again with [How long consent is stored](#how-long-consent-is-stored), and map each category to vendor signals with [Category mapping](#category-mapping).

## Configure

Every setting of Free Cookie Consent is a key in one JavaScript object, the argument you pass to `cookieconsent.run()`. Cookie Consent has no dashboard, so each change is an edit to the snippet in your page, followed by a deploy. The object sits in the second script tag of the snippet the TermsFeed generator writes.

```html
<script type="text/javascript" charset="UTF-8">
document.addEventListener('DOMContentLoaded', function () {
cookieconsent.run({
  "notice_banner_type": "headline",
  "consent_type": "express",
  "palette": "dark",
  "language": "en",
  "page_load_consent_levels": ["strictly-necessary"],
  "notice_banner_reject_button_hide": false,
  "preferences_center_close_button_hide": false,
  "page_refresh_confirmation_buttons": false,
  "website_privacy_policy_url": "https://www.example.com/privacy-policy"
});
});
</script>
```

Later examples show only the keys they change. Add those keys to this object and keep the rest of the snippet as it is.

### Configuration options

`run()` reads its options object once and ignores unknown keys without a warning. Each option has 1 of 4 types.

| Type | Accepted values | Any other value |
| --- | --- | --- |
| On/off | `true`, `false`, `"true"`, `"false"`, in any letter case | Means off, with no warning |
| Closed list | One of the listed values, trimmed and lowercased | Missing, `null`, or `""` gives the default with no warning. An unknown value gives the default and logs `Invalid <option> "<value>", using "<default>"` |
| Category list | An array of category IDs, or 1 ID as a string | Unknown entries are left out with a warning |
| URL | An absolute `http:` or `https:` URL | A relative URL such as `/privacy` does not show a link, and logs a warning |

Warnings print only with `debug` on. The category IDs are `strictly-necessary`, `functionality`, `tracking`, and `targeting` ([The 4 cookie categories](#the-4-cookie-categories)).

| Option | Type and values | Default | Effect |
| --- | --- | --- | --- |
| `consent_type` | Closed list: `"express"`, `"implied"` | `"express"` | Which tagged scripts run before the answer, and which buttons show ([Express and implied consent](#express-and-implied-consent)) |
| `notice_banner_purposes_levels` | Category list | All 4 categories | The categories in use, in the order the consent banner lists their purposes. An optional category left out has no switch, never runs, and reads `false` in callbacks. `strictly-necessary` is always in use. An empty list gives all 4 |
| `page_load_consent_levels` | Category list | Not set | The categories that run on page load while the visitor has not answered. Left unset, it gives `strictly-necessary` alone in express mode and every category in use in implied mode. An empty array does not run any optional category |
| `page_refresh_confirmation_buttons` | On/off | `false` | Reloads the page after each answer ([Reload after consent](#reload-after-consent)) |
| `notice_banner_type` | Closed list: `"headline"`, `"simple"`, `"interstitial"`, `"standalone"` | `"headline"` | The layout ([Banner layouts](#banner-layouts)) |
| `notice_banner_append` | Closed list: `"afterbegin"`, `"beforeend"` | `"afterbegin"` | Inserts the consent banner as the first or the last child of `<body>` |
| `notice_banner_reject_button_hide` | On/off | `false` | Hides the "I decline" button in express mode ([Reject button and cookie walls](#reject-button-and-cookie-walls)) |
| `notice_banner_insert_legal_urls` | On/off | `false` | Adds the Privacy Policy and Impressum links after the consent banner text |
| `website_privacy_policy_url` | URL | None | The Privacy Policy link in the "More information" tab of the Preferences Center, and on the consent banner with `notice_banner_insert_legal_urls` |
| `website_impressum_url` | URL | None | The Impressum link on the consent banner with `notice_banner_insert_legal_urls` |
| `website_name` | Any value, converted to a trimmed string | `""` | Plain text above the Preferences Center title when not blank |
| `palette` | Closed list: `"light"`, `"dark"` | `"light"` | The colors of both dialogs ([Colors and custom CSS](#colors-and-custom-css)) |
| `language` | Language code | Not set | The language of every text ([Languages](#languages)) |
| `open_preferences_center_selector` | CSS selector | `"#open_preferences_center"` | A click on a matching element, or inside one, opens the Preferences Center. An empty value gives the default ([Preferences center link](#preferences-center-link)) |
| `preferences_center_close_button_hide` | On/off | `false` | Hides the close button of the Preferences Center and turns off the Escape key, so the visitor must save |
| `cookie_domain` | Domain, such as `"example.com"` | `""` (page hostname only) | The `domain=` attribute of the 3 cookies, used as written ([Subdomains](#subdomains)) |
| `cookie_secure` | On/off | `false` | Adds `Secure` to the 3 cookies |
| `cookie_duration` | Whole days, as a number or a numeric string | `365` | The lifetime of the 3 cookies from each write. Any value below 1, or not a number, gives 365 with a warning. Fractions are cut (`"30.9"` is 30) |
| `user_consent_token` | String or number | None | The token written for a browser with no token cookie yet. A token cookie already in the browser takes precedence |
| `callbacks` | Object of callback names mapped to functions or to names of `window` functions | None | Your code for the 7 callbacks ([Callbacks and DOM events](#callbacks-and-dom-events)) |
| `callbacks_force` | On/off | `false` | Runs `scripts_specific_loaded` for every released category, `strictly-necessary` on every page load included. Set it on any page that grants consent signals from that callback |
| `user_consent_saved_on_page_load` | On/off | `false` | Runs `user_consent_saved` on every page load of a visitor who answered, with `reason` `'page_load'`, before the accepted categories are released |
| `debug` | On/off | `false` | Prints timestamped lines and the setup warnings to the console. Keep it off on a live site |
| `demo` | On/off | `false` | Does not write any cookie and shows the consent banner on every page load. Answers still release scripts and run callbacks. Keep it off on a live site |

### Banner layouts

The `notice_banner_type` option sets 1 of 4 layouts, and the text, the buttons, and the Preferences Center stay the same in each. The positions in the table apply to screens wider than 600 pixels.

| `notice_banner_type` | Where the consent banner sits | Covers the page | Keeps the keyboard focus inside |
| --- | --- | --- | --- |
| `headline` (default) | A full-width bar at the top of the page flow, which pushes the content down | No | No |
| `simple` | A fixed box at the bottom right, at most 50% of the screen width | Part of it | No |
| `interstitial` | A box over a dark overlay that dims the whole page | Yes | Yes |
| `standalone` | A fixed panel that fills the whole screen | Yes | Yes |

No layout has a close button, and the Escape key does nothing on the consent banner. Every layout stays until the visitor clicks the "I agree", "OK", or "I decline" button, or saves in the Preferences Center.

The `interstitial` and `standalone` layouts are modal dialogs with `aria-modal="true"`. Implied consent and `notice_banner_reject_button_hide` both remove the "I decline" button, which leaves a covering layout with no 1-click refusal.

With `"notice_banner_append": "beforeend"`, the headline bar shows after your footer. Optional tagged scripts outside `page_load_consent_levels` then wait for an answer that rarely comes.

On a screen 320 pixels wide or less, or 480 pixels high or less, every layout becomes a fixed panel 200 pixels high at the bottom right. The simple box grows to 80% of the width at 600 pixels or less. At 480 pixels wide or less, the buttons stack at full width.

**Legal links.** Turn on `notice_banner_insert_legal_urls` to add your Privacy Policy and Impressum links after the consent banner text, opening in a new tab. An Impressum is the legal notice page German law requires on most business websites. Either link shows alone when only one address is set.

```js
cookieconsent.run({
  "notice_banner_insert_legal_urls": true,
  "website_privacy_policy_url": "https://www.example.com/privacy-policy",
  "website_impressum_url": "https://www.example.com/impressum"
});
```

To confirm a layout, find `div#termsfeed-com---nb` in the Elements tab of Chrome DevTools. Its class list holds `termsfeed-com---nb-<layout>`, such as `termsfeed-com---nb-simple`.

### Banner text

Cookie Consent has no option that changes a text, so replace the title or a button label with a short script on your page. The script keeps the hosted Cookie Consent script and the fixes TermsFeed ships. Paste it above the Cookie Consent block on every page.

```html
<script>
  function setConsentBannerTexts() {
    var banner = document.getElementById('termsfeed-com---nb');
    if (!banner) {
      return;
    }
    banner.querySelector('.cc-nb-title').textContent = 'Cookies on Example Store';
    banner.querySelector('.cc-nb-okagree').textContent = 'Accept all';
    var decline = banner.querySelector('.cc-nb-reject');
    if (decline) {
      decline.textContent = 'Reject all';
    }
  }
  document.addEventListener('cc_noticeBannerShown', setConsentBannerTexts);
  document.addEventListener('cc_userLanguageChanged', setConsentBannerTexts);
</script>
```

The `cc_userLanguageChanged` event fires after a visitor picks another language in the Preferences Center, which restores the translated texts, so the script sets yours again.

| Text | Selector | English default |
| --- | --- | --- |
| Title | `.cc-nb-title` | "We use cookies" |
| Accept button | `.cc-nb-okagree` | "I agree" in express mode, "OK" in implied mode |
| Decline button | `.cc-nb-reject` | "I decline", missing in implied mode and with `notice_banner_reject_button_hide` |
| Preferences button | `.cc-nb-changep` | "Change my preferences" |

Keep the decline label as plain as the accept label. The script sets one text for every language, so give each language version of a multilingual site its own texts. The paragraph under the title and the Preferences Center keep their translated texts.

### Colors and custom CSS

Set `palette` to `"light"` (the default) or `"dark"`, which the TermsFeed generator preselects. Every other color change is a CSS rule in your own stylesheet.

| Element | Light palette | Dark palette |
| --- | --- | --- |
| Consent banner background and text | `#f2f2f2`, `#111` | `#111`, `#fff` |
| "I agree", "I decline", and "Save my preferences" buttons | `#008000`, `#fff` | `#ff0`, `#000` |
| "Change my preferences" button | `#eaeaea`, `#111` | `#eaeaea`, `#111` |
| Preferences Center head | `#fff`, `#111` | `#212121`, `#fff` |
| Preferences Center body | `#fbfbfb`, `#111` | `#292929`, `#fff` |
| Focus ring of the consent banner buttons and links | `#ff8d00` | `#3dd000` |

Cookie Consent adds its styles as one `<style>` element at the end of `<head>`, after your stylesheets. Start each selector with the id of the consent banner or the Preferences Center, which outranks the palette rules, or add `!important`.

```css
#termsfeed-com---nb {
  background-color: #162942;
  color: #ffffff;
}

/* "I agree" and "I decline" share one style */
#termsfeed-com---nb .cc-nb-okagree,
#termsfeed-com---nb .cc-nb-reject {
  background-color: #1a54a9;
  color: #ffffff;
}

/* The palette sets this background with !important */
#termsfeed-com---preferences-center .cc-cp-body-content {
  background-color: #f5f8fd !important;
}
```

Some built-in rules carry `!important`. They set the margins of the 3 consent banner buttons, the Arial font of the Preferences Center tabs, and the backgrounds of its body, content panel, and active tab. Cookie Consent resets the margins, padding, borders, and fonts of links, buttons, and form fields inside the dialogs. A site rule for `button` or `a` still sets any property the reset leaves out.

| Element | Selector |
| --- | --- |
| Consent banner box | `#termsfeed-com---nb` |
| Title and text | `#termsfeed-com---nb .cc-nb-title`, `#termsfeed-com---nb .cc-nb-text` |
| "I agree" or "OK", "I decline", and "Change my preferences" buttons | `.cc-nb-okagree`, `.cc-nb-reject`, `.cc-nb-changep` inside `#termsfeed-com---nb` |
| Interstitial overlay | `body .termsfeed-com---nb-interstitial-overlay` |
| Preferences Center box | `#termsfeed-com---preferences-center .termsfeed-com---pc-dialog` |
| Preferences Center head and tabs | `.cc-pc-head`, `.cc-cp-body-tabs-item` inside `#termsfeed-com---preferences-center` |
| "Save my preferences" button | `#termsfeed-com---preferences-center .cc-cp-foot-save` |
| Footer line "Cookie Consent by TermsFeed" | `#termsfeed-com---preferences-center .cc-cp-foot-byline` |

Restyle the "I decline" button as freely as the "I agree" button, but never hide it, shrink it, or fade it into the background. No option removes the footer line "Cookie Consent by TermsFeed", which carries `display: block !important`, so change only its color or size. Find every other id and class in [DOM and CSS reference](#dom-and-css-reference).

Cookie Consent copies the nonce of the script tag that loads it onto its `<style>` element. A nonce-based Content Security Policy then allows the styles without `'unsafe-inline'`. Set the policy up with [Content Security Policy](#content-security-policy).

### Languages

Cookie Consent shows every text in 1 of 36 languages, the same in the consent banner and the Preferences Center. A set `language` option alone decides. Without the option, an exact code anywhere in the browser language list wins, then English.

The option ignores case and takes a hyphen or an underscore, so `"de-DE"` gives German and `"pt-BR"` gives Portuguese. An unsupported value, such as `"ko"`, gives English even when the browser asks for German. The generator writes `"language": "en"`, so remove that line to follow the browser language.

On a multilingual site, pass the `lang` attribute of `<html>`, which the option accepts as it stands. An empty `lang` attribute counts as no option.

```js
cookieconsent.run({
  "language": document.documentElement.lang
});
```

| Code | Language | Code | Language |
| --- | --- | --- | --- |
| `en` | English | `pl` | Polish |
| `en_gb` | English (UK) | `sr` | Serbian |
| `de` | German | `et` | Estonian |
| `fr` | French | `lt` | Lithuanian |
| `es` | Spanish | `lv` | Latvian |
| `ca_es` | Catalan | `ru` | Russian |
| `it` | Italian | `no` | Norwegian |
| `sv` | Swedish | `bg` | Bulgarian |
| `nl` | Dutch | `el` | Greek |
| `pt` | Portuguese | `he` | Hebrew |
| `fi` | Finnish | `uk` | Ukrainian |
| `hu` | Hungarian | `mk` | Macedonian |
| `hr` | Croatian | `cy` | Welsh |
| `cs` | Czech | `ja` | Japanese |
| `da` | Danish | `ar` | Arabic |
| `ro` | Romanian | `tr` | Turkish |
| `sk` | Slovak | `zh_tw` | Traditional Chinese |
| `sl` | Slovenian | `oc` | Occitan |

Some codes give English. Write `ca_es` for `ca`, `no` for `nb`, `nb-NO`, or `nn`, and `zh_tw` for `zh`, `zh-CN`, or `zh-HK`. No Simplified Chinese translation exists.

The language menu of the Preferences Center switches both dialogs for the current page only, and lists Occitan only while it is the current language. Cookie Consent does not store that choice. Arabic and Hebrew render right to left, with `dir="rtl"` on both dialogs.

The hosted script shows every translation correctly, because `www.termsfeed.com` sends it with `charset=utf-8`. Your own texts, such as `website_name`, follow the page encoding, so declare `<meta charset="utf-8">`. With `debug` on, the console names the language and its source, such as `[i18n] Language set from the language option as: fr`.

### Express and implied consent

Express consent holds every optional tagged script until the visitor accepts its category, and implied consent runs every category you use on page load, both by default. Cookie Consent uses express consent unless you set `consent_type` to `"implied"`.

| | Express (`"express"`, the default) | Implied (`"implied"`) |
| --- | --- | --- |
| Buttons | "I agree", "I decline", "Change my preferences" | "OK", "Change my preferences" |
| Tagged scripts that run before the answer, by default | `strictly-necessary` | Every category you use |
| Token cookie | Written with the first answer | Written on any page load where it is missing |
| Suits | Visitors from the EU, the UK, or Switzerland, or from unknown places | No visitors from the EU, the UK, or Switzerland |

In express mode, the held scripts run the moment the visitor clicks the "I agree" button or saves their category as active, with no page reload. The General Data Protection Regulation (GDPR) defines consent as a "clear affirmative action" in [Article 4(11)](https://www.termsfeed.com/blog/gdpr-articles/).

In implied mode, the "OK" button accepts every category you use. A visitor who refuses turns categories off in the Preferences Center, and tagged scripts that already ran keep running until the next page load. The generator labels implied consent "ePrivacy Directive", a label that does not match what that directive requires.

Cookie Consent shows the same consent banner to every visitor, so choose express consent whenever you are unsure. Untagged scripts run on page load in both types, because Cookie Consent holds only the scripts you tag.

`page_load_consent_levels` lists the categories that run on page load before the answer, in both types, and their switches show as on until the visitor answers. This configuration runs a `functionality` chat widget before the answer in express mode.

```js
cookieconsent.run({
  "consent_type": "express",
  "page_load_consent_levels": ["strictly-necessary", "functionality"]
});
```

Visitors who already answered keep their answer when you change `consent_type`. A switch from implied to express needs `page_load_consent_levels` set to `["strictly-necessary"]` too. Otherwise the implied generator value, all 4 categories, keeps optional tagged scripts running before the answer.

### How long consent is stored

Cookie Consent stores each answer in 3 first-party cookies, for 365 days (12 months) by default, and uses no `localStorage`, `sessionStorage`, or IndexedDB. A visitor who clears cookies, switches browsers, or opens a private window while no other private window is open answers again.

| Cookie | What it holds | Example value |
| --- | --- | --- |
| `cookie_consent_level` | The 4 categories as a URL-encoded JSON object | `%7B%22strictly-necessary%22%3Atrue%2C%22functionality%22%3Afalse%2C%22tracking%22%3Atrue%2C%22targeting%22%3Afalse%7D` |
| `cookie_consent_user_accepted` | `true` once the visitor answered | `true` |
| `cookie_consent_user_consent_token` | A 12-character token of letters and digits that identifies the browser, or the `user_consent_token` value | `q3ZT8bKx0LmA` |

Decoded, `cookie_consent_level` is an object, never an array, that lists the 4 categories in this order: `{"strictly-necessary":true,"functionality":false,"tracking":true,"targeting":false}`. The cookies carry `path=/`, `SameSite=Strict`, and no `HttpOnly`, so your scripts read them. `Secure` appears only with `cookie_secure`, and `domain=` only with `cookie_domain`.

`cookie_consent_level` exists before the answer, written on each page load with the categories that run on page load. The visitor has answered only when `cookie_consent_user_accepted` holds exactly `true`. Each answer rewrites all 3 cookies before any callback runs. Without a valid `cookie_consent_level`, the consent banner asks again.

Consent lasts 365 days, counted from the last write, and the consent banner shows again once the cookies expire. Safari caps cookies written by JavaScript at 7 days, according to [the WebKit post on Intelligent Tracking Prevention 2.1](https://webkit.org/blog/8613/intelligent-tracking-prevention-2-1/). Chrome caps any expiry at 400 days, according to [the Chrome developer blog](https://developer.chrome.com/blog/cookie-max-age-expires). No EU or UK law sets a fixed lifetime, and the ICO, the UK data protection regulator, suggests 6 months as a sensible interval to ask again. Set a shorter lifetime with `"cookie_duration": 180`, which applies from the next write.

Turn on `cookie_secure` only when every page on every hostname loads over HTTPS. Browsers refuse a `Secure` cookie from an `http:` page, so the answer never saves there.

**Rejecting does not delete cookies already set.** Cookie Consent removes only its own cookies, none another script set. Delete the first-party cookies of a refused vendor on the next page load, from `scripts_specific_loaded` for `strictly-necessary`, with `"callbacks_force": true`. This example removes the Google Analytics 4 cookies `_ga` and `_ga_<container-id>` whenever `tracking` is off.

```js
function deleteTrackingCookies() {
  if (cookieconsent.cookieConsentObject.userConsent.acceptedLevels['tracking'] === true) {
    return;
  }
  var expired = '=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/';
  var parts = window.location.hostname.split('.');
  document.cookie.split(';').forEach(function (pair) {
    var name = pair.split('=')[0].trim();
    if (name === '_ga' || name.indexOf('_ga_') === 0) {
      document.cookie = name + expired;
      for (var i = 0; i < parts.length - 1; i++) {
        document.cookie = name + expired + '; domain=' + parts.slice(i).join('.');
      }
    }
  });
}

cookieconsent.run({
  "callbacks": {
    "scripts_specific_loaded": function (level) {
      switch (level) {
        case 'strictly-necessary':
          deleteTrackingCookies();
          break;
      }
    }
  },
  "callbacks_force": true
});
```

Merge this `case` into the `switch (level)` of a page that grants vendor signals in the same callback. Cookies an ad network sets on its own domain stay out of reach.

**Ask every visitor again.** A change of options or texts asks no one again, except `demo`. A category you add later reads `false` for a visitor who answered, until the visitor opens the Preferences Center and accepts it. Place this script before the Cookie Consent snippet, and change `CONSENT_VERSION` whenever everyone must answer again.

```html
<script type="text/javascript">
  (function () {
    var CONSENT_VERSION = '2026-10';
    var match = document.cookie.match(/(?:^|;\s*)site_consent_version=([^;]*)/);
    if (!match || match[1] !== CONSENT_VERSION) {
      // Add '; domain=example.com' to both lines when you set cookie_domain
      document.cookie = 'cookie_consent_user_accepted=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/';
      document.cookie = 'site_consent_version=' + CONSENT_VERSION + '; max-age=31536000; path=/; samesite=strict';
    }
  })();
</script>
```

With `demo: true`, Cookie Consent does not write any of the 3 cookies but still reads cookies saved earlier, so turn demo mode off before you go live.

### Preferences center link

Give a link or a button the id `open_preferences_center`, and a click on it opens the Preferences Center on any page. The consent banner does not return until the answer expires, so this link or your own code is the only way back to the choices. Under the GDPR, withdrawing consent must be as easy as giving it, according to [Article 7(3)](https://www.termsfeed.com/blog/gdpr-articles/).

```html
<a href="#" id="open_preferences_center">Cookie settings</a>
```

The generator writes such a link with the label "Update cookies preferences". The element works even when your framework renders it after Cookie Consent starts, and a click on an icon inside it counts. Once Cookie Consent runs, it prevents the default action of the click, so `href="#"` neither scrolls nor adds `#` to the address. Only a capture listener on `window` that calls `stopPropagation()`, or a capture listener added on `document` before Cookie Consent starts that calls `stopImmediatePropagation()`, blocks the click.

For several links, or a menu item whose editor has no id field, set `open_preferences_center_selector`. The selector replaces the default, so list `#open_preferences_center` in it too.

```js
cookieconsent.run({
  "open_preferences_center_selector": "#open_preferences_center, .open-cookie-preferences, a[href$='#cookie-settings']"
});
```

The last part matches a menu item given the URL `#cookie-settings`, for editors that take only a label and a URL. An invalid selector opens nothing and, with `debug` on, logs `Invalid open_preferences_center_selector, no element will open the Preferences Center: <selector>`.

From your own code, call `cookieconsent.openPreferencesCenter()`. It exists only after Cookie Consent starts, and an earlier call throws `TypeError`, so check for it first.

```js
if (window.cookieconsent && typeof window.cookieconsent.openPreferencesCenter === 'function') {
  window.cookieconsent.openPreferencesCenter();
}
```

A click before Cookie Consent starts opens nothing, and an `href="#"` link then jumps to the top of the page.

The Preferences Center opens with each switch on the saved answer, or on the categories that run on page load for a visitor who has not answered. The close button and the Escape key close it without saving. With `preferences_center_close_button_hide: true`, the visitor leaves only through the "Save my preferences" button, which counts as an answer.

### Reload after consent

Most sites need no reload, because Cookie Consent runs the scripts of an accepted category on the same page. With `"page_refresh_confirmation_buttons": true`, a click on the "I agree", "OK", "I decline", or "Save my preferences" button reloads the page. The reloaded page runs only the accepted categories, and opening or closing the Preferences Center without saving reloads nothing.

Turn the reload on when a declined or withdrawn category must stop at once, because tagged scripts that already run keep running on the current page. A reload helps a script that reads the answer only at startup, and a server that reads `cookie_consent_level` on each request ([Read the consent state](#read-the-consent-state)).

A reload clears text typed into a form, the scroll position, and the state of a single-page app, so print `false` for the option on a checkout page. Campaign parameters such as `utm_source` survive, and Chrome sets the referrer to the page itself. The callbacks run before the reload, which cancels the requests they start. Send a consent record with `navigator.sendBeacon()` or `fetch()` with `keepalive: true`.

### Subdomains

Set the same `cookie_domain`, such as `"example.com"`, on every subdomain and on the bare domain, and one answer covers them all. Without it, the 3 cookies belong to the exact page hostname, so `shop.example.com` asks a visitor who answered on `www.example.com`.

Write the parent domain with no protocol and no path. Cookie Consent uses the value without checking it, so a typo such as `exmaple.com` saves nothing and the consent banner shows on every page. Browsers refuse a domain on the Public Suffix List, such as `github.io`, and separate domains such as `example.com` and `example.de` never share cookies.

Cookie Consent does not support a mix. Each write removes copies of the same cookies set for the current hostname or its parents, other than the copy `cookie_domain` names. A subdomain without the option therefore removes the shared cookies. Keep `cookie_duration` and `cookie_secure` the same everywhere too, because the last subdomain that writes the cookies sets them for all.

Visitors who answered before the change keep their old host-only cookies, which Cookie Consent reads first there until they save again. While both copies exist, the console prints `[Cookie Consent] cookie_consent_level is set more than once, probably by subdomains with different cookie_domain settings; use the same cookie_domain on every subdomain`.

Leave `cookie_domain` empty on `localhost` and on staging hostnames outside your domain, where a browser refuses the cookie. Pick the value from the hostname so one snippet serves both.

```js
var host = window.location.hostname;
var onSiteDomain = host === 'example.com' || host.slice(-12) === '.example.com';
cookieconsent.run({
  "cookie_domain": onSiteDomain ? "example.com" : ""
});
```

Replace `12` with the length of your domain plus 1. Fix a subdomain that asks again with [The banner reappears on a subdomain](#the-banner-reappears-on-a-subdomain).

## Integrations

**Free Cookie Consent does not send a consent signal to any tool by itself: your own callback code sends every Google, Microsoft Clarity, Meta, TikTok, and HubSpot signal.** Google Consent Mode updates come from `user_consent_saved` with `"user_consent_saved_on_page_load": true`. The Clarity, Meta, TikTok, and HubSpot grants come from `scripts_specific_loaded` with `"callbacks_force": true`.

Cookie Consent holds only tagged `<script>` elements, so a YouTube video or another iframe needs the placeholder of [Embeds and iframes](#embeds-and-iframes). A platform consent banner beside Cookie Consent stores a second, separate answer. Keep one consent banner where the platform allows it with [2 cookie banners appear](#2-cookie-banners-appear).

### Google Consent Mode v2

**Set every Google Consent Mode v2 signal to denied in the first script in `<head>`, after only the charset meta, then update the signals from the `user_consent_saved` callback.** Google requires advertisers to send consent signals for traffic from the European Economic Area (EEA), according to the Google Ads Help article "Updates to consent mode for traffic in EEA".

Google Consent Mode v2 is a Google API that tells Google tags whether to store cookies and use data for ads. Its 4 signals are `ad_storage`, `ad_user_data`, `ad_personalization`, and `analytics_storage`, each `granted` or `denied`. The setup below sets `functionality_storage` and `personalization_storage` too, from the mapping in [Category mapping](#category-mapping).

Google names 2 setups, according to the Google Analytics Help article "About consent mode".

| Setup | The Google tag | Before the visitor answers |
| --- | --- | --- |
| Basic consent mode | Tagged with `type="text/plain"`, held by Cookie Consent | No request reaches Google |
| Advanced consent mode | Untagged, below the denied default | Cookieless pings marked `gcs=G100`, and no `_ga` or Google Ads cookie until the matching storage is granted |

A tagged Google tag still takes the `user_consent_saved` update, and a denied default with no update leaves it denied. The steps below set up advanced consent mode. Tag the Google tag instead, for no request before consent, with [Google Analytics 4](#google-analytics-4).

#### Step 1: set every consent signal to denied before any Google tag

Paste the default as the first script in `<head>`, after only the charset meta, above the Google tag, the Google Tag Manager container, and the Cookie Consent block. Google tags read the consent state when they load, so a default that runs after them comes too late.

```html
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('consent', 'default', {
    'ad_storage': 'denied',
    'ad_user_data': 'denied',
    'ad_personalization': 'denied',
    'analytics_storage': 'denied',
    'functionality_storage': 'denied',
    'personalization_storage': 'denied',
    'wait_for_update': 500
  });
</script>
```

`wait_for_update` holds the first hit of Google tags for up to 500 milliseconds while your callback sends the update. Keep the default untagged and outside the Cookie Consent block, because a tagged default runs only after consent.

**Step 2: load the Google tag untagged.** Paste the Google tag below the default as Google gives it, with no `type="text/plain"` and no `data-cookie-consent`. Replace `G-XXXXXXXXXX` (or your `AW-` ID) in both places, and keep a single copy: a second, tagged copy sends every hit twice.

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

**Step 3: send the consent state from `user_consent_saved`.** Add these options to the `run()` call the TermsFeed generator wrote, beside its other options. The Cookie Consent block sits before the closing `</body>` tag.

```javascript
"user_consent_saved_on_page_load": true,
"callbacks": {
  "user_consent_saved": (details) => {
    gtag('consent', 'update', {
      'analytics_storage': details.tracking ? 'granted' : 'denied',
      'ad_storage': details.targeting ? 'granted' : 'denied',
      'ad_user_data': details.targeting ? 'granted' : 'denied',
      'ad_personalization': details.targeting ? 'granted' : 'denied',
      'functionality_storage': details.functionality ? 'granted' : 'denied',
      'personalization_storage': details.functionality ? 'granted' : 'denied'
    });
  }
}
```

Google does not remember an update from one page to the next. Without `user_consent_saved_on_page_load`, the callback skips every later page load of a visitor who answered, and Google tags there keep the denied default. Cookie Consent calls `user_consent_saved` before it releases any tagged script. An untagged Google tag often loads first and receives the update shortly after, inside the `wait_for_update` window.

The callback sends `denied` for every refused category, and for a category left out of `notice_banner_purposes_levels`, which reads `false` in `details`. A withdrawal sends `denied` as soon as the "Save my preferences" button saves it. The older setup that grants from `scripts_specific_loaded` sends no `denied` update, so the page default applies only from the next page load. Read every moment the callback runs in [Re-apply the saved choice on every page](#re-apply-the-saved-choice-on-every-page).

**Step 4: verify in Google Tag Assistant.** The checks assume express consent with `page_load_consent_levels` left out or at the generator value `["strictly-necessary"]`, and the "I decline" button shown. Publish the changes, clear any page cache, close every private window, and open a new one.

1. Go to `tagassistant.google.com`, click the "Add domain" button, enter your page address, and click the "Connect" button.
2. Select the earliest "Consent" event in the Summary, open your Google tag, and select the "Consent" tab. The "On-page Default" column shows "Denied" for the 4 Consent Mode v2 signals.
3. Click the "I agree" button on your site. The "On-page Update" column of the latest "Consent" event shows "Granted" for `analytics_storage`, and for the 3 ad signals when the `targeting` category is in use.
4. Open another page of your site. The "On-page Update" column shows "Granted" again.
5. With a Google Analytics 4 tag, filter the DevTools Network tab on `collect` and reload. Requests carry `gcs=G111` with the `targeting` category in use, and `gcs=G101` without it.
6. Close every private window, connect Tag Assistant again in a new one, and click the "I decline" button. The "On-page Update" column shows "Denied" for the 4 signals, and the Application tab lists no `_ga` cookie.

**Common mistakes with Google Consent Mode v2.** Each one shows in Tag Assistant or the page source.

- **The default runs after the Google tag.** Tag Assistant reports that a tag read the consent state before a default was set. Move the default above every Google script.
- **`user_consent_saved_on_page_load` is missing.** Tag Assistant shows "Granted" on the page where you answered and "Denied" on the next one. Add the option.
- **The Google tag is still tagged.** No `collect` request appears before the answer, so Google receives no cookieless ping and models from a general model only. Remove the tag attributes from the `gtag/js` script.
- **A signal name is misspelled.** Google ignores an unknown signal, such as `ads_storage`, and the real signal stays denied. Copy the names from the default.
- **The callback is a string naming a `let` or `const` function.** Cookie Consent finds a named callback only on `window`, so the callback never runs. Pass the function itself.
- **A region default is granted.** Google tags in that region run granted before the visitor answers, while Cookie Consent shows the same consent banner everywhere. Keep every default denied.

A denied update does not delete cookies a Google tag stored earlier, and Cookie Consent does not delete them either. Copy the cleanup callback from [How long consent is stored](#how-long-consent-is-stored), and find other causes of a lasting "Denied" state in [Google Consent Mode stays denied](#google-consent-mode-stays-denied).

### Category mapping

**Each Cookie Consent category maps to a fixed list of vendor consent signals: `tracking` maps to the analytics signals, `targeting` to the advertising signals, and `functionality` to the functionality signals.** Cookie Consent has no `analytics` category and no custom category. Check what each category covers in [The 4 cookie categories](#the-4-cookie-categories).

| Cookie Consent category | Google Consent Mode v2 | Microsoft Clarity `consentv2` | Meta Pixel | TikTok Pixel | HubSpot `setHubSpotConsent` |
| --- | --- | --- | --- | --- | --- |
| `strictly-necessary` | No signal | No signal | No signal | No signal | No signal |
| `functionality` | `functionality_storage`, `personalization_storage` | No signal | No signal | No signal | `functionality` |
| `tracking` | `analytics_storage` | `analytics_Storage` | No signal | No signal | `analytics` |
| `targeting` | `ad_storage`, `ad_user_data`, `ad_personalization` | `ad_Storage` | `fbq('consent', 'grant')` | `ttq.grantConsent()` | `advertisement` |

Clarity spells its 2 keys with a capital S, as its consent API reference does. LinkedIn documents no consent command for the LinkedIn Insight Tag, so the Insight Tag waits as a tagged `targeting` script.

For Google, `user_consent_saved` sends `denied` for each refused category. The other vendors get no call for a refused category: Meta and TikTok keep the default set in the page. The Clarity and HubSpot calls list every key, so each grant sends the keys not granted yet as `denied` (Clarity) or `false` (HubSpot).

**When a category grants its vendor signals.** `scripts_specific_loaded` receives one category ID as `level`, once for each category Cookie Consent releases.

- **An accepted category reaches the callback.** The "I agree" button accepts every category in use, and the "Save my preferences" button the categories whose switch is on.
- **A rejected category never reaches it.** After the "I decline" button, and on later page loads with `callbacks_force`, the callback runs for `strictly-necessary` alone.
- **A visitor who has not answered gets only the page-load categories.** In express consent, no optional category reaches the callback unless `page_load_consent_levels` lists it.
- **A category left out of `notice_banner_purposes_levels` never reaches it.** Every category is in use when that option is not set.

**The 2 callbacks.** Without `callbacks_force`, `scripts_specific_loaded` runs only for categories that have tagged scripts, so untagged vendor code gets no grant. Add these options to your `run()` call, and remove the calls of any vendor you do not use. Each call except the HubSpot push checks that the vendor code is on the page. The HubSpot push queues on `_hsp`, so it works before the HubSpot script loads.

```javascript
"user_consent_saved_on_page_load": true,
"callbacks": {
  "user_consent_saved": function (details) {
    // Google Consent Mode v2
    if (typeof window.gtag === 'function') {
      window.gtag('consent', 'update', {
        'analytics_storage': details.tracking ? 'granted' : 'denied',
        'ad_storage': details.targeting ? 'granted' : 'denied',
        'ad_user_data': details.targeting ? 'granted' : 'denied',
        'ad_personalization': details.targeting ? 'granted' : 'denied',
        'functionality_storage': details.functionality ? 'granted' : 'denied',
        'personalization_storage': details.functionality ? 'granted' : 'denied'
      });
    }
  },
  "scripts_specific_loaded": function (level) {
    window.clarityConsent = window.clarityConsent || {
      ad_Storage: 'denied',
      analytics_Storage: 'denied'
    };
    window.hubspotConsent = window.hubspotConsent || {
      analytics: false,
      advertisement: false,
      functionality: false
    };
    window._hsp = window._hsp || [];

    switch (level) {
      case 'functionality':
        // HubSpot
        window.hubspotConsent.functionality = true;
        window._hsp.push(['setHubSpotConsent', window.hubspotConsent]);
        break;

      case 'tracking':
        // Microsoft Clarity
        if (typeof window.clarity === 'function') {
          window.clarityConsent.analytics_Storage = 'granted';
          window.clarity('consentv2', window.clarityConsent);
        }
        // HubSpot
        window.hubspotConsent.analytics = true;
        window._hsp.push(['setHubSpotConsent', window.hubspotConsent]);
        break;

      case 'targeting':
        // Microsoft Clarity
        if (typeof window.clarity === 'function') {
          window.clarityConsent.ad_Storage = 'granted';
          window.clarity('consentv2', window.clarityConsent);
        }
        // Meta Pixel, loaded with fbq('consent', 'revoke') before fbq('init')
        if (typeof window.fbq === 'function') {
          window.fbq('consent', 'grant');
        }
        // TikTok Pixel, loaded with ttq.holdConsent() before ttq.load()
        if (window.ttq && typeof window.ttq.grantConsent === 'function') {
          window.ttq.grantConsent();
        }
        // HubSpot
        window.hubspotConsent.advertisement = true;
        window._hsp.push(['setHubSpotConsent', window.hubspotConsent]);
        break;
    }
  }
},
"callbacks_force": true
```

A withdrawal sends `denied` to Google at once. The other vendors keep their grant, and tagged scripts that already ran keep running, on the current page. From the next page load, each vendor starts again from its default. Read the order the callbacks run in after each button in [Callbacks and DOM events](#callbacks-and-dom-events).

**Where each vendor takes its default.** The callback runs only after Cookie Consent starts, so the default covers the time before the grant and every refused category.

| Vendor | Default before the callback | Where it goes |
| --- | --- | --- |
| Google Consent Mode v2 | `gtag('consent', 'default', {...})`, every signal `denied` | First script in `<head>`, after only the charset meta |
| Microsoft Clarity | No default command, with the Clarity "Cookies" setting turned off | Clarity project settings |
| Meta Pixel | `fbq('consent', 'revoke')` | Inside the pixel code, before `fbq('init', ...)` |
| TikTok Pixel | `ttq.holdConsent()` | Inside the base code, before `ttq.load(...)` |
| HubSpot | No default command, with `window.disableHubSpotCookieBanner = true` turning off its consent banner | Near the top of `<head>`, before the HubSpot code |

**What vendor consent signals do not control.** Cookie Consent removes only its own cookies, never one another script set, and a denied signal deletes nothing in Cookie Consent. Each vendor deletes its cookies as its own documentation says. Clarity documents deletion when a visitor rejects its cookies and after `window.clarity('consent', false)`, but not after a denied `consentv2` value. Delete vendor cookies by name with the callback in [How long consent is stored](#how-long-consent-is-stored).

### Embeds and iframes

**Replace each embedded iframe with a placeholder that keeps its address in a `data-` attribute, then add a tagged script that puts the iframe back once the visitor accepts its category.** Cookie Consent does not block an `<iframe>`, an `<img>`, or a pixel. The iframe returns with no page reload, and loads lazily.

A video player, a map, or a booking widget the visitor uses on purpose fits `functionality`. A social media post that tracks visitors for advertising fits `targeting`.

**Step 1: replace the embed with a placeholder.** Put a `<div>` in place of the `<iframe>`, with the address in `data-cc-src` and the category in `data-cc-category`. The browser loads nothing from a `data-` attribute. Copy the title, size, and `allow` values of your iframe into the matching `data-cc-` attributes.

```html
<div class="cc-embed"
     data-cc-category="functionality"
     data-cc-src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
     data-cc-title="Product tour video"
     data-cc-width="560"
     data-cc-height="315"
     data-cc-allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share">
  <p>This video is hosted on YouTube, which receives your IP address once it loads. Accept functionality cookies to watch it here.</p>
  <button type="button" class="open-cookie-preferences">Change my cookie preferences</button>
</div>
```

**Step 2: add a tagged script that loads the embed.** Paste this script anywhere in the page HTML. The generator code starts `run()` on `DOMContentLoaded`, after the browser has parsed every tagged script.

```html
<script type="text/plain" data-cookie-consent="functionality">
  (function () {
    var placeholders = document.querySelectorAll('.cc-embed[data-cc-category="functionality"]');
    for (var i = 0; i < placeholders.length; i++) {
      var placeholder = placeholders[i];
      var iframe = document.createElement('iframe');
      iframe.src = placeholder.getAttribute('data-cc-src');
      iframe.title = placeholder.getAttribute('data-cc-title') || '';
      iframe.width = placeholder.getAttribute('data-cc-width') || '560';
      iframe.height = placeholder.getAttribute('data-cc-height') || '315';
      iframe.setAttribute('allow', placeholder.getAttribute('data-cc-allow') || '');
      iframe.setAttribute('allowfullscreen', '');
      iframe.setAttribute('loading', 'lazy');
      iframe.setAttribute('frameborder', '0');
      placeholder.parentNode.replaceChild(iframe, placeholder);
    }
  })();
</script>
```

Copy the script once per category your embeds use, and change `functionality` in the attribute and the selector. The script runs once per page and replaces only the placeholders already there. Run the same swap from your route change code with [Single-page applications](#single-page-applications).

**Step 3: let the placeholder button open the Preferences Center.** Add `.open-cookie-preferences` to `open_preferences_center_selector`, and keep the default `#open_preferences_center` in the list.

```javascript
"open_preferences_center_selector": "#open_preferences_center, .open-cookie-preferences",
```

Cookie Consent checks the selector on every click, so placeholder buttons work wherever they sit. Read the other ways to open it in [Preferences center link](#preferences-center-link).

**Step 4: verify the embed.** Use the check conditions of [Vendor recipes](#vendor-recipes) and the Network filter `youtube`.

1. Open the page and scroll to the placeholder. No request appears, and the placeholder shows its text and button.
2. Click the "Change my cookie preferences" button, select the "Functionality cookies" tab, set its switch to Active, and click the "Save my preferences" button. Requests to `youtube-nocookie.com` appear, and the video replaces the placeholder.
3. Close every private window, open a new one, load the page, click the "I decline" button, and scroll to the placeholder. No request appears.

**Style the placeholder** to the size of the embed, so the page does not jump when the iframe replaces it. The class names are yours, as long as the markup, the script, the selector, and the stylesheet match.

```css
.cc-embed {
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  max-width: 560px;
  aspect-ratio: 16 / 9;
  padding: 1.5rem;
  background: #f2f2f2;
  border: 1px solid #d9dde5;
  border-radius: 8px;
  text-align: center;
}
```

Write the placeholder text so it names the provider and the category. The pattern works for any `<iframe>`, such as a map or a form. An embed that loads through a vendor `<script>` takes a tagged vendor script and a fallback link instead, as in [Calendly](#calendly).

**Common mistakes with embedded content.**

- **The iframe keeps its `src`, or carries `type="text/plain"`.** The browser loads it before the answer, because Cookie Consent holds only scripts. Use the placeholder.
- **The category is not in `notice_banner_purposes_levels`.** The embed never loads. With `"debug": true`, the Console shows a line that starts with `JavaScript script of the category "functionality" never runs`.
- **Your own code adds the tagged script later.** Cookie Consent reads tagged scripts once, when `run()` starts. Keep the script in the HTML the server sends.
- **A lazy-loading plugin rewrites the iframe.** Some WordPress and page-speed plugins load iframes on scroll, outside Cookie Consent. Exclude the embed from the plugin.

A visitor who withdraws keeps the iframe until the next page load. Reload the page after a change of choice with [Reload after consent](#reload-after-consent).

### Vendor recipes

**Each recipe gives the category of a tool, the code to paste, and the check of what the tool sends and stores before the answer.** Check the category against what the tool does on your site: HubSpot used only to measure visits takes `tracking`, and used to build advertising audiences takes `targeting`.

| Recipe | Category | Network filter |
| --- | --- | --- |
| [Google Analytics 4](#google-analytics-4) | `tracking` | `google-analytics.com` |
| [Google Ads](#google-ads) | `targeting` | `googleads` |
| [Meta Pixel](#meta-pixel) | `targeting` | `facebook` |
| [LinkedIn Insight Tag](#linkedin-insight-tag) | `targeting` | `licdn` |
| [TikTok Pixel](#tiktok-pixel) | `targeting` | `tiktok` |
| [Microsoft Clarity](#microsoft-clarity) | `tracking` | `clarity.ms` |
| [HubSpot](#hubspot) | `tracking` | `hs-scripts` |
| [Calendly](#calendly) | `functionality` | `calendly` |
| [YouTube](#youtube) | `functionality` | `youtube` |
| [Google Consent Mode v2](#google-consent-mode-v2) | `functionality`, `tracking`, `targeting` | `collect` |

These rules hold for every recipe and for a tool with no recipe. Read every rule of tagging in [Tag your scripts](#tag-your-scripts).

- **Tag every script of the tool.** Set `type="text/plain"` and `data-cookie-consent` on each `<script>` the vendor gives you, inline and external, because an untagged part keeps running.
- **Write the category in lowercase.** The category IDs are case-sensitive, so `"Tracking"` or `"analytics"` never runs.
- **Keep the vendor order.** Tagged scripts of one category run in page order, so a tagged event call below the base code runs after it. An untagged event call fails with a `ReferenceError`, and the event is lost.
- **Keep `async` on external scripts.** A tagged script keeps every attribute except `type`, `data-cookie-consent`, `nonce`, and `data-nonce`. An external one without `async` holds its category until it loads, fails, or 10 seconds pass.
- **Keep tagged scripts in the HTML the server sends.** Cookie Consent reads them once, and does not hold scripts a plugin, an app, or a tag manager adds. A tagged module script runs as a classic script, so `import` and `export` fail.
- **Delete the vendor `<noscript>` fallback.** Visitors with JavaScript turned off never see the consent banner, so its image pixel sends a page view without consent.
- **Remove every other copy.** A copy from a plugin, a platform app, or a tag manager container runs outside Cookie Consent. Search the page source and the container for the tool ID.
- **Delete cookies yourself.** A withdrawal holds a tagged tool from the next page load, and Cookie Consent does not delete cookies the tool stored ([Category mapping](#category-mapping)).

Every check assumes express consent with `page_load_consent_levels` left out or at the generator value `["strictly-necessary"]`, and the "I decline" button shown. Publish the change, clear any page cache, close every private window, open a new one, and type the Network filter in the Network tab of DevTools. Run each "I decline" check in another new private window. Untagged setups (advanced consent mode, untagged Clarity, HubSpot granted by `setHubSpotConsent`) send requests before the answer by design, so check the cookies in the Application tab instead. The untagged Meta and TikTok base code downloads the pixel library first, so check that no event request appears before the grant.

An event your server sends never passes through the consent banner: the Meta Conversions API, the TikTok Events API, the LinkedIn Conversions API, and the Google Analytics 4 Measurement Protocol send data whatever the visitor chose. Check the `cookie_consent_level` cookie on your server before each event. It is `SameSite=Strict`, so the first request of a visitor who arrives from another site lacks it. Read it with [Read the consent state](#read-the-consent-state).

#### Google Analytics 4

Category `tracking`. Tag both script elements of the Google tag, because an untagged `gtag.js` loads from Google before consent. Replace `G-XXXXXXXXXX` with your measurement ID in both places.

```html
<!-- Google tag (gtag.js), held by Cookie Consent, by default, until the visitor accepts tracking -->
<script type="text/plain" data-cookie-consent="tracking" async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script type="text/plain" data-cookie-consent="tracking">
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

This tagged tag is basic consent mode. For cookieless pings from visitors who decline, which Google models from only once the property meets [the behavioral modeling thresholds](https://support.google.com/analytics/answer/11161109), load it untagged with [Google Consent Mode v2](#google-consent-mode-v2). A denied default beside the tagged tag needs the `user_consent_saved` update too, or no `_ga` cookie appears after the visitor accepts.

**Check.** Filter on `google-analytics.com` and `googletagmanager.com`: no request appears before the answer. After the "I agree" button, `gtag/js` loads, the `collect` filter lists `collect?v=2` with `en=page_view`, and the Application tab lists `_ga` and `_ga_<measurement ID without G->`, both kept 2 years. After the "I decline" button, no request and no `_ga` cookie appear.

Site Kit for WordPress, the Google Analytics fields of Squarespace and Webflow, Shopify custom pixels under **Settings** > **Customer events**, and the Shopify Google & YouTube app add an untagged Google tag. Wix runs Google Analytics only from Marketing Integrations, so Cookie Consent does not hold it there. Find such a copy with [Scripts run before consent](#scripts-run-before-consent).

#### Google Ads

Category `targeting`. Keep the untagged denied default and the `user_consent_saved` callback of [Google Consent Mode v2](#google-consent-mode-v2) in both approaches, because Google Ads needs `ad_user_data` and `ad_personalization` even from a tagged Google tag. You need your `AW-` tag ID and the conversion label of each conversion action.

**Approach 1: untagged, advanced consent mode.** Load the Google tag with your `AW-` ID untagged, and add this event snippet untagged below it on the conversion page. Google models conversions from cookieless pings only once your ad traffic meets [the conversion modeling thresholds](https://support.google.com/google-ads/answer/10548233).

```html
<script>
  gtag('event', 'conversion', {'send_to': 'AW-XXXXXXXXX/CONVERSION_LABEL'});
</script>
```

**Approach 2: tagged, basic consent mode.** Tag the Google tag in `<head>` and the event snippet after it. No request reaches Google Ads before the visitor accepts, and conversion modeling falls back to a general model. A visitor who accepts on the conversion page itself gets both scripts at once, so the conversion counts.

```html
<script type="text/plain" data-cookie-consent="targeting" async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXX"></script>
<script type="text/plain" data-cookie-consent="targeting">
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXX');
</script>

<script type="text/plain" data-cookie-consent="targeting">
  gtag('event', 'conversion', {'send_to': 'AW-XXXXXXXXX/CONVERSION_LABEL'});
</script>
```

**Check.** The Application tab lists no `_gcl_au` cookie before the answer. The `googleads` filter matches `www.googleadservices.com` and `googleads.g.doubleclick.net`: the tagged snippet sends nothing, and the untagged one stores no cookie. After the "I agree" button, `_gcl_au` appears, and Tag Assistant shows "Granted" for the 3 ad signals. After the "I decline" button, no `_gcl_au` cookie appears.

Google Ads stores `_gcl_au` once `ad_storage` is granted, `_gcl_aw` after a Google Ads click, and `_gcl_gb`, `_gcl_gs`, and `_gcl_ag` for other measurement features, each for 90 days. A callback that sends `ad_storage` alone leaves the other 2 ad signals denied. A tagged and an untagged copy of the Google tag count every conversion twice. One tagged tag shared by Google Analytics 4 and Google Ads takes one category, so load a shared tag untagged in advanced consent mode.

#### Meta Pixel

Category `targeting`. Replace `YOUR_PIXEL_ID` with the pixel ID from Meta Events Manager, and keep the code in `<head>`, as Meta asks.

**Approach 1: tag the pixel code.** No request reaches Meta and no cookie is stored before the visitor accepts. Tag every other script that calls `fbq`, such as `fbq('track', 'Purchase')`, with `targeting` too.

```html
<!-- Meta Pixel Code, held by Cookie Consent -->
<script type="text/plain" data-cookie-consent="targeting">
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
<!-- End Meta Pixel Code -->
```

**Approach 2: revoke, then grant.** Keep the pixel code untagged, and add `fbq('consent', 'revoke');` on the line before `fbq('init', 'YOUR_PIXEL_ID');` on every page, as Meta asks. Meta pauses pixel events while consent is revoked, according to the Meta developer page "General Data Protection Regulation". The `targeting` case of the callback in [Category mapping](#category-mapping) sends `fbq('consent', 'grant')`. Keep event calls untagged below the base code.

Approach 2 sends the IP address of every visitor to Meta, because `fbevents.js` downloads from `connect.facebook.net` before the answer. Choose Approach 1 where your legal advice treats that request as needing consent. Meta Limited Data Use (`fbq('dataProcessingOptions', ...)`) does not replace the revoke and grant commands.

**Check.** Before the answer, Approach 1 shows no `facebook` request and no `_fbp` cookie, and Approach 2 shows `connect.facebook.net` but no `facebook.com/tr`. After the "I agree" button, Approach 1 sends a `facebook.com/tr` request with `ev=PageView` at once. Meta does not document whether it sends a paused page view, so with Approach 2 run `fbq('track', 'PageView')` in the Console and look for that request. After the "I decline" button, no `facebook.com/tr` request appears on that page or the next.

The pixel stores `_fbp`, a browser identifier, when it runs, and `_fbc`, the ad click identifier, after a visit from an ad with a click ID in the address.

#### LinkedIn Insight Tag

Category `targeting`. LinkedIn shows the code only in Campaign Manager, as the LinkedIn help article [Add the LinkedIn Insight Tag to your website](https://www.linkedin.com/help/lms/answer/a418880) describes.

1. Go to your ad account in Campaign Manager, click **Measure**, then **Signals manager**.
2. Click **Insight Tag**, open the **I will install the tag myself** dropdown, and copy the code.
3. Replace each opening `<script>` tag with `<script type="text/plain" data-cookie-consent="targeting">`, and keep the rest unchanged.
4. Delete the `<noscript>` element.
5. Paste the result into your pages, before the closing `</body>` tag of the global footer, as LinkedIn recommends.

Put a conversion `lintrk('track', ...)` call that runs on page load in a script tagged `targeting` below the Insight Tag. Call `lintrk` from a click handler only when `window.lintrk` exists. Leave the conversion image pixel out, because Cookie Consent holds only scripts.

**Check.** Filter on `licdn`, then `linkedin`: no request and no LinkedIn cookie appear before the answer. After the "I agree" button, requests to `snap.licdn.com` and `px.ads.linkedin.com` appear, and `ln_or` is listed. After the "I decline" button, both filters stay empty.

The Insight Tag stores `li_fat_id` (30 days, after a LinkedIn ad click) and `ln_or` (1 day) on your domain, and `bcookie` (1 year), `lidc` (1 day), `UserMatchHistory` (30 days), and `li_sugr` (90 days) on `linkedin.com`.

#### TikTok Pixel

Category `targeting`. Replace `YOUR_PIXEL_ID` with the pixel ID from TikTok Events Manager, and place the code near the top of `<head>`, below any Consent Mode default, as TikTok asks.

**Approach 1: tag the base code.** The browser requests nothing from TikTok before consent. The code follows the template of the TikTok developer page [Install Pixel using code](https://business-api.tiktok.com/portal/docs?id=1739585702922241).

```html
<script type="text/plain" data-cookie-consent="targeting">
//Part1
!function (w, d, t) {
  w.TiktokAnalyticsObject=t;var ttq=w[t]=w[t]||[];ttq.methods=["page","track","identify","instances","debug","on","off","once","ready","alias","group","enableCookie","disableCookie"],ttq.setAndDefer=function(t,e){t[e]=function(){t.push([e].concat(Array.prototype.slice.call(arguments,0)))}};for(var i=0;i<ttq.methods.length;i++)ttq.setAndDefer(ttq,ttq.methods[i]);ttq.instance=function(t){for(var e=ttq._i[t]||[],n=0;n<ttq.methods.length;n++)ttq.setAndDefer(e,ttq.methods[n]);return e},ttq.load=function(e,n){var i="https://analytics.tiktok.com/i18n/pixel/events.js";ttq._i=ttq._i||{},ttq._i[e]=[],ttq._i[e]._u=i,ttq._t=ttq._t||{},ttq._t[e]=+new Date,ttq._o=ttq._o||{},ttq._o[e]=n||{};var o=document.createElement("script");o.type="text/javascript",o.async=!0,o.src=i+"?sdkid="+e+"&lib="+t;var a=document.getElementsByTagName("script")[0];a.parentNode.insertBefore(o,a)};

//Part 2
  ttq.load('YOUR_PIXEL_ID');
  ttq.page();
}(window, document, 'ttq');
</script>
```

Put every event call in a script tagged `targeting` below the base code. TikTok asks new setups to send `Purchase` in place of `CompletePayment`.

```html
<script type="text/plain" data-cookie-consent="targeting">
  ttq.track('Purchase', {
    value: 49.90,
    currency: 'USD'
  });
</script>
```

**Approach 2: hold, then grant.** This untagged base code from the TikTok developer page [Pixel Cookie consent mode](https://business-api.tiktok.com/portal/docs/pixel-cookie-consent-mode/v1.3) adds the consent methods to `ttq.methods` and calls `ttq.holdConsent()`. The pixel queues its events until the `targeting` case of the callback in [Category mapping](#category-mapping) sends `ttq.grantConsent()`. Keep event calls untagged.

```html
<script>
 // Add the new methods "holdConsent", "revokeConsent", and "grantConsent" to the ttq.methods array
!function (w, d, t) {
  w.TiktokAnalyticsObject=t;var ttq=w[t]=w[t]||[];ttq.methods=["page","track","identify","instances","debug","on","off","once","ready","alias","group","enableCookie","disableCookie","holdConsent","revokeConsent","grantConsent"],ttq.setAndDefer=function(t,e){t[e]=function(){t.push([e].concat(Array.prototype.slice.call(arguments,0)))}};for(var i=0;i<ttq.methods.length;i++)ttq.setAndDefer(ttq,ttq.methods[i]);ttq.instance=function(t){for(var e=ttq._i[t]||[],n=0;n<ttq.methods.length;n++)ttq.setAndDefer(e,ttq.methods[n]);return e},ttq.load=function(e,n){var i="https://analytics.tiktok.com/i18n/pixel/events.js";ttq._i=ttq._i||{},ttq._i[e]=[],ttq._i[e]._u=i,ttq._t=ttq._t||{},ttq._t[e]=+new Date,ttq._o=ttq._o||{},ttq._o[e]=n||{};var o=document.createElement("script");o.type="text/javascript",o.async=!0,o.src=i+"?sdkid="+e+"&lib="+t;var a=document.getElementsByTagName("script")[0];a.parentNode.insertBefore(o,a)};

  // Hold consent before 'ttq.load' is called
  ttq.holdConsent();
  ttq.load('YOUR_PIXEL_ID');
  ttq.page();
}(window, document, 'ttq');
</script>
```

A `ttq.methods` list without `holdConsent` throws a `TypeError`, and the pixel never loads. Approach 2 sends the IP address of every visitor to TikTok, because `events.js` downloads before the answer, and TikTok does not say whether the pixel stores cookies before the grant. Pick Approach 1 where your legal advice says that request needs consent.

**Check.** Before the answer, Approach 1 shows no `tiktok` request and no `_ttp` cookie, and Approach 2 shows the `events.js` request. After the "I agree" button, new `analytics.tiktok.com` requests and the `_ttp` cookie appear. After the "I decline" button, Approach 1 shows nothing, and Approach 2 only the requests from before the answer. The TikTok Pixel Helper extension reports a pixel only once it runs.

The pixel stores `_ttp`, `ttcsid`, `ttcsid_` followed by the pixel code, and `ttclid` on your domain, and cookies on `tiktok.com` and `analytics.pangle-ads.com`. TikTok lists each as an advertising cookie that expires 13 months after its last use, in [About using cookies with TikTok Pixel](https://ads.tiktok.com/help/article/using-cookies-with-tiktok-pixel).

#### Microsoft Clarity

Category `tracking`. Clarity enforces consent signals for visits from the EEA, the UK, and Switzerland since 31 October 2025, according to the Microsoft Clarity documentation. Without a grant, Clarity stores no cookie, so each page of a visit shows as a separate session. Both approaches grant with `consentv2` from the callback in [Category mapping](#category-mapping).

**Approach 1: tag the Clarity code.** Copy the code from your Clarity project under **Settings**, then **Setup**, then **Get tracking code**. Replace its opening `<script>` tag with this one, and place it in `<head>`.

```html
<script type="text/plain" data-cookie-consent="tracking">
```

The tagged code keeps running on the page of a withdrawal, and Microsoft asks site owners to inform Clarity of every change. Call `window.clarity('consent', false)` on that page, inside a `typeof window.clarity` check.

**Approach 2: untagged with cookies turned off.** Turn off **Cookies** under **Settings** > **Setup** > **Advanced settings**, and paste the code into `<head>` unchanged. Clarity then records every visitor without cookies until the visitor accepts `tracking`. With the setting on, Clarity stores cookies at once outside the EEA, the UK, and Switzerland. Erase the Clarity cookies after a refusal or withdrawal by calling `window.clarity('consent', false)` from `user_consent_saved` when `reason` is `'choice'` and `details.tracking` is `false`. Microsoft says the call stops Clarity recording that visitor on that page until the next grant.

**Check.** This console check from the Clarity documentation prints the consent state Clarity holds.

```javascript
clarity('metadata', function (d, upgrade, consent) {
  console.log('consentStatus:', consent);
}, false, true, true);
```

Before the answer, Approach 1 shows no `clarity.ms` request, Approach 2 shows `collect` requests, and neither stores `_clck` or `_clsk`. After the "I agree" button, both cookies appear, and the console check prints an analytics storage key that reads `"GRANTED"`. After the "I decline" button, no Clarity cookie appears.

Clarity stores `_clck` (user ID and preferences) and `_clsk` (joins page views into one session) on your domain, and reads `CLID`, `MUID`, `ANONCHK`, `MR`, and `SM` on Microsoft domains, according to [Clarity Cookies](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-cookies). Grant with `consentv2`, not the older `clarity('consent')`, which Microsoft plans to deprecate.

#### HubSpot

Category `tracking`, or `targeting` when HubSpot loads ad pixels through its tracking code. A HubSpot consent banner set up for your domain records a second answer. Turn it off with this script near the top of `<head>`, above the tracking code, on every page.

```html
<script>
  window.disableHubSpotCookieBanner = true;
</script>
```

In HubSpot, click the settings icon, select **Privacy & Consent**, then the **Cookies** tab, and turn off any consent banner for a domain that loads Cookie Consent.

**Approach 1: grant from the callback.** Load the tracking code untagged. The callback in [Category mapping](#category-mapping) pushes `setHubSpotConsent` with `analytics` from `tracking`, `advertisement` from `targeting`, and `functionality` from `functionality`. HubSpot does not document whether the code stores analytics cookies before the first call, so run the check before you rely on this approach.

```html
<!-- Start of HubSpot Embed Code -->
<script type="text/javascript" id="hs-script-loader" async defer src="https://js.hs-scripts.com/HUB_ID.js"></script>
<!-- End of HubSpot Embed Code -->
```

**Approach 2: tag the tracking code.** No HubSpot request or cookie exists before the visitor accepts, and no HubSpot API call is needed. The live chat widget depends on the tracking code, so visitors who decline do not see the chat. Embedded forms keep working, but a submission without `hubspotutk` is not tied to earlier page views.

```html
<script type="text/plain" data-cookie-consent="tracking" id="hs-script-loader" async defer src="https://js.hs-scripts.com/HUB_ID.js"></script>
```

**Check.** Only the Cookie Consent consent banner shows. Approach 2 shows no `hs-scripts` request before the answer. With Approach 1, a `__hstc` cookie before the answer means the code does not wait for your grant, so switch to Approach 2. HubSpot CMS does not allow a tagged tracking code, so use the HubSpot consent banner there instead. After the "I agree" button, `__hstc`, `hubspotutk`, and `__hssc` appear, and after the "I decline" button they do not.

HubSpot stores `__hstc` and `hubspotutk` (6 months), `__hssc` (30 minutes), and `__hssrc` (session) as analytics cookies. It classifies `messagesUtk`, the chat cookie, as functionality.

#### Calendly

Category `functionality`. Tag the Calendly `widget.js` script, put a fallback link inside the scheduler, and add `hide_gdpr_banner=1` to the URL, so Calendly hides its own consent banner. Calendly asks sites to wait until users accept performance cookies, according to the [Calendly article on cookie management](https://calendly.com/help/calendly-cookie-management-and-banner). The "Tracking cookies" tab describes performance cookies, so that wording read to the letter means `tracking` in place of `functionality`.

Replace `YOUR_LINK` in both places. The tagged removal script deletes the fallback before the tagged `widget.js` draws the scheduler, because tagged scripts of one category run in page order.

```html
<div class="calendly-inline-widget" data-url="https://calendly.com/YOUR_LINK?hide_gdpr_banner=1" style="min-width:320px;height:700px;">
  <p class="cc-fallback" data-cc-category="functionality">Book a time on <a href="https://calendly.com/YOUR_LINK">our Calendly page</a>, or accept functionality cookies to book here. <button type="button" class="open-cookie-preferences">Change my cookie preferences</button></p>
</div>
<script type="text/plain" data-cookie-consent="functionality">
  (function () {
    var fallbacks = document.querySelectorAll('.cc-fallback[data-cc-category="functionality"]');
    for (var i = 0; i < fallbacks.length; i++) {
      fallbacks[i].parentNode.removeChild(fallbacks[i]);
    }
  })();
</script>
<script type="text/plain" data-cookie-consent="functionality" src="https://assets.calendly.com/assets/external/widget.js" async></script>
```

Keep one copy of each script on a page with several schedulers, and both the `cc-fallback` class and the `data-cc-category` attribute on each fallback. Add `.open-cookie-preferences` to `open_preferences_center_selector` as in [Embeds and iframes](#embeds-and-iframes). A Calendly `<iframe>` is not held, so replace it with this embed.

**Check.** Filter on `calendly`: no request appears before the answer, and the fallback shows. After the "I agree" button, `assets.calendly.com` requests appear and the scheduler replaces the fallback. After the "I decline" button, no request appears and the fallback link opens your Calendly page.

#### YouTube

Category `functionality`. A YouTube iframe loads at once and sends the IP address to YouTube before the answer. Replace it with this placeholder, which uses the tagged script and the selector of [Embeds and iframes](#embeds-and-iframes). Take the video ID from Share, then Embed, on YouTube.

```html
<div class="cc-embed"
     data-cc-category="functionality"
     data-cc-src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
     data-cc-title="Product tour video"
     data-cc-width="560"
     data-cc-height="315"
     data-cc-allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share">
  <p>This video plays from YouTube, which receives your IP address. Accept functionality cookies to watch it here, or <a href="https://www.youtube.com/watch?v=VIDEO_ID">watch it on YouTube</a>.</p>
  <button type="button" class="open-cookie-preferences">Change my cookie preferences</button>
</div>
```

Privacy-enhanced mode (`www.youtube-nocookie.com`) still sends the IP address to YouTube, so use it inside the placeholder, never instead of it. The [YouTube Help article on privacy-enhanced mode](https://support.google.com/youtube/answer/171780) covers personalization and says nothing about cookies.

**Check.** Filter on `youtube` and scroll to the placeholder: no request appears before the answer. After the "I agree" button, `www.youtube-nocookie.com` requests appear and the player shows with no reload. After the "I decline" button, no request appears. Search the page source for `data-cc-src`, never `src="https://www.youtube`, to find held players.

Page builder video blocks, a YouTube URL pasted on its own line in WordPress, and theme hero videos write a plain iframe. Leave `autoplay` out of `data-cc-src` unless the video is muted, because Chrome blocks autoplay with sound until the visitor interacts with your site, according to the [Chrome autoplay policy](https://developer.chrome.com/blog/autoplay). A loaded player keeps playing after a withdrawal until the next page load.

## Developers

Free Cookie Consent exposes one global, `cookieconsent`, whose `run()` takes 24 options and 7 callbacks. The script fires 12 DOM events and writes 3 first-party cookies.

### API reference

The API of Cookie Consent 4.2.0 is the `cookieconsent` global, the object `run()` builds, the tagged script attributes, and the [callbacks and DOM events](#callbacks-and-dom-events). Look up the type, values, and default of each of the 24 options in [Configuration options](#configuration-options).

`run()` reads its options object once and ignores unknown keys without a warning. A change of options or texts asks no visitor again, except `demo`, which shows the consent banner again.

| Member | Effect |
| --- | --- |
| `cookieconsent.run(options)` | Starts Cookie Consent once per page and returns its object, or `undefined` while it waits for `<body>`. A second call ignores its options and returns the first object, or `undefined` while the first one is still starting |
| `cookieconsent.openPreferencesCenter()` | Opens the Preferences Center. It exists only once Cookie Consent has started, and calling it earlier throws `TypeError` |
| `cookieconsent.cookieConsentObject` | Live reference to the running object, or `undefined` before it is built. The way to reach the object under the loader |
| `cookieconsent.i18n_enable()` | Exists only on the loader stand-in. A queued call throws `TypeError` in the console once Cookie Consent loads |

The object exposes these members.

| Member | Effect |
| --- | --- |
| `openPreferencesCenter()` | Opens the Preferences Center, even where `cookieconsent.openPreferencesCenter()` is missing, such as a copy bundled into your own code |
| `isLevelInPurposes(level)` | `true` when a category is listed in `notice_banner_purposes_levels`, and always for `strictly-necessary` |
| `log(item, type, log_type)` | Writes `item` to the console with the label `type` while `debug` is on. `log_type` is `'log'`, `'info'`, `'warn'`, `'error'`, or `'table'` |
| `userConsent.acceptedLevels` | The current choice, such as `{"strictly-necessary": true, "functionality": false, "tracking": true, "targeting": false}`, unsaved switch changes included. A category not in use reads `false` |
| `userConsent.userAccepted` | `true` once the visitor answered |
| `userConsentToken` | The consent token. In express mode it stays `undefined` until the first answer of a visitor without a token cookie, and in implied mode it is set on page load |
| `i18n.userLang` | The current language code, which the language menu changes for the current page |

`run()` returns before any page-load callback runs, so callbacks find the object in place. A `run()` called before `<body>` exists waits for `DOMContentLoaded`. Under the TermsFeed loader, `run()` runs from a timer, so its return value is lost. Read `cookieconsent.cookieConsentObject` instead.

The first copy on the page keeps the global. A second loader snippet or 4.2.0 copy does nothing and skips itself without an error. A 4.1.0 or older file added later without the loader replaces the global. A page script that declares `cookieconsent` with `let`, `const`, or `class` stops Cookie Consent from running.

**Console warnings.** With `debug` on, Cookie Consent prints `[<ISO timestamp>][<type>] <message>` lines and a warning for each setup problem, and keeps running. The duplicate-cookie warning, without a timestamp, and errors rethrown from callbacks appear with `debug` off too.

| Console line starts with | Meaning |
| --- | --- |
| `Invalid <option> "<value>", using "<default>"` | Unknown value of a closed-list option |
| `Invalid <option> "<value>", it must be a http(s) URL` | A legal URL is relative or not `http:` or `https:`, so the link is not shown |
| `Invalid <option>, it must be an array of cookie levels` | A category list option is not an array or a string, so it is ignored |
| `Invalid cookie level "<entry>" in <option>` | An unknown category, left out |
| `Invalid cookie_duration "<value>", using 365 days` | The value does not parse to a whole number of 1 or more |
| `Invalid cookie-consent tag level for JavaScript script` | A tagged script has an empty or unknown category and never runs |
| `JavaScript script of the category "<category>" never runs` | The optional category is not in `notice_banner_purposes_levels` |
| `Invalid open_preferences_center_selector` | The selector is not valid CSS, so no element opens the Preferences Center |
| `[Cookie Consent] <cookie name> is set more than once` | Subdomains set different `cookie_domain` values. Use one value everywhere, as [Subdomains](#subdomains) shows |
| `The consent levels cookie is missing or invalid` | `cookie_consent_user_accepted` exists without a valid `cookie_consent_level`, so Cookie Consent removes it and asks again |
| `run() was already called on this page` | A second `run()` call was ignored |
| `window.cookieconsent does not exist` | The script was bundled or wrapped. Use `cookieConsentObject.openPreferencesCenter()` |
| `Error while trying to enable a JavaScript script` | A tagged script failed to release, and the next one runs |
| `Error in Customer Callback <name>` | A callback threw an error. The consent flow continues, and the error is rethrown to the console |

#### How the loader works

The address the TermsFeed generator writes, `//www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js`, serves a small loader. The loader stops at once when the page already holds a loader or a running Cookie Consent. Otherwise it sets `window.cookieconsent` to a stand-in that queues your `run()` call.

The loader then adds 2 `async` scripts to `<head>`, both with the nonce of its own `<script>` tag. The first is the script itself, `https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent-code.js`. The second is a ping that returns an empty script and carries the page hostname and no consent data.

The loader runs your `run()` call once the script file loads, and the script does not make any further request. The loader adds no `charset` attribute, but `www.termsfeed.com` serves both files as `application/javascript; charset=utf-8`, so the page encoding does not change the texts.

#### Attributes of a tagged script

A tagged script is a classic `<script>` element with `type="text/plain"` and `data-cookie-consent`, which Cookie Consent releases when its category is accepted. Cookie Consent reads tagged scripts once, when `run()` starts, so a tagged script added later never runs. Tag your scripts step by step with [Tag your scripts](#tag-your-scripts).

| Attribute | Effect |
| --- | --- |
| `type="text/plain"` | Keeps the browser from running the script. The released copy carries `type="text/javascript"` |
| `data-cookie-consent` | `strictly-necessary`, `functionality`, `tracking`, or `targeting`, case-sensitive. An empty or unknown value logs a warning, and the script never runs. A `text/plain` script without the attribute is ignored |
| `src` | Supported. The released copy loads the same URL |
| `async` | Kept. An external script without `async` holds the rest of its category until it loads, fails, or 10 seconds pass |
| `nonce`, `data-nonce` | Gives the released copy the page nonce. Cookie Consent never lends the nonce to a tagged script without one |
| `defer`, `id`, `integrity`, `crossorigin`, `onload`, `data-*`, any other | Kept on the released copy |
| `initial-data-cookie-consent` | Added by Cookie Consent to the released copy, with its category |

Released scripts run in page order within their category, appended to the end of `<head>`, and categories never wait for each other. A tagged `type="module"` script is held, then runs as a classic script, where `import` and `export` fail. Cookie Consent does not hold iframes, images, or pixels.

### Callbacks and DOM events

Cookie Consent does not send a Google Consent Mode, Microsoft, Meta, TikTok, or HubSpot signal of its own, so every grant and update comes from a callback you write. Pass the `callbacks` option to `run()`, with each name mapped to a function or to the name of a `window` function. A name works only for a top-level `function` declaration or a `var` in a classic script, never for `let`, `const`, `class`, or module code.

```js
function cookieConsentAgreed() {
  console.log('The visitor clicked I agree');
}

cookieconsent.run({
  "consent_type": "express",
  "language": "en",
  "callbacks": {
    "i_agree_button_clicked": "cookieConsentAgreed",
    "user_consent_saved": function (details, reason) {
      console.log('Consent saved', reason, details);
    }
  }
});
```

No callback runs inside `run()`, so `cookieconsent.cookieConsentObject` exists inside every callback. Only `scripts_specific_loaded` and `user_consent_saved` receive arguments.

| Callback | Runs |
| --- | --- |
| `notice_banner_loaded` | Once the consent banner is inserted: on each page load before an answer, and on every page load in demo mode |
| `i_agree_button_clicked` | After a click on the "I agree" button, or the "OK" button in implied mode, once the cookies hold the answer and `user_consent_saved` ran |
| `i_decline_button_clicked` | After a click on the "I decline" button, once the cookies hold the answer and `user_consent_saved` ran |
| `change_my_preferences_button_clicked` | After the "Change my preferences" button of the consent banner opens the Preferences Center. Not for `open_preferences_center_selector` links or `openPreferencesCenter()` |
| `scripts_specific_loaded(level)` | Once a category is released and its external scripts without `async` loaded, failed, or timed out. Only for a category with tagged scripts, or for every released category with `callbacks_force`. At most once per category per page load |
| `scripts_all_loaded` | Once every category in use is accepted and released, after `scripts_specific_loaded`. At most once per page load, with no tagged script or `callbacks_force` needed |
| `user_consent_saved(details, reason)` | With `'choice'` on each answer. With `'page_load'` on each page load before an answer, and on page loads after it only with `user_consent_saved_on_page_load` |

`details` is a copy of the 4 categories, `{"strictly-necessary": true, "functionality": false, "tracking": true, "targeting": false}`, where a category not in use reads `false`. Write records only on `reason === 'choice'`, because `'page_load'` calls repeat a state already saved or not yet chosen. Keep a log of answers with [Record each answer from user_consent_saved](#record-each-answer-from-user_consent_saved).

**DOM events.** Cookie Consent dispatches 12 events on `document`, each a plain `Event` that bubbles to `window`, with data in extra properties, not in `detail`. Cookie Consent ignores `preventDefault()`.

| Event | Extra properties | Dispatched |
| --- | --- | --- |
| `cc_noticeBannerShown` | | Before `notice_banner_loaded` |
| `cc_noticeBannerOkOrAgreePressed` | | On a click on the "I agree" or "OK" button |
| `cc_noticeBannerRejectPressed` | | On a click on the "I decline" button |
| `cc_noticeBannerChangePreferencesPressed` | | On a click on the "Change my preferences" button |
| `cc_preferencesCenterSavePressed` | | On a click on the "Save my preferences" button |
| `cc_preferencesCenterClosePressed` | | On the close button or Escape, which discards unsaved switch changes |
| `cc_userChangedConsent` | `level`, `accepted` | When a switch is toggled, after `acceptedLevels` changes. Nothing is saved yet |
| `cc_userLanguageChanged` | | After the language menu changed both dialogs |
| `cc_freshUser` | | During `run()`, when no valid `cookie_consent_level` cookie exists |
| `cc_userConsentSaved` | `details`, `reason` | Before `user_consent_saved` |
| `cc_scriptsSpecificLoaded` | `level` | Before `scripts_specific_loaded` |
| `cc_scriptsAllLoaded` | | Before `scripts_all_loaded` |

```js
document.addEventListener('cc_userConsentSaved', function (event) {
  console.log(event.reason, event.details);
});
```

**Order on a page load.** Before an answer, Cookie Consent calls `notice_banner_loaded` after `run()` returns, writes `cookie_consent_level`, and calls `user_consent_saved` with `'page_load'`. It then releases the page-load categories and calls `scripts_specific_loaded` and `scripts_all_loaded` under their conditions. After an answer, Cookie Consent releases the accepted categories inside `run()`, then calls the same 2 callbacks. With `user_consent_saved_on_page_load`, it calls `user_consent_saved` first and releases the categories after it. In demo mode, a browser holding an earlier answer gets `notice_banner_loaded` after `scripts_all_loaded`, or right after `user_consent_saved` with that option.

**Order on an answer.** Every answer writes the cookies and calls `user_consent_saved` with `'choice'` first. The "I agree" button then runs the released scripts, hides the consent banner, and calls `i_agree_button_clicked`, `scripts_specific_loaded`, and `scripts_all_loaded`. The "I decline" button hides the consent banner and calls `i_decline_button_clicked`. The "Save my preferences" button releases the accepted categories, hides both dialogs, and calls `scripts_specific_loaded` and `scripts_all_loaded`.

With `page_refresh_confirmation_buttons` on, Cookie Consent reloads instead of releasing, and the reloaded page releases the accepted categories once. The callbacks run before the reload, which cancels the requests they started. Send a request that must arrive with `navigator.sendBeacon()` or `fetch()` with `keepalive: true`.

**Errors in a callback.** A callback error never stops the consent flow. Cookie Consent logs `Error in Customer Callback <name>` with `debug` on, then rethrows the error from a timer, so it reaches the Console and `window.onerror`. Find why a callback does not run in [Callbacks do not fire or fire twice](#callbacks-do-not-fire-or-fire-twice).

**Answer from your own code.** Dispatch an answer event on `document` with `bubbles: true`, after `run()` started, and Cookie Consent handles it as a click on the matching button. This works in implied mode too, where no "I decline" button exists.

```js
document.dispatchEvent(new Event('cc_noticeBannerRejectPressed', { bubbles: true }));
```

Dispatch `cc_noticeBannerOkOrAgreePressed` to accept every category in use, or `cc_preferencesCenterSavePressed` to save the current switches.

#### Re-apply the saved choice on every page

Turn on `user_consent_saved_on_page_load: true` when your `user_consent_saved` code needs the saved choice on every page. The callback then runs on every page load of a visitor who answered, with `'page_load'` and the saved choice. Send Google Consent Mode updates from it, because it runs before Cookie Consent releases any tagged script. An untagged Google tag usually receives the update within its `wait_for_update` time. Set up the flow with [Google Consent Mode v2](#google-consent-mode-v2).

Set `callbacks_force: true` on any page that grants vendor signals from `scripts_specific_loaded`. Without it, the callback runs only for categories with tagged scripts, and an untagged Microsoft Clarity, Meta, TikTok, or HubSpot tag leaves its category with none. With it, the callback runs for each released category, on every page load and every answer.

`scripts_specific_loaded` never runs for a refused category, so your `switch (level)` only grants. It runs for `strictly-necessary` on every page load too. It does not send a denied update, so a vendor granted earlier stays granted on the page of a withdrawal, and tagged scripts that already ran keep running there. Map each category to its signals with [Category mapping](#category-mapping).

### Read the consent state

Read the state from `cookieconsent.cookieConsentObject` in the browser, or from the cookies on your server. Cookie Consent writes 3 first-party cookies with `path=/` and `SameSite=Strict`, without `HttpOnly`, and does not use `localStorage`. Find when each is written and how long it lasts in [How long consent is stored](#how-long-consent-is-stored).

| Cookie | What it holds |
| --- | --- |
| `cookie_consent_level` | The 4 categories with `true` or `false`, as a URL-encoded JSON object, such as `%7B%22strictly-necessary%22%3Atrue%2C%22functionality%22%3Afalse%2C%22tracking%22%3Atrue%2C%22targeting%22%3Afalse%7D` |
| `cookie_consent_user_accepted` | `true` once the visitor answered |
| `cookie_consent_user_consent_token` | A 12-character token of letters and digits that identifies the browser, URL-encoded too, or the value of `user_consent_token`. Implied mode writes a missing token on any page load |

Decoded, `cookie_consent_level` is always an object with the 4 categories in this order, never an array.

```json
{"strictly-necessary":true,"functionality":false,"tracking":true,"targeting":false}
```

`cookie_consent_level` exists before the visitor answers, so treat a category as accepted only when `cookie_consent_user_accepted` is `true` and the category is `true`. An older cookie can keep `true` for a category you removed, while the object reads `false`, so check only categories in your `notice_banner_purposes_levels`. A category you add later reads `false` until the visitor accepts it and saves in the Preferences Center.

```js
function cookieConsentAccepted(category) {
  var cc = window.cookieconsent && window.cookieconsent.cookieConsentObject;
  if (cc) {
    return cc.userConsent.userAccepted === true && cc.userConsent.acceptedLevels[category] === true;
  }
  var cookies = {};
  document.cookie.split(';').forEach(function (pair) {
    var index = pair.indexOf('=');
    if (index > -1) cookies[pair.slice(0, index).trim()] = pair.slice(index + 1).trim();
  });
  if (cookies['cookie_consent_user_accepted'] !== 'true' || !cookies['cookie_consent_level']) return false;
  try {
    return JSON.parse(decodeURIComponent(cookies['cookie_consent_level']))[category] === true;
  } catch (error) {
    return false;
  }
}
```

The function reads the object once Cookie Consent starts, and the cookie before that. `acceptedLevels` includes unsaved switch changes while the Preferences Center is open, so code that follows only saved answers listens for `cc_userConsentSaved`.

On your server, apply the same checks. PHP decodes `$_COOKIE`, and Python frameworks hand over the raw string.

```php
function cookie_consent_accepted(string $category): bool
{
    if (($_COOKIE['cookie_consent_user_accepted'] ?? '') !== 'true') return false;
    $levels = json_decode(rawurldecode($_COOKIE['cookie_consent_level'] ?? ''), true);
    return is_array($levels) && ($levels[$category] ?? false) === true;
}
```

```python
import json
from urllib.parse import unquote

def cookie_consent_accepted(cookies, category):  # request.COOKIES in Django, request.cookies in Flask
    if cookies.get("cookie_consent_user_accepted") != "true":
        return False
    try:
        levels = json.loads(unquote(cookies.get("cookie_consent_level", "")))
    except ValueError:
        return False
    return isinstance(levels, dict) and levels.get(category) is True
```

Node.js with `cookie-parser`, Ruby on Rails, and ASP.NET Core decode cookie values too, so parse `req.cookies.cookie_consent_level`, `cookies[:cookie_consent_level]`, or `Request.Cookies["cookie_consent_level"]` as JSON after the same `cookie_consent_user_accepted` check.

Your server sees a new answer only from the next request, and `SameSite=Strict` keeps the cookies off the first request from another site, such as a search result. For a visitor who has not accepted, print the tagged script instead of nothing, so Cookie Consent releases it on the page where they answer. A full-page cache that serves one copy to every visitor ignores the cookie, so exclude those pages or decide in the browser.

**Check what your code reads.** Close every private window, then open a new one with Chrome DevTools.

1. Load your site, click the "Change my preferences" button, set the switch of a category you use to Active, and click the "Save my preferences" button.
2. In the Network tab, select the **Doc** filter and reload. The `Cookie` request header of the document carries the 3 cookies.
3. Check that your code returns `true` for that category and `false` for the other optional categories.

### Content Security Policy

Cookie Consent needs one script host, `www.termsfeed.com`, one inline `<style>` element, and one inline `run()` script. A Content Security Policy (CSP) that misses one of these hides the consent banner or shows it unstyled. Cookie Consent does not send `fetch` or `XMLHttpRequest` requests or load a stylesheet, font, or image, so `connect-src`, `img-src`, and `font-src` need no entry.

| Request | Directive |
| --- | --- |
| The loader, `https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js` | `script-src` |
| The script, `https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent-code.js` | `script-src` |
| The ping, `https://www.termsfeed.com/public-ping/cookie-consent/4.2.0/cookie-consent.js/<page hostname>` | `script-src` |
| The inline `run()` script | `script-src`, with a nonce, a hash, or `'unsafe-inline'` |
| The inline `<style>` element of the consent banner | `style-src`, with a nonce or `'unsafe-inline'` |
| Released tagged scripts | `script-src`, with the hosts they load from |

A self-hosted copy replaces the 3 TermsFeed requests with one request to your own host.

#### Minimum Content Security Policy

Add the hosts of your tagged scripts, such as `https://www.googletagmanager.com`, to `script-src`.

```http
Content-Security-Policy: script-src 'self' 'unsafe-inline' https://www.termsfeed.com; style-src 'self' 'unsafe-inline'
```

This policy lets every inline script and style run, injected markup included. Use it only where your site already allows `'unsafe-inline'`, and move to a nonce-based policy otherwise.

**Nonce-based policy.** Put the page nonce on the 2 script tags the generator writes, and on any script you add in its optional step. Replace `R4nd0m` with the value your server generates on each request.

```http
Content-Security-Policy: script-src 'nonce-R4nd0m' 'strict-dynamic'; style-src 'self' 'nonce-R4nd0m'; object-src 'none'; base-uri 'self'
```

```html
<script type="text/javascript" src="https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js" charset="UTF-8" nonce="R4nd0m"></script>
<script type="text/javascript" charset="UTF-8" nonce="R4nd0m">
document.addEventListener('DOMContentLoaded', function () {
  cookieconsent.run({"notice_banner_type":"headline","consent_type":"express","palette":"dark","language":"en","page_load_consent_levels":["strictly-necessary"]});
});
</script>
<script type="text/plain" data-cookie-consent="tracking" async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXX" nonce="R4nd0m"></script>
```

The loader writes its own nonce on the 2 scripts it adds. The `<style>` element takes the nonce of the script that loaded Cookie Consent, so allow that nonce in `style-src`. No `run()` option sets a nonce. Write the nonce on every tagged script, as `nonce` or `data-nonce`, because a nonce-based policy blocks a released inline script without one. A released external script without a nonce loads where the policy lists its host or carries `'strict-dynamic'`.

`'strict-dynamic'` makes the browser ignore `'unsafe-inline'`. A policy built on host lists needs `'unsafe-inline'` for released inline scripts. Inline handlers such as `onload` on a tagged script stay blocked without `'unsafe-inline'` or `'unsafe-hashes'`, so attach them from code.

Each framework exposes the page nonce in its own place. In Next.js, the [proxy file](https://nextjs.org/docs/app/guides/content-security-policy) sets an `x-nonce` header that the root layout reads with `headers()`. Angular takes [`ngCspNonce`](https://angular.dev/best-practices/security), which covers only the styles Angular adds. Django with django-csp has [`request.csp_nonce`](https://django-csp.readthedocs.io/en/latest/nonce.html), [Ruby on Rails](https://guides.rubyonrails.org/security.html) has `content_security_policy_nonce`, and Express with [Helmet](https://github.com/helmetjs/helmet) takes a value you generate per request, keep in `res.locals`, and pass to `script-src` as a function.

**Check the policy.** Deploy the policy and clear any page cache. Close every private window, then open a new one, so no saved answer hides the consent banner.

1. Reload with the Console open. No line contains `violates the following Content Security Policy directive`, and the consent banner shows with its styles.
2. Filter the Network tab on `termsfeed` and reload. The loader, `cookie-consent-code.js`, and the ping return status 200.
3. Under a nonce-based policy, turn on `debug: true`, reload, and read the Console line `Nonce for the style tag:`, which shows your nonce, not `null`. Remove `debug` afterward.
4. Filter on the host of an optional tagged script, such as `googletagmanager.com`, and click the "I agree" button. The script loads without a new violation line.

Work through a consent banner that a policy or a blocker still hides with [Ad blockers and CSP hide the banner](#ad-blockers-and-csp-hide-the-banner).

### DOM and CSS reference

The ids and top-level classes Cookie Consent adds start with `termsfeed-com---`, and most inner classes start with `cc-`. `is-active`, `is-inactive`, and the `open_preferences_center` id do not carry a prefix. Cookie Consent inserts the consent banner at `run()` before an answer and in demo mode, and appends the Preferences Center to `<body>` the first time it opens.

```text
body
├─ div#termsfeed-com---nb.termsfeed-com---reset.termsfeed-com---nb.<palette>.<layout>.termsfeed-com---lang-<code>
│  └─ div.cc-nb-main-container
│     ├─ div.cc-nb-title-container > p#termsfeed-com---nb-title.cc-nb-title
│     ├─ div.cc-nb-text-container > p#termsfeed-com---nb-text.cc-nb-text > span.cc-nb-text-content (+ span.cc-nb-text-urls)
│     └─ div.cc-nb-buttons-container > button.cc-nb-okagree, button.cc-nb-reject, button.cc-nb-changep
└─ div#termsfeed-com---preferences-center.termsfeed-com---pc-overlay.<palette>.termsfeed-com---reset.termsfeed-com---lang-<code>
   └─ div.termsfeed-com---pc-dialog > div.cc-pc-container
      ├─ div.cc-pc-head > div.cc-pc-head-title, div.cc-pc-head-lang (button.cc-pc-head-close, select.cc-pc-head-lang-select)
      ├─ div.cc-cp-body > div.cc-cp-body-tabs (button.cc-cp-body-tabs-item.cc-cp-body-tabs-item-link > span),
      │                   div.cc-cp-body-content > div.cc-cp-body-content-entry (h3, p, div.cc-custom-checkbox > input + label)
      └─ div.cc-cp-foot > div.cc-cp-foot-byline, div.cc-cp-foot-button > button.cc-cp-foot-save
```

| Selector | Element |
| --- | --- |
| `#termsfeed-com---pc-title` | The Preferences Center title, "Cookies Preferences Center" |
| `#termsfeed-com---title_<item>`, `#termsfeed-com---content_<item>` | A tab button and its panel, where `<item>` is `your_privacy`, a category ID, or `more_information` |
| `#termsfeed-com---level-<category>`, `input[name="<category>"]` | The switch of a category. Its label, `#termsfeed-com---level-<category>_label`, carries `is-active` or `is-inactive` |
| `.termsfeed-com---nb-headline`, `-simple`, `-interstitial`, `-standalone` | The layout of the consent banner. The `interstitial` layout sits in `.termsfeed-com---nb-interstitial-overlay` |
| `.termsfeed-com---palette-light`, `.termsfeed-com---palette-dark` | Both dialogs, from `palette` |
| `.termsfeed-com---is-hidden` | The consent banner after an answer, with `display: none` |
| `.termsfeed-com---is-visible` | The Preferences Center overlay while it is open |
| `.cc-nb-okagree`, `.cc-nb-reject`, `.cc-nb-changep` | The "I agree" (or "OK"), "I decline", and "Change my preferences" buttons |
| `.cc-nb-text-purposes-item`, `.cc-nb-text-urls-privacy`, `.cc-nb-text-urls-impressum` | A purpose in the consent banner sentence, and the legal links |
| `.cc-pc-head-title-text` | The `website_name` text |
| `.cc-cp-foot-byline`, `.cc-cp-foot-save` | The credits line "Cookie Consent by TermsFeed" and the "Save my preferences" button |

Released scripts carry `initial-data-cookie-consent`. At 320px wide or less, or 480px high or less, every layout becomes a scrolling panel fixed at the bottom right, 200px high.

**Accessibility.** Both dialogs carry `role="dialog"`, translated accessible names, and `lang` and `dir` attributes, with `dir="rtl"` for Arabic and Hebrew. The consent banner has no close button and ignores Escape. Only the `interstitial` and `standalone` layouts carry `aria-modal="true"`, and they keep Tab inside the consent banner while the Preferences Center is closed. An answer given with the focus inside the consent banner returns the focus to where it was before. The Preferences Center traps the focus, closes on Escape unless `preferences_center_close_button_hide` is on, and returns the focus on close.

**z-index.** The Preferences Center declares `999999999999`, the consent banner `99999999999`, and the interstitial overlay `9999999999`. Chrome caps each at 2147483647, so the order in the page decides. A positioned element of yours with `z-index: 2147483647` that comes later in the page covers the consent banner.

**Override the styles.** Cookie Consent appends its `<style>` element to `<head>` at `run()`, after your stylesheets, so its rules take precedence over yours at equal specificity. Use a more specific selector, such as `#termsfeed-com---nb .cc-nb-okagree`, or `!important`. Only `!important` overrides the button margins, the tab font, the palette backgrounds of the panels, and the `display` of the credits line. Restyle the common elements with [Colors and custom CSS](#colors-and-custom-css).

### Single-page applications

A single-page application (SPA) changes routes without a page load, so Cookie Consent starts once and reads tagged scripts once.

1. Put the loader, the `run()` script, and every tagged script in the host page (`index.html`, `app.html`, or the root layout), outside the element your framework mounts into. Write each tagged script as a plain `<script>` element, never with a component that recreates it.
2. Call `run()` once, from the host page, never from a component that mounts on each route. A second call ignores its options, a new `language` included.
3. Send page views and load route code only when the visitor accepted the category.
4. Give your cookie settings link the id `open_preferences_center`. Cookie Consent checks the selector on every click, so links rendered later work. It cancels the default action of the click, so a router link that checks `event.defaultPrevented` stays on the route.

The generator wraps `run()` in a `DOMContentLoaded` listener, so a script that starts after that event, such as a Next.js `afterInteractive` script, never calls it. Start such a script this way.

```js
function startCookieConsent() {
  window.cookieconsent.run({ notice_banner_type: 'headline', consent_type: 'express', palette: 'dark',
    language: 'en', page_load_consent_levels: ['strictly-necessary'] });
}
if (document.readyState === 'loading') {
  document.addEventListener('DOMContentLoaded', startCookieConsent);
} else {
  startCookieConsent();
}
```

Call this function from your router on each route change. It skips the first call, where the tagged scripts count the page themselves. Turn off the Google Analytics 4 Enhanced measurement option "Page changes based on browser history events", as the [Google Analytics help](https://support.google.com/analytics/answer/9216061) describes, so each route counts once.

```js
var firstRouteSeen = false;

function sendPageViewAfterConsent() {
  if (!firstRouteSeen) { firstRouteSeen = true; return; }
  var cc = window.cookieconsent && window.cookieconsent.cookieConsentObject;
  if (!cc || cc.userConsent.acceptedLevels.tracking !== true) return;
  if (typeof gtag === 'function') {
    gtag('event', 'page_view', { page_location: location.href, page_title: document.title });
  }
  if (window._hsq) {
    window._hsq.push(['setPath', location.pathname + location.search]);
    window._hsq.push(['trackPageView']);
  }
}

// React Router: useEffect(sendPageViewAfterConsent, [location.pathname]);
// Next.js:      useEffect on usePathname() in a client component of the root layout
// Vue Router:   router.afterEach(function () { sendPageViewAfterConsent(); });
// Angular:      router.events.pipe(filter(e => e instanceof NavigationEnd)).subscribe(sendPageViewAfterConsent);
// SvelteKit:    afterNavigate(sendPageViewAfterConsent);
// Astro:        document.addEventListener('astro:page-load', sendPageViewAfterConsent);
// Turbo:        document.addEventListener('turbo:load', sendPageViewAfterConsent);
```

Load a script a route adds, such as a chat widget, with this function, which uses `cookieConsentAccepted()` from [Read the consent state](#read-the-consent-state).

```js
function loadWhenAccepted(category, src) {
  function inject() {
    if (document.querySelector('script[src="' + src + '"]')) return;
    var script = document.createElement('script');
    script.src = src;
    script.async = true;
    document.head.appendChild(script);
  }
  var cc = window.cookieconsent && window.cookieconsent.cookieConsentObject;
  var releasedOnPageLoad = cc && cc.userConsent.userAccepted !== true && cc.userConsent.acceptedLevels[category] === true;
  if (cookieConsentAccepted(category) || releasedOnPageLoad) { inject(); return; }
  document.addEventListener('cc_userConsentSaved', function listener(event) {
    if (event.details[category] === true) {
      document.removeEventListener('cc_userConsentSaved', listener);
      inject();
    }
  });
}
```

Call `window.cookieconsent?.cookieConsentObject?.openPreferencesCenter()` from a button, because `cookieconsent.openPreferencesCenter()` throws `TypeError` before Cookie Consent starts.

**Next.js.** Load the loader with `next/script` and `strategy="beforeInteractive"`, and the `startCookieConsent()` code with `strategy="afterInteractive"`. `afterInteractive` scripts load in no fixed order. Leave `async` off external tagged scripts, because React moves a script with `src` and `async` into the head. In this App Router layout, `cookieConsentRunScript` holds the `startCookieConsent()` code as a string, and `ga4ConfigScript` the Google Analytics 4 config.

```tsx
// app/layout.tsx (Pages Router: the loader goes in pages/_document.tsx, the run() script in pages/_app.tsx)
<html lang="en">
  <head>
    <script type="text/plain" data-cookie-consent="tracking" src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX" />
    <script type="text/plain" data-cookie-consent="tracking" dangerouslySetInnerHTML={{ __html: ga4ConfigScript }} />
  </head>
  <body>
    {children}
    <Script src="https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js" strategy="beforeInteractive" />
    <Script id="cookie-consent-run" strategy="afterInteractive">{cookieConsentRunScript}</Script>
  </body>
</html>
```

`GoogleAnalytics` from `@next/third-parties/google` loads the Google tag untagged, so Cookie Consent never holds it. Put the Consent Mode defaults in a `beforeInteractive` inline script above the loader, so they are the first script in `<head>`, after only the charset meta. Then follow [Google Consent Mode v2](#google-consent-mode-v2).

**Vue and Nuxt.** The Vue template compiler ignores `<script>` tags in components, so tagged scripts stay in `index.html`. In Nuxt 3 and 4, declare every script in `app.head` of `nuxt.config.ts`, never with `useHead` in a page. Leave `charset` out of these entries, because Nuxt keeps only one tag with a `charset` key, the page character set, and drops the others.

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  app: { head: { script: [
    { type: 'text/plain', 'data-cookie-consent': 'tracking', async: true, src: 'https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX' },
    { src: 'https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js', tagPosition: 'bodyClose' },
    { tagPosition: 'bodyClose', innerHTML: '/* the startCookieConsent() code */' },
  ] } },
});
```

Call the page view function from `useRouter().afterEach` in a plugin whose name ends in `.client.ts`. On the Nuxt server, read both cookies with `useCookie`. Nuxt Scripts loads a script once the `consent` promise of `useScriptTriggerConsent()` resolves, so resolve it from `scripts_specific_loaded` with `callbacks_force: true`.

**Angular.** Angular strips `<script>` tags from templates, so paste the code into `src/index.html`, never into the `scripts` array of `angular.json`. Wrap the global in a service that checks `isPlatformBrowser()`, so `@angular/ssr` never reaches `window`. Under a CSP, write the nonce on each Cookie Consent tag and `ngCspNonce` on `<app-root>`.

**SvelteKit.** Paste the Cookie Consent block into `src/app.html` after the `<div style="display: contents">` that holds `%sveltekit.body%`, and the tagged scripts before `%sveltekit.head%`. Keep tagged scripts out of `<svelte:head>`, and add `nonce="%sveltekit.nonce%"` when `kit.csp` uses nonces.

**Astro and Turbo Drive.** Both swap the whole `<body>` on navigation. Put the tagged scripts and the Cookie Consent block in the `<head>` of the shared layout, with `is:inline` on each Astro script. Keep the `run()` script identical on every page. Add one of these scripts after the Cookie Consent block, so the consent banner moves into the new body. Use `append` instead of `prepend` with `notice_banner_append: "beforeend"`.

```js
// Astro: the style element moves too, or both dialogs lose their styles
document.addEventListener('astro:before-swap', function (event) {
  document.head.querySelectorAll('style').forEach(function (style) {
    if (style.textContent.indexOf('termsfeed-com---') !== -1) event.newDocument.head.append(style);
  });
  var banner = document.getElementById('termsfeed-com---nb');
  if (banner) event.newDocument.body.prepend(banner.closest('.termsfeed-com---nb-interstitial-overlay') || banner);
});

// Turbo: remove the copy in the cached page first
document.addEventListener('turbo:before-render', function (event) {
  var banner = document.getElementById('termsfeed-com---nb');
  if (!banner) return;
  var cachedCopy = event.detail.newBody.querySelector('#termsfeed-com---nb');
  if (cachedCopy) (cachedCopy.closest('.termsfeed-com---nb-interstitial-overlay') || cachedCopy).remove();
  event.detail.newBody.prepend(banner.closest('.termsfeed-com---nb-interstitial-overlay') || banner);
});
```

`data-turbo-permanent` does not keep the consent banner, because the new page never holds an element with its id.

**Check your SPA.** Test a production build in express mode with the default `page_load_consent_levels` and `debug: true`. Close every private window, then open a new one.

1. Filter the Network tab on `collect` and follow 2 links. The consent banner stays on screen once, and no request appears, unless an untagged Google tag sends cookieless requests with `gcs=G100`.
2. Click the "I agree" button. `collect` requests appear without a reload, with `gcs=G111` under Consent Mode when the `targeting` category is in use, and `gcs=G101` without it.
3. Navigate to 2 more routes. One `en=page_view` request appears per route, and no `run() was already called on this page` warning.
4. Click your cookie settings link on a route rendered after start. The Preferences Center opens.

### Versions and upgrades

The version sits in the script address, such as `4.2.0` in `//www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js`. The TermsFeed generator writes 4.2.0 today, and a site on 4.0.0 or 4.1.0 keeps its version until you change the address. Each version has its own loader. Fixes to 4.2.0 replace the hosted file under the same number, so every 4.2.0 site gets them on its next page load.

Filter the Network tab on `cookie-consent` to read the version of a live page. In a self-hosted file, `user_consent_saved_on_page_load` appears only in 4.2.0, `initial-data-cookie-consent` in 4.1.0 and 4.2.0, and `initial-cookie-consent` in 4.0.0. All 3 versions write the same cookies in the same format, so saved answers stay valid after an upgrade.

| Area | What changes in 4.2.0 |
| --- | --- |
| Tag attribute | 4.0.0 reads `cookie-consent="<category>"`. 4.1.0 and 4.2.0 read `data-cookie-consent="<category>"` |
| Options | 4.2.0 reads 5 options 4.0.0 ignores. 4.1.0 reads 3 of them, `cookie_duration`, `callbacks`, and `callbacks_force`. `notice_banner_purposes_levels` and `user_consent_saved_on_page_load` are new |
| On/off options | Before 4.2.0, any truthy value means on, `"false"` included, and `debug` and `demo` need the string `"true"`. 4.2.0 takes `true` or `"true"` in any letter case as on, and every other value as off |
| `language` | Before 4.2.0, the option alone decides, default `en`. Without it, 4.2.0 follows the browser languages, then English |
| `palette`, `notice_banner_type` | Before 4.2.0, an unknown value or another letter case gives `dark` or `simple`. 4.2.0 reads any letter case and falls back to `light` or `headline` |
| `page_load_consent_levels` | Before 4.2.0, a case-sensitive array only. 4.2.0 takes an array or one category as a string |
| Legal URLs | 4.2.0 checks each URL on its own and accepts only absolute `http:` or `https:` URLs. Before, with both set, one failing URL hides both links |
| Cookie lifetime | 4.0.0 writes 62-day answer cookies and a 3,650-day token. An invalid `cookie_duration` gives a session cookie in 4.1.0 and 365 days in 4.2.0 |
| Token in implied mode | 4.2.0 writes a missing token cookie on a page load of a visitor who answered |
| Callbacks | 4.2.0 passes `(details, reason)` to `user_consent_saved` and calls it before any release. `scripts_specific_loaded` runs once per category, and `scripts_all_loaded` whenever every category in use is released. Callback errors reach the console |
| Releases | An external script without `async` holds its category until it loads, fails, or 10 seconds pass |
| A second `run()` | Keeps the first instance, where earlier versions add a second consent banner |
| Consent banner text | Lists the purposes of the categories in use |

**Upgrade to 4.2.0.** Make the change on a test copy of your site first.

1. Replace `4.0.0` or `4.1.0` with `4.2.0` in the loader address, on every page or template.
2. On a 4.0.0 site, replace ` cookie-consent="` with ` data-cookie-consent="`, with the leading space, so attributes that already read `data-cookie-consent="` stay as they are.
3. Set each on/off option to `true` or `false`, and set `language` to the language every visitor starts in.
4. Under Google Consent Mode, keep the denied defaults as the first script in `<head>`, after only the charset meta. Send updates from `user_consent_saved` with `user_consent_saved_on_page_load: true`, and other vendor signals from `scripts_specific_loaded` with `callbacks_force: true`.
5. Filter the records you write in `user_consent_saved` on `reason === 'choice'`.
6. Replace unprefixed ids in your CSS and scripts, such as `#cc-nb-title`, with the prefixed ids of the [DOM and CSS reference](#dom-and-css-reference), such as `#termsfeed-com---nb-title`.
7. Under a nonce-based CSP, write the page nonce on the loader tag and allow it in `style-src`.
8. Publish with `debug: true` and clear the page cache. Close every private window, then open a new one, filter the Network tab on `cookie-consent`, and confirm the requests carry `4.2.0` and no Console line contains `Invalid`. Remove `debug` afterward.

A self-hosted copy changes only when you replace the file with `https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent-code.js` and apply your text changes again, as [Self-host](#self-host) shows.

## Compliance

By default, Cookie Consent holds the optional scripts you tag until the visitor agrees, which covers the part of the cookie rules that asks for consent first. Whether your site complies depends on the scripts you run and the visitors you serve. Every legal summary in this README is for orientation, not legal advice.

### Cookie banner laws in the EU, UK, and US

Yes, you need a cookie consent banner if your site stores or reads anything that is not strictly necessary on the devices of EU or UK visitors. The ePrivacy Directive and the UK Privacy and Electronic Communications Regulations (PECR) require consent before a site stores or reads information on a device unless it is strictly necessary. The GDPR defines that consent, and it reaches a business outside the EU that offers goods or services to people in the EU or monitors their behavior there.

| Region | Law | What it asks for storage that is not strictly necessary |
| --- | --- | --- |
| EU and the European Economic Area (EEA) | ePrivacy Directive, Article 5(3), with the GDPR | Consent before the storage, with clear information first |
| United Kingdom | PECR, regulation 6, with the UK GDPR | Consent before the storage, except where an exception applies |
| Switzerland | Telecommunications Act, Article 45c, and the Federal Act on Data Protection (FADP) | Clear information and a way to refuse, with consent first where the processing is high-risk or unexpected |
| United States | State privacy laws, such as the California Consumer Privacy Act (CCPA) | A way to opt out of the sale or sharing of personal data and of targeted advertising |

Cookie Consent has no location rules, so every visitor sees the same consent banner. In the UK, Schedule 12 of the Data (Use and Access) Act 2025, in force since 5 February 2026, added exceptions to [PECR](https://www.termsfeed.com/blog/pecr/) for statistics, appearance, and emergency assistance. Most third-party analytics setups do not meet the statistics conditions, and EU visitors need consent first, so tag analytics with `tracking`.

California requires businesses above its thresholds to honor opt-out signals such as Global Privacy Control (GPC). Cookie Consent does not read GPC or offer a "Do Not Sell or Share" link. Read the opt-out rules in [What Is Global Privacy Control?](https://www.termsfeed.com/blog/global-privacy-control/).

Storage strictly necessary for a service the visitor asked for needs no consent, and scripts tagged `strictly-necessary` run on every page load. The 3 Cookie Consent cookies record the choice, which the French data protection authority (CNIL) and the ICO treat as exempt.

| Tool | Category |
| --- | --- |
| Google Analytics 4, Microsoft Clarity, HubSpot | `tracking` |
| Meta Pixel, Google Ads, TikTok Pixel, LinkedIn Insight Tag | `targeting` |
| YouTube embeds, Calendly | `functionality` |

Tag a CAPTCHA `strictly-necessary` when it secures a login and nothing else. A cookieless analytics tool still falls under Article 5(3) when its JavaScript reads information from the device, according to the European Data Protection Board (EDPB) Guidelines 2/2023. Tag it with `tracking` unless it meets an exemption in [Analytics Tools and GDPR Consent](https://www.termsfeed.com/blog/analytics-tools-gdpr-consent/).

### Reject button and cookie walls

Keep the "I decline" button, which Cookie Consent shows next to the "I agree" button by default in express mode, so refusing takes the same single click as accepting. [Article 7(3) of the GDPR](https://www.termsfeed.com/blog/gdpr-articles/) makes withdrawing as easy as giving consent, and the EDPB and the CNIL hold refusing to the same test. The CNIL fined Google 150 million euros and Facebook 60 million euros, according to its announcement of 6 January 2022, because refusing took more effort than accepting.

With the defaults, the switches of optional categories start off unless `page_load_consent_levels` lists them. The "I decline" button has the same background color as the "I agree" button in both palettes.

The `interstitial` and `standalone` layouts make no cookie wall while they show the "I decline" button, because each answer uncovers the page. The EDPB Guidelines 05/2020 rule out [cookie consent walls](https://www.termsfeed.com/blog/gdpr-no-cookie-consent-walls/), where access depends on accepting. Keep the navigation and the checkout untagged, and give each blocked feature a fallback, such as a contact link in place of a chat widget.

Leave `notice_banner_reject_button_hide` off. With it on, refusing takes at least 2 clicks, through the "Change my preferences" and "Save my preferences" buttons. Turn it on only after you decide that the EU and UK rules do not reach your site, which is a legal decision. Implied mode never shows the "I decline" button either, and a CSS rule such as `.cc-nb-reject { display: none; }` hides it.

Visitors withdraw consent in the Preferences Center. Place its link in the footer of every page, next to your Privacy Policy link, with [Preferences center link](#preferences-center-link).

### Prove consent with your own log

Keep your own record of each answer, because Cookie Consent stores the choice only in the browser. [Article 7(1) of the GDPR](https://www.termsfeed.com/blog/gdpr-articles/) requires the controller, the business that decides why data is collected, to show that the person consented. The Cookie Consent script does not send requests, and the loader ping carries the page hostname and no consent data.

The consent token identifies the browser, not the person, and links the browser to your record for as long as the token cookie lasts. Keep only what the record needs.

- **The consent token**, from `cookieconsent.cookieConsentObject.userConsentToken`.
- **The time of the answer**, from your server clock.
- **The choice**, the 4 categories as `true` or `false`.
- **The language**, from `cookieconsent.cookieConsentObject.i18n.userLang`.
- **The versions**, `4.2.0` and a label for your configuration.
- **The page** where the visitor answered.

Fixes to 4.2.0 replace the hosted file under the same version number, so keep a dated copy of the texts in each language your site uses.

#### Record each answer from user_consent_saved

The `user_consent_saved` callback receives the 4 categories and a `reason`. The `reason` is `'choice'` for an answer, and `'page_load'` on page loads before the answer, or after it with `user_consent_saved_on_page_load`. Replace `/consent-log` with an endpoint on your server that accepts a JSON `POST`.

```js
cookieconsent.run({
  "callbacks": {
    "user_consent_saved": function (details, reason) {
      if (reason !== 'choice') {
        return;
      }
      var consentObject = cookieconsent.cookieConsentObject;
      fetch('/consent-log', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          token: consentObject.userConsentToken,
          choice: details,
          language: consentObject.i18n.userLang,
          script_version: '4.2.0',
          configuration: '2026-10-18',
          page: window.location.href
        }),
        keepalive: true
      });
    }
  }
});
```

The `keepalive` flag finishes the request when the page unloads. Leave `demo` off, because demo answers without a saved token cookie get a new token each time.

To tie records to accounts, store the token next to the account when the visitor logs in. In express consent the token stays `undefined` until the first answer, so send it from this callback for a visitor who logs in first. The `user_consent_token` option writes your value only when the browser holds no token cookie yet. A visitor on 2 browsers gets 2 tokens.

A consent log proves what the visitor chose, not that your scripts waited for that choice. Test the blocking after every change to your tags, with express consent and the default `page_load_consent_levels`. Filter the Network tab on the host of an optional tagged script, such as `connect.facebook.net`. Confirm that no request appears before the "I agree" button, and save the tab as a dated HAR file.

### Google AdSense and the IAB TCF

Tagging Google AdSense with `targeting` holds the ads back by default until the visitor accepts, but it does not unlock personalized ads in the EEA, the UK, and Switzerland. Google requires a certified consent management platform (CMP) integrated with the IAB Transparency and Consent Framework (TCF) for those ads. The rule applies from 16 January 2024 in the EEA and the UK, and from 31 July 2024 in Switzerland. Cookie Consent does not write a TC string or a Global Privacy Platform (GPP) string, does not provide a `__tcfapi` function, and is not certified by Google.

Tag the AdSense loader and the push script of every ad unit with `targeting`. With express consent and the default `page_load_consent_levels`, a filter on `pagead2.googlesyndication.com` in the Network tab shows no request until the "I agree" button loads `adsbygoogle.js`. A Google Consent Mode update is a separate system and does not produce a TC string. Set it up with [Google Consent Mode v2](#google-consent-mode-v2).

Pick 1 of 2 options, and keep one consent prompt on the page.

1. **Replace Cookie Consent with a Google-certified CMP**, such as the European regulations message in the "Privacy & messaging" tab of AdSense, so visitors who consent become eligible for personalized ads. Remove the Cookie Consent code when it goes live, and find a leftover banner with [2 cookie banners appear](#2-cookie-banners-appear).
2. **Keep Cookie Consent and accept limited ads.** Google serves visitors in the EEA, the UK, and Switzerland who accept `targeting` at most non-personalized or limited ads. Read the details on [the Google help page on limited ads](https://support.google.com/adsense/answer/14210870?hl=en).

Ask any other ad network in writing whether it requires a TC string for that traffic, and tag its script with `targeting`.

### What Cookie Consent does not do

Cookie Consent 4.2.0 shows a consent banner and holds the optional scripts you tag. A site that needs regional consent banners, a server-side consent log, or vendor changes without a deploy needs a hosted CMP.

| Limit | Workaround |
| --- | --- |
| No location detection | Keep express consent, which asks first in every region |
| No consent log on a server | Send each answer from a callback, with [Record each answer from user_consent_saved](#record-each-answer-from-user_consent_saved) |
| No IAB TCF or GPP string | Choose an option in [Google AdSense and the IAB TCF](#google-adsense-and-the-iab-tcf) |
| No Global Privacy Control, Do Not Track, or "Do Not Sell or Share" link | Handle them with another tool where a US state law requires it |
| No new question after a configuration change other than `demo` | Expire the answer with a version cookie, in [How long consent is stored](#how-long-consent-is-stored) |
| No consent shared across separate domains | Share one answer across the subdomains of one domain with [Subdomains](#subdomains) |
| No blocking of untagged scripts | Tag every optional script with [Tag your scripts](#tag-your-scripts) |
| No blocking of iframes, images, or pixels | Use a placeholder a tagged script fills, with [Embeds and iframes](#embeds-and-iframes) |
| No ES module scripts: a tagged module runs as a classic script and fails on `import` | Tag the classic build of the library |
| No scripts added after `run()` | Load them from a callback, with [Single-page applications](#single-page-applications) |
| No cookie deletion after a refusal | Delete first-party vendor cookies from a callback, with [How long consent is stored](#how-long-consent-is-stored) |
| No stop for tagged scripts that already ran on the page | Reload the page with [Reload after consent](#reload-after-consent). A Google Consent Mode update from `user_consent_saved` sends `denied` at once |
| No vendor consent signals of its own | Send Google Consent Mode from `user_consent_saved` and the other signals from `scripts_specific_loaded`, with [Category mapping](#category-mapping) |
| No cookie scanner | List the cookies in the Application tab of Chrome DevTools |
| No WordPress Consent API | Tag the scripts the plugins print, with [WordPress](#wordpress) |
| No text options or custom categories | Change a consent banner text with [Banner text](#banner-text), and use the closest of the 4 categories |
| No remembered menu language | Set `language` on each page with [Languages](#languages) |
| One Cookie Consent per page: a second `run()` call keeps the first instance, and its options are ignored | Call `run()` once per page |
| No option removes the credits line "Cookie Consent by TermsFeed" | Change its color or size with [Colors and custom CSS](#colors-and-custom-css) |

## Troubleshooting

Find your symptom below, then check the causes of its section in order. These fixes are for Free Cookie Consent 4.2.0, so first check that the `cookie-consent.js` address in your page source carries `4.2.0`.

| What you see | Section |
| --- | --- |
| No consent banner on your site | [The banner does not appear](#the-banner-does-not-appear) |
| No consent banner for some visitors, or under a Content Security Policy | [Ad blockers and CSP hide the banner](#ad-blockers-and-csp-hide-the-banner) |
| A consent banner over a button, behind a widget, or pushing the page down | [The banner covers content or shifts the layout](#the-banner-covers-content-or-shifts-the-layout) |
| The consent banner returns after the visitor answered | [The banner reappears on every page](#the-banner-reappears-on-every-page) |
| A new consent banner on each subdomain | [The banner reappears on a subdomain](#the-banner-reappears-on-a-subdomain) |
| Your own code never runs, or runs 2 times | [Callbacks do not fire or fire twice](#callbacks-do-not-fire-or-fire-twice) |
| Denied signals in Google Tag Assistant after a click on "I agree" | [Google Consent Mode stays denied](#google-consent-mode-stays-denied) |
| Broken accents or symbols, or text in an unexpected language | [Accents and special characters look garbled](#accents-and-special-characters-look-garbled) |
| A cookie settings link that does nothing | [The preferences center does not open](#the-preferences-center-does-not-open) |
| A tracker request in the Network tab before the visitor answers | [Scripts run before consent](#scripts-run-before-consent) |
| A second consent banner from your platform or a plugin | [2 cookie banners appear](#2-cookie-banners-appear) |

**Set up the checks.** Run each check in a test window: close every private window, then open a new one and open DevTools (F12), so an earlier answer does not hide the consent banner. Look for an ad blocker in your normal window, because a private window does not run extensions by default. Add `"debug": true` to the object you pass to `cookieconsent.run()`, so the Console tab prints the Cookie Consent lines. Most of them start with a timestamp, and most yellow warnings name the option or the tagged script at fault. The checks assume express consent with `page_load_consent_levels` left out or at `["strictly-necessary"]`. After each fix, publish it and clear any page cache before you test again.

- **Network tab.** Filtered on `termsfeed`, the loader `cookie-consent.js` and the script `cookie-consent-code.js` both return status 200.
- **Application tab.** Under Cookies, `cookie_consent_level` exists from the first page load and holds the choice for each of the 4 categories. `cookie_consent_user_accepted` reads `true` once the visitor answered, and `cookie_consent_user_consent_token` follows the answer (implied mode writes it on page load). Decode the values with [Read the consent state](#read-the-consent-state).

##### What to collect before asking for help

Collect these details in the window that shows the problem, with `"debug": true` still on.

- The address of a page with the problem.
- The complete Cookie Consent block from the page source (Ctrl+U).
- Every Cookie Consent line and red error in the Console tab.
- The status of each request with the Network filter `termsfeed`.
- The values of the 3 Cookie Consent cookies before and after you answer.
- The browser, its version, and any ad blocker or privacy extension.

Remove `"debug": true` once the problem is solved, because it prints the debug lines in the console of every visitor. Find where to send the details in [FAQ and support](#faq-and-support).

### The banner does not appear

**The consent banner most often stays hidden because your own browser already answered it.** Cookie Consent hides the consent banner for 365 days by default after an answer. While Cookie Consent does not start, it releases no tagged script.

| Cause | How to check | Fix |
| --- | --- | --- |
| You already answered | `cookie_consent_user_accepted` reads `true` in the Application tab (`cookie_consent_level` alone does not hide the consent banner) | Delete the 3 cookies whose names start with `cookie_consent_`, or use the test window |
| Wrong script address | The loader returns an error status, such as 404 or 502 | Copy `https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js` exactly |
| Page opened from your disk | The address bar starts with `file://`, so the address the generator writes without `https:` points to a file on your computer | Add `https:` to the address, or test on a web server |
| Ad blocker | The request shows `net::ERR_BLOCKED_BY_CLIENT` | Read [Ad blockers and CSP hide the banner](#ad-blockers-and-csp-hide-the-banner) |
| Content Security Policy | The Console tab names the loader or the script with `violates the following Content Security Policy directive` | Allow `https://www.termsfeed.com` with the [Minimum Content Security Policy](#minimum-content-security-policy) |
| Syntax error in the configuration | A red `Uncaught SyntaxError`, such as `Unexpected string`, points to the inline script: a missing comma, quote, or brace, or curly quotes (“ ”) from a word processor. An unknown option does not cause it | Correct the punctuation, or create the code again in the TermsFeed generator and paste it as plain text |
| Code on one page only | The source (Ctrl+U) of a page without the consent banner holds no `cookie-consent.js` | Move the block to the site-wide slot of your platform, before `</body>`, with [Install](#install) |
| A cache serves an old copy | The block shows only with `?nocache=1` added to the address. A cache that ignores query strings serves the old copy both times | Clear your plugin and host caches, and purge your CDN, such as Cloudflare |
| A page speed plugin delays scripts | The consent banner appears only after you move the mouse, scroll, touch the screen, or press a key | Exclude the 2 Cookie Consent script tags from the delay, as [WordPress](#wordpress) shows |
| Another global named `cookieconsent` | `Uncaught SyntaxError: Identifier 'cookieconsent' has already been declared`, from a global `let`, `const`, or `class` | Rename the variable in your code |
| 2 copies of Cookie Consent | The source holds `cookie-consent.js` more than once, such as the AutoTerms kit copy with the id `wpautoterms_js_cookie_consent-js` | Keep one block with [2 cookie banners appear](#2-cookie-banners-appear) |

**The consent banner shows without its styles.** Plain text with unstyled buttons means a Content Security Policy without `'unsafe-inline'` for styles blocked the `<style>` element Cookie Consent adds to `<head>`. Cookie Consent copies the nonce of the script tag that loaded it onto that element, so put your nonce on the loader script tag with [Content Security Policy](#content-security-policy).

**Still nothing.** A page that prints no Cookie Consent line with `"debug": true` never ran `run()`. Gather the details of [What to collect before asking for help](#what-to-collect-before-asking-for-help).

**Confirm the fix.** Both files return 200, the consent banner shows "I agree" ("OK" in implied mode) and "Change my preferences", and the Console tab prints `Notice Banner shown afterbegin` (or `beforeend`) with no red error.

### Ad blockers and CSP hide the banner

**A Content Security Policy (CSP) on your site, an ad blocker, a DNS blocklist, or a browser feature that answers consent banners hides the consent banner.** You fix the policy on your site, and a self-hosted copy avoids a DNS blocklist. The ad blocker and the browser feature are choices of the visitor. Check in the normal window that does not show the consent banner, after you delete the 3 `cookie_consent_` cookies.

| Cause | How to check | Fix |
| --- | --- | --- |
| Your Content Security Policy blocks the script, for every visitor | The Console tab names `cookie-consent.js` or `cookie-consent-code.js` with `violates the following Content Security Policy directive` and the directive, such as `script-src 'self'` | Add `https://www.termsfeed.com` to `script-src`. Under a nonce-based policy, put your nonce on the loader script tag, the inline `run()` script, and every tagged script, as the [Minimum Content Security Policy](#minimum-content-security-policy) shows |
| An ad blocker or a consent banner blocker, such as the "EasyList – Cookie Notices" list in uBlock Origin or the EasyList Cookie list [Brave applies by default](https://brave.com/privacy-updates/21-blocking-cookie-notices/) | A blocked request shows `net::ERR_BLOCKED_BY_CLIENT`. A hidden consent banner loads, but `div#termsfeed-com---nb` carries `display: none` from a filter style | Turn the extension or Brave Shields off for your site, and confirm that the consent banner returns |
| A DNS blocklist on the network (Pi-hole, a company network, a DNS filtering service) stops `www.termsfeed.com` from resolving | `net::ERR_NAME_NOT_RESOLVED` on the loader with every extension off, and the page works on mobile data | A copy on your own domain avoids the blocklist, but misses the updates and bug fixes TermsFeed ships. Weigh that before you follow [Self-host](#self-host) |
| A browser feature answers for the visitor, such as Cookie Pop-Up Protection in the DuckDuckGo browser apps | After you delete the 3 cookies and reload, the consent banner never shows, yet `cookie_consent_user_accepted=true` returns with every optional category `false` | Nothing on your site. DuckDuckGo clicks "I decline", or saves every switch off, per its [TermsFeed rule](https://github.com/duckduckgo/autoconsent/blob/main/rules/autoconsent/termsfeed.json), and Cookie Consent treats this as a normal refusal |

**Blocked files hold every tagged script.** A blocked Cookie Consent releases no tagged script, `strictly-necessary` ones included. Leave scripts your site needs to work, such as a cart or a login, untagged, and expect no data from tagged analytics tools for those visitors. Keep the "Update cookies preferences" link on every page, so a visitor whose filter hides only the consent banner element answers there.

**Confirm the fix.** Close every private window, then open a new one with extensions off. Both files return 200, no Console line contains `violates the following Content Security Policy directive`, and the consent banner shows with its styles.

### The banner covers content or shifts the layout

**Switch from the `headline` layout to `simple` to stop the page shifting, or adjust the layout with CSS where it covers a button.** The `notice_banner_type` option picks `headline` (the default), `simple`, `interstitial`, or `standalone`, and the class `termsfeed-com---nb-<layout>` on `div#termsfeed-com---nb` shows which one runs. `interstitial` and `standalone` cover the whole page on purpose, so they never shift the layout. Compare them in [Banner layouts](#banner-layouts).

| Problem | Cause | Fix |
| --- | --- | --- |
| The headline bar pushes the page down | `headline` arrives in the page flow as the first element of `<body>` after the page loads, which counts toward Cumulative Layout Shift (CLS) | Set `"notice_banner_type": "simple"`, a fixed box in the bottom right corner. To keep the bar, set `"notice_banner_append": "beforeend"`, which places it after your footer |
| The simple box covers a button on mobile | `simple` takes up to 50% of the screen width, and up to 80% on screens 600 pixels wide or less | Add the rule below to your stylesheet. Check with the DevTools device toolbar (Ctrl+Shift+M) |
| Every layout becomes a small panel | On screens 320 pixels wide or less, or 480 pixels high or less (a phone held sideways), every layout becomes a scrolling panel 200 pixels high at the bottom | Keep the panel, and set no height in your CSS that cuts off its buttons |
| The consent banner sits behind a widget | Chrome caps the `z-index` of Cookie Consent at 2147483647, and the later of 2 elements with that value wins. A chat widget or sticky header added after the consent banner (the default `"notice_banner_append": "afterbegin"`) covers it | Lower the `z-index` of the widget, such as `#chat-widget { z-index: 2147483000 !important; }` |
| Site styles change the dialogs | Site rules with `!important` or a more specific selector reach inside, such as `button { width: 100% !important; }` | Scope your rule, or restore the value with a selector that starts with `#termsfeed-com---nb` or `#termsfeed-com---preferences-center`, adding `!important` against an `!important` rule |

This rule makes the simple box full width and shorter on phones, and its id selector takes precedence over the built-in rule. Find every id and class in the [DOM and CSS reference](#dom-and-css-reference).

```css
@media (max-width: 600px) {
  #termsfeed-com---nb.termsfeed-com---nb-simple {
    left: 0;
    max-width: 100%;
  }
  #termsfeed-com---nb .cc-nb-main-container {
    padding: 1rem;
  }
}
```

**Confirm the fix.** With the device toolbar at a desktop size, a phone in portrait, and a phone in landscape, every button of the consent banner is visible and clickable.

### The banner reappears on every page

**The consent banner returns on the next page when no consent cookie from an answer reaches that page.** Cookie Consent hides the consent banner while `cookie_consent_user_accepted` holds `true`. Answer the consent banner in the test window and look for the 3 `cookie_consent_` cookies in the Application tab.

| Cause | How to check | Fix |
| --- | --- | --- |
| Demo mode is on | The configuration holds `"demo": true` or `"true"`, no cookie appears after an answer, and no `Saved cookie with user consent level` line prints | Remove `demo` or set it to `false` |
| `"cookie_secure": true` on a page without HTTPS | The address bar shows `http://` and no cookie appears, because browsers reject a `Secure` cookie there except on `localhost` ([MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#secure)) | Serve the site over HTTPS, or remove `cookie_secure` from pages still on `http://` |
| `cookie_domain` names a domain the page does not belong to | No cookie appears. `shop.example.com` accepts `"example.com"` and rejects `"example.org"`, `"www.example.com"`, or a staging domain. Visitors who answered before the change keep their old cookies until they expire | Set the page hostname or a parent domain, or remove the option, with [Subdomains](#subdomains) |
| The visitor moves between `example.com` and `www.example.com` | The hostname in the address bar changes as you click through | Redirect every visitor to one hostname with a 301, or set `"cookie_domain": "example.com"` on both |
| The browser or an extension clears cookies | In a normal window, the cookies are gone after a browser restart (a private window keeps cookies only until every private window is closed). Cookie Consent uses no `localStorage` | Nothing on your site. Test in a browser profile without cleaners |
| Safari caps cookies written by JavaScript at 7 days ([Intelligent Tracking Prevention 2.1](https://webkit.org/blog/8613/intelligent-tracking-prevention-2-1/)) | Web Inspector shows an expiry at most 7 days ahead | None: no option, `cookie_duration` included, lengthens it |
| `cookie_consent_level` is lost while `cookie_consent_user_accepted` is `true` | Debug prints `The consent levels cookie is missing or invalid, the Notice Banner is shown again` | Exclude the 3 Cookie Consent cookies from your cleanup code, server rewrites, and extensions |

**The consent banner returns after a year.** Consent lasts 365 days by default, counted from the last answer, and `cookie_duration` sets the lifetime in whole days. Browsing does not extend it, and a change to an option other than `demo` asks no one again. Read the details in [How long consent is stored](#how-long-consent-is-stored).

**Confirm the fix.** After "I agree" ("OK" in implied mode), `cookie_consent_user_accepted` reads `true`, `cookie_consent_level` expires 365 days ahead or after your `cookie_duration` (at most 7 days in Safari), and a second page shows no consent banner.

### The banner reappears on a subdomain

**The consent banner asks again on a subdomain when the consent cookies do not cover it.** Cookie Consent writes its 3 cookies for the page hostname alone unless `cookie_domain` names a parent domain. Answer on one subdomain in the test window and read the Domain column of the 3 `cookie_consent_` cookies.

| Cause | How to check | Fix |
| --- | --- | --- |
| `cookie_domain` is not set | The Domain column shows the full hostname, such as `www.example.com`, without a leading dot | Add `"cookie_domain": "example.com"` on every subdomain, so the column shows `.example.com` ([Subdomains](#subdomains)) |
| One subdomain uses another `cookie_domain`, or none, and its answers remove the shared cookies | The Console tab prints `[Cookie Consent] cookie_consent_level is set more than once, probably by subdomains with different cookie_domain settings; use the same cookie_domain on every subdomain`, with or without debug | Set the same `cookie_domain` on every subdomain, the blog, the shop, and the help center included |
| The domains are separate, such as `example.com` and `example.de` | The domain names or endings differ. Browsers never share a cookie between them | Set `cookie_domain` on each domain for its own subdomains ([What Cookie Consent does not do](#what-cookie-consent-does-not-do)) |
| An old host-only cookie predates `cookie_domain` | The Application tab shows 2 cookies of the same name, one per domain, and the Console prints the warning above | Nothing removes the old copy sooner: the browser lists it first and Cookie Consent reads it, until the visitor saves again from the Preferences Center or it expires. Delete it in your own browser before you test |

**Confirm the fix.** After "I agree" on the first subdomain, the Domain column shows `.example.com`, the second subdomain shows no consent banner in the same window, and no `[Cookie Consent]` warning prints.

### Callbacks do not fire or fire twice

**A callback seems not to run when Cookie Consent does not find the function, calls it at another moment than you expect, or the function throws.** With `"debug": true` and `callbacks` set, the Console tab prints `Calling Customer Callback: <name>` for each of the 7 callback events. It prints the line even when Cookie Consent finds no function to call.

| Cause | How to check | Fix |
| --- | --- | --- |
| The key is misspelled, such as `user_consent_save` or `userConsentSaved`, or the name given as a string is not on `window` (a `let`, `const`, `class`, or module function) | `Calling Customer Callback` prints, but your function logs nothing. Cookie Consent shows no error | Copy each key from [Callbacks and DOM events](#callbacks-and-dom-events), and pass the function itself: `"user_consent_saved": function (details, reason) { ... }` |
| The callback throws, so the lines after the error never run | A red error, after `Error in Customer Callback <name>: <error>` with debug, such as `ReferenceError: gtag is not defined` | Fix that line, such as defining `gtag` in `<head>` before the Cookie Consent block |
| A second `cookieconsent.run()` is ignored, its callbacks included, such as one per route in a single-page app | Debug prints `run() was already called on this page, the existing Cookie Consent is kept` | Put every callback in one `run()`. Code that loads later listens to a DOM event, such as `document.addEventListener('cc_userConsentSaved', (e) => { ... })` with `e.details` and `e.reason`. Read [Single-page applications](#single-page-applications) |
| A page reload cancels the requests, with `page_refresh_confirmation_buttons` on | With Preserve log on, the Network tab shows your request as (canceled) | Send it with `navigator.sendBeacon()` or `fetch()` with `keepalive: true`, or reconsider [Reload after consent](#reload-after-consent) |
| The callback does not run for that event | No `Calling Customer Callback` line prints at that moment | Pick the callback from the table below, or set the option it needs |

| Callback | When it runs |
| --- | --- |
| `scripts_specific_loaded` | For each released category with tagged scripts, and for the others only with `"callbacks_force": true` |
| `user_consent_saved` | On every answer and on page loads before an answer, and after an answer only with `"user_consent_saved_on_page_load": true` |
| `change_my_preferences_button_clicked` | Only for the consent banner button, not for the selector link or `openPreferencesCenter()` |
| `notice_banner_loaded` | Only when the consent banner appears, so not for a visitor who answered, except in demo mode |
| `scripts_all_loaded` | Only when every category in use is accepted |
| `i_decline_button_clicked` | Only on "I decline", which implied mode and `notice_banner_reject_button_hide` do not show |

The "Save my preferences" button has no callback of its own, and `user_consent_saved` reports its answer. The close button of the Preferences Center runs no callback. With a reload after consent, `user_consent_saved` and `i_decline_button_clicked` run before the reload starts, `i_agree_button_clicked` right after it starts, and `scripts_specific_loaded` and `scripts_all_loaded` on the reloaded page. Read when each option matters in [Re-apply the saved choice on every page](#re-apply-the-saved-choice-on-every-page).

**Callbacks that seem to fire twice.** `user_consent_saved` runs 2 times on the page where a new visitor answers: with `reason` `'page_load'` on load, then `'choice'` on the click. Act on `'choice'` alone for anything that records an answer, but send a Google Consent Mode update on every call. A `cc_userConsentSaved` listener beside the callback runs your code 2 times per save, so keep one of them.

**Confirm the fix.** With `"user_consent_saved_on_page_load": true` and a `console.log` in your callback, the Console tab shows one `page_load` line on load, one `choice` line after "I agree", and one `page_load` line on a second page.

### Google Consent Mode stays denied

**Google Consent Mode v2 stays denied when your callback never sends the update, sends it too late, or sends the wrong signal names.** Cookie Consent sends no Consent Mode signal of its own: your defaults and your `user_consent_saved` callback send them, as [Google Consent Mode v2](#google-consent-mode-v2) sets up.

Check in Google Tag Assistant. Delete the 3 `cookie_consent_` cookies in the window you start it from, and connect your page at `tagassistant.google.com`. Click "I agree" in the site tab it opens, and select the latest Consent event. The Consent tab of your Google tag shows the On-page Default and On-page Update columns.

| Cause | How to check | Fix |
| --- | --- | --- |
| `user_consent_saved_on_page_load` is missing, so later pages keep the default (Google does not carry an update to the next page) | The update is granted on the answer page only. With debug, later pages print no `cc_userConsentSaved triggered` line | Add `"user_consent_saved_on_page_load": true` next to `callbacks` ([Re-apply the saved choice on every page](#re-apply-the-saved-choice-on-every-page)) |
| The default runs after the Google tag | The first Consent event follows the first tag event, or On-page Default is empty | Make the default the first script in `<head>`, after only the charset meta, above the Google tag, the Google Tag Manager container, and the Cookie Consent block ([Step 1](#step-1-set-every-consent-signal-to-denied-before-any-google-tag)) |
| A signal name is misspelled, such as `analytic_storage` or `ad_user_date`, or a value is `true` or `false` | The API Call section of the update event | Spell `ad_storage`, `ad_user_data`, `ad_personalization`, `analytics_storage`, `functionality_storage`, and `personalization_storage` exactly, with the strings `'granted'` and `'denied'` |
| A category maps to the wrong signal | In the Preferences Center, set only the "Tracking cookies" tab to Active and save. Tag Assistant shows `analytics_storage` granted and the 3 ad signals denied | Map `tracking` to `analytics_storage`, `targeting` to the 3 `ad_` signals, and `functionality` to `functionality_storage` and `personalization_storage`, with the callback of [Category mapping](#category-mapping) |
| The update is sent from `scripts_specific_loaded`, which runs after the tagged scripts of a category, and without `callbacks_force` only for categories with one | Tag Assistant shows a page view before the update Consent event | Move the `gtag('consent', 'update', ...)` call into `user_consent_saved`, which runs before Cookie Consent releases any tagged script |
| The callback name points to a `let` or `const` function, not on `window` | `Calling Customer Callback: user_consent_saved` prints, but no update follows | Declare it with `function` in a classic script, or write it inside `callbacks` |

**Google Analytics shows fewer sessions.** Google Analytics 4 stores no cookies for visitors who decline or never answer. An untagged Google tag with denied defaults sends cookieless pings for them. Google Analytics 4 models the missing visitors from those pings only once the property meets [the behavioral modeling thresholds](https://support.google.com/analytics/answer/11161109). One threshold is 1,000 events a day with `analytics_storage` denied, for at least 7 days. Choose between advanced consent mode (untagged Google tag) and basic consent mode (`tracking` tag) in [Google Consent Mode v2](#google-consent-mode-v2).

**Confirm the fix.** Tag Assistant shows On-page Default denied and On-page Update granted for `analytics_storage` on the answer page and a second page. With the Network filter `collect`, requests to `google-analytics.com/g/collect` carry `gcs=G111`, or `gcs=G101` when `targeting` is not in use.

### Accents and special characters look garbled

**Garbled text such as "PrÃ©fÃ©rences" for "Préférences" means the browser read UTF-8 text with another encoding.** Cookie Consent holds its 36 translations as UTF-8 inside its script. The browser decodes the script with the charset of the `Content-Type` header, then the `charset` attribute of the script tag, then the page encoding. Your inline configuration, `website_name` included, follows the page encoding.

| Cause | How to check | Fix |
| --- | --- | --- |
| The page declares no encoding | `document.characterSet` in the Console tab returns a value other than `"UTF-8"`, such as `"windows-1252"` | Add `<meta charset="utf-8">` as the first element in `<head>`, set UTF-8 on the server, and save your templates as UTF-8 |
| A self-hosted or combined copy lost `charset="UTF-8"` (the hosted files come with `charset=utf-8`) | The `Content-Type` response header of your copy has no charset, and its script tag lacks the attribute | Add `charset="UTF-8"` to the tag and keep `<meta charset="utf-8">` ([Self-host](#self-host)) |
| A server, proxy, or CDN sends the script with another charset, such as `charset=iso-8859-1` | Filter the Network tab on `cookie-consent` and read `Content-Type` under Response Headers | Set UTF-8 for JavaScript, such as [`AddCharset UTF-8 .js`](https://httpd.apache.org/docs/2.4/mod/mod_mime.html#addcharset) on Apache or [`charset utf-8;`](https://nginx.org/en/docs/http/ngx_http_charset_module.html#charset) on nginx (add `text/javascript` to `charset_types` where `.js` files use that type), then clear the CDN cache |

**Text in an unexpected language.** Cookie Consent shows the language of the `language` option, or without the option a language from the browser settings, then English. An unsupported value gives English, such as `"ca"` (Catalan is `ca_es`), `"nb"` (Norwegian is `no`), or `"zh"` (Traditional Chinese is `zh_tw`). Debug prints `[i18n] Language set from the language option as: <code>` or `[i18n] Language set from the browser as: <code>`. Set `language` on each page with a code from [Languages](#languages).

**Entities show as typed.** Cookie Consent shows `website_name` as plain text, so `Caf&eacute;` appears exactly as typed. Write the characters themselves on a UTF-8 page.

**Confirm the fix.** `document.characterSet` returns `"UTF-8"`, and "German" and "Greek" in the Preferences Center language menu show their letters correctly in both dialogs.

### The preferences center does not open

**A link opens the Preferences Center when it matches `open_preferences_center_selector`, or when your code calls `cookieconsent.openPreferencesCenter()` after Cookie Consent has started.** The default selector is `#open_preferences_center`, the id of the "Update cookies preferences" link the generator writes. With `"debug": true`, a working setup prints `Listening to clicks on: #open_preferences_center` (or your selector) on page load, and `Preferences Center shown` on each click.

| Cause | How to check | Fix |
| --- | --- | --- |
| The element does not match the selector | Its id or class differs from the `Listening to clicks on:` line, such as `open_preference_center` | Correct the id to `open_preferences_center`. For a menu item whose editor has no id field, add the class `open-cookie-preferences` and set `"open_preferences_center_selector": "#open_preferences_center, .open-cookie-preferences"` ([Preferences center link](#preferences-center-link)) |
| The selector is invalid, such as a stray quote or `]`, or a class starting with a digit | Debug prints `Invalid open_preferences_center_selector, no element will open the Preferences Center:` and the selector | Write a valid selector, with single quotes inside the option value, such as `a[href='#cookie-settings']` |
| Your code calls `openPreferencesCenter()` before Cookie Consent starts, which happens after `DOMContentLoaded` and after its file loads | `Uncaught TypeError: cookieconsent.openPreferencesCenter is not a function` | Call it from a click handler, never on page load |
| A script stops the click first: a capture listener on `window`, or an earlier one on `document` with `stopImmediatePropagation()` | The Event Listeners panel of the link shows such a `click` listener whose source is not Cookie Consent | Let clicks on the link through, or remove that script |
| Cookie Consent does not run on that page, such as a checkout from a separate template | The page source holds no `cookie-consent.js` | Add the block to that template ([The banner does not appear](#the-banner-does-not-appear)) |

A click on a matched link before Cookie Consent starts opens nothing, and an `href="#"` link then jumps to the top of the page.

**Unexpected switches.** The switches show the categories that run on page load until the visitor answers, then the saved answer. The close button and Escape discard unsaved toggles, and only "Save my preferences" stores them.

**Confirm the fix.** After you answer the consent banner, a click on "Update cookies preferences" opens the "Cookies Preferences Center" without a jump, and the Console tab prints `Preferences Center shown`.

### Scripts run before consent

**A script sends requests before the visitor answers when it keeps its own `type`, exists a second time without a tag, or reaches the page outside your markup.** Cookie Consent holds only `<script type="text/plain" data-cookie-consent="...">` elements, and every other script runs as the browser loads it. By design, the categories of `page_load_consent_levels`, implied consent, and an untagged Google tag under Google Consent Mode run before the answer. So does untagged Meta Pixel, TikTok Pixel, Microsoft Clarity, or HubSpot code that takes a consent command.

Find the early request first. In the test window, filter the Network tab on the host the tool loads from or sends to, such as `google-analytics.com`, `facebook.com/tr`, or `clarity.ms`, and load the page without clicking.

| Cause | How to check | Fix |
| --- | --- | --- |
| A script tag of the snippet keeps its own `type`, such as the external `gtag.js` tag beside the inline configuration | Search the page source (Ctrl+U) for the tool ID, such as the Google Analytics 4 measurement ID, and read every script tag of that snippet | Give each script tag `type="text/plain"` and `data-cookie-consent` ([Tag your scripts](#tag-your-scripts)) |
| The category is misspelled, capitalized, or missing | Debug prints `Invalid cookie-consent tag level for JavaScript script: Tracking`. A missing attribute prints nothing | Use `strictly-necessary`, `functionality`, `tracking`, or `targeting`, in lower case |
| The category is not in use | Debug prints `JavaScript script of the category "tracking" never runs: the category is not in notice_banner_purposes_levels` | Add the category to `notice_banner_purposes_levels` |
| A second, untagged copy runs beside the tagged one | A second snippet with the tool ID lacks `type="text/plain"`. One Google tag holds its ID 2 times, so count snippets | Keep one tagged copy |
| Your platform adds the script, such as the Google & YouTube app in Shopify, the Google Analytics field in Squarespace, or Site Kit in WordPress | On Squarespace and WordPress, the script is in the page source but not in your code. Shopify pixels run in a sandbox, listed under **Settings** > **Customer events** | Remove the tool from the setting and paste it yourself, tagged ([Install](#install)). On Shopify, select every region in **Customer privacy** and set a custom pixel's **Permission** to **Required** ([Shopify](#shopify)). On Wix, keep the tools in Marketing Integrations with the Wix consent banner on ([Wix](#wix)) |
| A tag manager loads the script | A request for `gtm.js` appears before you answer | Tag the container snippet, with the tags of one category in each container: categories are independent switches, so a container tagged `targeting` runs its `tracking` tags for a visitor who accepts only `targeting` |
| `page_load_consent_levels` or implied consent runs the category | Debug prints `consentExpress loadInitialCookiesForNewUser: ... tracking (true) ...`, or `consentImplied` | For `consentExpress`, remove the category from `page_load_consent_levels`. For `consentImplied`, set `"consent_type": "express"` and `"page_load_consent_levels": ["strictly-necessary"]` ([Express and implied consent](#express-and-implied-consent)) |
| Google Consent Mode sends cookieless pings on purpose | Requests to `google-analytics.com/g/collect` carry [`gcs=G100`](https://developers.google.com/tag-platform/security/concepts/consent-mode), and no `_ga` cookie exists | Nothing, or tag the Google tag with `tracking` (basic consent mode) and keep `"user_consent_saved_on_page_load": true` ([Google Consent Mode v2](#google-consent-mode-v2)) |

**A tracking cookie exists although no tracking script ran.** It usually comes from an earlier visit, because Cookie Consent removes only its own cookies, none that another script set. A later refusal leaves the cookies of a tool in place. Remove vendor cookies on withdrawal with the callback pattern of [How long consent is stored](#how-long-consent-is-stored).

**Confirm the fix.** In express mode with the default `page_load_consent_levels`, filter on your tool, such as `connect.facebook.net` for a tagged Meta Pixel. No request appears before you answer, apart from `gcs=G100` requests of a Google tag under Consent Mode. The first request follows "I agree", on the reloaded page when `page_refresh_confirmation_buttons` is on, and Google requests then carry `gcs=G111`, or `gcs=G101` without `targeting` in use. Close every private window, open a new one, load the page, and click "I decline": no request appears beyond `gcs=G100`.

### 2 cookie banners appear

**A second consent banner usually comes from your platform, a plugin, or an app, because a second 4.2.0 copy of Cookie Consent does nothing.** 2 consent banners ask 2 times and store 2 answers that sometimes disagree. Keep one, except where Wix or BigCommerce keeps its own as the table says.

The Cookie Consent banner is the element with the id `termsfeed-com---nb`, with "We use cookies", "I agree", "I decline", and "Change my preferences" in English. Note an id or class of the other consent banner, to search for it afterward.

| Source | Fix |
| --- | --- |
| Shopify | Open "Settings" > "Customer privacy" > "Cookie banner", click the horizontal menu icon, select "Remove cookie banner", and click "Remove" ([Shopify help](https://help.shopify.com/manual/privacy-and-security/privacy/customer-privacy-settings/privacy-settings)). Select every region, so Shopify tools still wait for consent, and forward the Cookie Consent answer to the Customer Privacy API: grants from `scripts_specific_loaded` with `"callbacks_force": true`, refusals from `user_consent_saved` ([Shopify](#shopify)) |
| Squarespace | In the cookies panel of the site settings ("Cookies & visitor data" or "Cookies and data privacy", per the [Squarespace cookies article](https://support.squarespace.com/hc/en-us/articles/360001264507)), switch off "Cookie Banner" and select "Restrict" next to "Non-essential Cookies" ([Squarespace](#squarespace)) |
| Wix | With Wix Analytics or Marketing Integrations, keep the Wix consent banner on, so visitors answer one for Wix tools and one for your Custom Code. Otherwise turn off "Show banner" under "Privacy & Cookies" ([Wix help](https://support.wix.com/en/article/displaying-a-cookie-banner-on-your-site); [Wix](#wix)) |
| A WordPress consent plugin | Deactivate every consent plugin that does not load Cookie Consent. The Cookie Consent kit of TermsFeed AutoTerms loads a second copy beside your block, which still shows one consent banner, so use the kit or the block ([WordPress](#wordpress)) |
| HubSpot | Set `window.disableHubSpotCookieBanner = true` near the top of `<head>`, before HubSpot loads ([HubSpot API](https://developers.hubspot.com/docs/api-reference/latest/account/settings/consent-banner/consent-banner-api)), then forward the answer with [HubSpot](#hubspot) |
| Blogger | Add a script with `cookieChoices = {};` to the theme `<head>` ([Blogger help](https://support.google.com/blogger/answer/6253244)) |
| BigCommerce | With the trackers you need in its integrations, keep the BigCommerce consent banner and remove Cookie Consent, because its Google Analytics 4 integration sends Consent Mode signals from it. Otherwise clear "Cookie consent tracking" under "Your Customers' Privacy" ([Google help](https://support.google.com/tagmanager/answer/14564088)) |
| Other platforms | Turn off the consent banner in the cookie, privacy, or consent setting, and look up the tracking to handle in [Other platforms](#other-platforms) |
| 2 copies of Cookie Consent | The source holds `cookie-consent.js` more than once. The first 4.2.0 copy runs with its options and the second block is ignored, but a self-hosted 4.1.0 or older copy added after it takes over the `cookieconsent` global ([Versions and upgrades](#versions-and-upgrades)). Keep the block with your options and remove the other |

**Confirm the fix.** On your home page, a product page, and a blog post, the Network filter `cookie-consent` shows `cookie-consent.js` once and one consent banner shows. An Elements search (Ctrl+F) for the selector you noted matches nothing. A test window outside the Shopify regions you select shows no Shopify consent banner, so confirm in the admin that no "Cookie banner" is set up.

## FAQ and support

**Does Cookie Consent make my site GDPR compliant?** No, Cookie Consent alone does not make a site compliant with the General Data Protection Regulation (GDPR). It holds only the scripts you tag and keeps no consent log, and you choose each category and write the Privacy Policy it links to. Check which rules apply with [Cookie banner laws in the EU, UK, and US](#cookie-banner-laws-in-the-eu-uk-and-us).

**Does Cookie Consent work on Shopify, WordPress, Wix, Squarespace, and Webflow?** Yes, Cookie Consent works on any platform that lets you add code to every page, with no plugin or app. The TermsFeed AutoTerms WordPress plugin loads the same script through its Cookie Consent kit. Find your platform in [Install](#install).

**Does Cookie Consent show the consent banner only to visitors from the EU?** No, Cookie Consent shows the same consent banner to every visitor, wherever the visitor is, and reads no location or IP address. Express consent holds optional tagged scripts by default for every visitor.

**How do I use Google Consent Mode v2 with Cookie Consent?** Set every signal to denied in the first script in `<head>`, after only the charset meta, load the Google tag untagged, and update the signals from `user_consent_saved` with `user_consent_saved_on_page_load: true`. Follow [Google Consent Mode v2](#google-consent-mode-v2).

**How do I block YouTube videos until consent?** Use a placeholder that a script tagged `functionality` replaces with the player after consent, because an `<iframe>` loads at once. Build it with [YouTube](#youtube) or [Embeds and iframes](#embeds-and-iframes).

**How long does Cookie Consent store the answer?** Cookie Consent stores the answer for 365 days (12 months) by default, counted from the last write. Safari keeps it for 7 days, as it does every cookie written by JavaScript. Set whole days with `cookie_duration` ([How long consent is stored](#how-long-consent-is-stored)).

**Does rejecting in Cookie Consent delete cookies?** No, Cookie Consent does not delete cookies that other scripts set. Blocking prevents them before consent, and a Consent Mode `denied` from `user_consent_saved` applies at once. Delete your first-party cookies with the cleanup callback in [How long consent is stored](#how-long-consent-is-stored).

**How do I change the wording of the Cookie Consent banner?** Change it with a short script on your page, because no option changes the text and a modified copy misses the fixes TermsFeed ships. Copy it from [Banner text](#banner-text).

**Which language does the Cookie Consent banner show?** The Cookie Consent banner shows the language the `language` option sets, or, without it, the browser language, then English. An unsupported value gives English. Cookie Consent offers 36 languages ([Languages](#languages)).

**How does Cookie Consent affect page speed?** Cookie Consent adds 3 requests to `www.termsfeed.com` per page load: the loader, the script, and a ping with the page hostname. The script holds its styles and translations, so it loads no stylesheet, font, or image. The default headline layout pushes the page down, and the other 3 float above it ([Banner layouts](#banner-layouts)).

**Who writes the Cookie Consent code, and where does it load from?** The TermsFeed generator writes it, and `https://www.termsfeed.com/public/cookie-consent/4.2.0/cookie-consent.js` serves a small loader that loads `cookie-consent-code.js` from the same host ([How the loader works](#how-the-loader-works)).

**Does TermsFeed have video tutorials for Cookie Consent?** Yes, TermsFeed publishes 4 YouTube tutorials of 2 minutes or less. Where a video and this README differ, follow the README.

| Video | Length |
| --- | --- |
| ["How to add a Free Cookie Consent"](https://www.youtube.com/watch?v=URdhjJwjM_c) | 1 minute 5 seconds |
| ["How to block scripts before user consent with Free Cookie Consent"](https://www.youtube.com/watch?v=WfBdR_uuL9s) | 1 minute 12 seconds |
| ["How to add button to open Preferences Center in Cookie Consent notice banner"](https://www.youtube.com/watch?v=jHFpaTE41NM) | 1 minute 10 seconds |
| ["Cookie Consent with Google Consent Mode V2"](https://www.youtube.com/watch?v=0F31wdfDOlQ) | 2 minutes |

**Where do I get help with Cookie Consent?** Run the checks in [Troubleshooting](#troubleshooting) first, then write to the email support address on [the TermsFeed contact page](https://www.termsfeed.com/contact/). Send the address of a page with the problem, its Cookie Consent block, the Console lines with `debug: true` from a private window, and the browser and device. Leave passwords and the personal data of visitors out of the message.

## Credits link

The Credits Link must be kept in the HTML source code and inside the Preferences Center.

## Disclaimer

Legal information is not legal advice, [read the disclaimer](https://www.termsfeed.com/legal/disclaimer/).

The provided tool is informational purposes only and do not constitute legal advice.

The information provided here is not legal advice, does not constitute a lawyer referral service, and no attorney-client or confidential relationship is or will be formed by use of the tool.

## License

Shield: [![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg
