# SocialSpec

- Contributors: pfefferle
- Donate link: https://notiz.blog/donate/
- Tags: social, profile, blogroll, opml, indieweb
- Requires at least: 6.7
- Tested up to: 7.2
- Stable tag: 1.0.0
- Requires PHP: 8.1
- License: GPL-2.0-or-later
- License URI: https://www.gnu.org/licenses/gpl-2.0.html

Share who you are, how to reach you and what you follow with feed readers and social apps.

## Description

Your site probably has an About page already, maybe a contact page and a list of blogs you like to read. People can read these pages, but apps can not. This plugin publishes the same information in simple files that every feed reader and social app can understand. It follows [SocialSpec](https://socialspec.org/), an open set of three small formats.

A feed reader that knows SocialSpec can then show your site like a social profile: your posts, an "About" tab, a "Following" tab and a button to contact you.

### What gets published

* **About** at `/.well-known/about.md`: the text of your About page, as [Markdown](https://aboutspec.org/).
* **Contact** at `/.well-known/contact.vcf`: your name, website, short bio and picture, as a [contact card (vCard)](https://contactspec.org/).
* **Following** at `/.well-known/following.opml`: the blogs and podcasts you follow, as an [OPML list](https://followspec.org/).

The plugin uses what is already in WordPress. You do not have to write anything new.

### Setup

1. Install and activate the plugin.
2. Go to **Settings → SocialSpec**.
3. Choose who represents the site. Pick a user for a personal site, or keep "Nobody, use the site" for a magazine or a company.
4. Choose your About page, or keep "Automatic".
5. Save, then open the links at the bottom of the page to check the result.

### Where the About text comes from

The plugin looks for your About text in this order:

1. The page you chose in **Settings → SocialSpec**.
2. The page with the address `/about`. Many personal sites have one, it is one of the common [slash pages](https://slashpages.net/#about) like `/now` or `/uses`.
3. The "Biographical Info" of the user who represents the site, from their profile.

If none of these exists, there is no About file.

### Where the contact card comes from

If you chose a user in the settings, the card shows their display name, first and last name, website, "Biographical Info" and profile picture. Otherwise it shows the site title, tagline and site icon.

### Where the Following list comes from

WordPress has no list of blogs you follow, so other plugins add them. The [Blogroll & Podroll Block](https://wordpress.org/plugins/blockroll/) plugin is one of them, it adds the blogs and podcasts of your blogroll. **Settings → SocialSpec** shows which plugins currently do. If you still use the old WordPress Link Manager, links with an RSS address are included too. Without any of these, the list is empty.

Open the list in your browser and you see a readable page, with a "Subscribe" button for every feed. Feed readers ignore the script and read the list as before.

## Installation

### Install the plugin

1. In your WordPress admin, go to **Plugins → Add Plugin**.
2. Search for "SocialSpec".
3. Click **Install Now** and then **Activate**.

You can also do it by hand: download the ZIP file from WordPress.org, go to **Plugins → Add Plugin → Upload Plugin**, choose the file and activate the plugin.

### Set up your profile

1. Go to **Settings → SocialSpec**.
2. Under "Represented by", choose who represents the site. Pick a user for a personal site, or keep "Nobody, use the site" for a magazine or a company.
3. Under "About page", choose the page that tells who you are, or keep "Automatic". The plugin then uses the page with the address `/about`, if there is one.
4. Save the changes.

The About text and the contact card are published now. If you picked a user, the contact card shows their display name, first and last name, website, "Biographical Info" and profile picture, so it is a good idea to check these under **Users → Profile**.

### Add the blogs you follow

The Following list is empty until a plugin adds the blogs you follow. The [Blogroll & Podroll Block](https://wordpress.org/plugins/blockroll/) plugin does that:

1. Go to **Plugins → Add Plugin** again and search for "Blogroll & Podroll Block".
2. Click **Install Now** and then **Activate**. The plugin needs WordPress 6.8 or newer.
3. Create a new page, for example "Blogroll", or open a page you already have.
4. Add a block and search for "Blogroll".
5. Paste the address of a blog or a podcast you follow. The plugin looks up the name, the description, the icon and the feed for you. Do the same for every other site, or import the OPML export of your feed reader to add all of them in one go.
6. Publish the page.

You do not have to connect the two plugins. Every link of your blogroll that has a feed is now part of the Following list, and visitors can read the same list on your Blogroll page.

### Check the result

Go back to **Settings → SocialSpec**. The "Endpoints" section at the bottom links the three files, and next to the Following list it shows where the feeds come from. Open each link once:

* `/.well-known/about.md` has your About text.
* `/.well-known/contact.vcf` is your contact card. Most browsers download it.
* `/.well-known/following.opml` opens as a page with the blogs you follow.

If you see a "Not Found" page of your server instead, have a look at the Frequently Asked Questions.

## Frequently Asked Questions

### Is my email address published?

No. Neither the email address of a user nor the admin email of the site is published. A developer can add an address on purpose, see "For developers" below.

### My About page has a different address. What now?

Choose it in **Settings → SocialSpec**. The address does not matter then.

### Why is my Following list empty?

No plugin adds the blogs you follow yet. You can install the [Blogroll & Podroll Block](https://wordpress.org/plugins/blockroll/) plugin, for example. **Settings → SocialSpec** shows which plugins add feeds to the list.

### The links show a "Not Found" page of my server.

Your server does not pass addresses that start with `/.well-known/` to WordPress. Ask your host to pass them on. The plugin then works with every permalink setting.

### Does it work if WordPress lives in a subfolder?

Only partly. SocialSpec expects the files at the root of your domain, like `https://example.com/.well-known/about.md`. If your site is at `https://example.com/blog/`, the files are at `https://example.com/blog/.well-known/about.md`, and apps will probably not find them.

## For developers

All three files and the core feeds (RSS, RSS2, RDF, Atom) are sent with `Access-Control-Allow-Origin: *`, so apps can load them from the browser.

#### Add the feeds you follow

	add_filter( 'socialspec_following', function ( array $outlines ): array {
		$outlines[] = array(
			'type'    => 'rss',
			'text'    => 'Kottke',
			'htmlUrl' => 'https://kottke.org/',
			'xmlUrl'  => 'https://feeds.kottke.org/main',
		);

		return $outlines;
	} );

Each feed is an array of OPML outline attributes and needs an `xmlUrl`. Your plugin then shows up in **Settings → SocialSpec**.

#### Publish an email address

	add_filter( 'socialspec_vcard_properties', function ( array $properties, ?WP_User $user ): array {
		$properties[] = array( 'EMAIL;TYPE=INTERNET,PREF', 'hi@example.com' );

		return $properties;
	}, 10, 2 );

#### Disable an endpoint

For example, if your plugin serves `/.well-known/following.opml` itself:

	add_filter( 'socialspec_documents', function ( array $documents ): array {
		unset( $documents['following.opml'] );

		return $documents;
	} );

Add the filter before `init`, because the rewrite rule is built there. Flush the rewrite rules once afterwards, for example on activation of your plugin.

#### All filters and actions

* `socialspec_documents`: add, remove or replace documents (`Document` objects).
* `socialspec_following`: the followed feeds, as OPML outline attributes.
* `socialspec_following_opml_head` (action): print more elements into the `<head>` of the OPML, e.g. `<ownerName>`.
* `socialspec_following_opml_body` (action): print more outlines into the `<body>` of the OPML, e.g. nested ones.
* `socialspec_about_page`: the page published as `about.md`.
* `socialspec_about_md`: the Markdown document. It also gets the source (page or user) and the rendered HTML, for example to use another Markdown converter.
* `socialspec_vcard_properties`: the vCard properties and the user who represents the site.
* `socialspec_vcard`: the vCard document.

The settings are the options `socialspec_user` and `socialspec_about_page`. They are also available in the REST API.

## Changelog

Project and support maintained on github at [socialspec/wordpress-socialspec](https://github.com/socialspec/wordpress-socialspec).

### 1.0.0

The first release. It publishes the three [SocialSpec](https://socialspec.org/) files of your site:

* About at `/.well-known/about.md`, as described in [AboutSpec](https://aboutspec.org/): the text of the page you chose, of the page at `/about`, or the "Biographical Info" of the user who represents the site, as Markdown.
* Contact at `/.well-known/contact.vcf`, as described in [ContactSpec](https://contactspec.org/): a contact card with the name, website, short bio and picture of a user, or of the site. It has no email address.
* Following at `/.well-known/following.opml`, as described in [FollowSpec](https://followspec.org/): the feeds you follow, added by other plugins like [Blogroll & Podroll Block](https://wordpress.org/plugins/blockroll/), or taken from the old Link Manager.
* The Following list opens as a readable page in the browser, with a "Subscribe" button for every feed.
* A settings page under **Settings → SocialSpec** to choose who represents the site and which page is the About page. It links the three files, shows which plugins add feeds and has a help tab.
* The three files and the core feeds (RSS, RSS2, RDF, Atom) are sent with `Access-Control-Allow-Origin: *`, so apps can load them from the browser.
* For developers: filters and actions to add feeds, to change or replace the files and to disable one of them.
