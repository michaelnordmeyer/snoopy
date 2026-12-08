# Snoopy

Snoopy is a [bookmarklet](https://en.wikipedia.org/wiki/Bookmarklet) for snooping on web pages. It's intended for use on mobile browsers where you can't view-source to poke around under the hood of sites to see how they're built, but you might find it useful for your desktop browser too.

Using the bookmarklet will give you an overlay featuring information that Snoopy can 'sniff' out of the page, such as the doctype, what JS libraries are used in the page, what analytics, what font embedding technique is used, etc. It also gives you the ability to view the raw and/or generated source of the page. To use it, just select the bookmarklet when being on the page you want to inspect.

JavaScript has to be turned on for bookmarklets to function, and it only works on sites with have a [content security policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) which allows to load JavaScript and CSS from sources other than their own. At the time of writing, [example.com](https://example.com/) is a site for which it loads.

## Detection Capabilities

Snoopy can detect the following items:

* General Page Information
  * Doctype
  * Charset
* Content Management Systems
  * Bear Blog
  * Blogger
  * Blot
  * ClassicPress
  * Drupal
  * Ghost
  * Jimdo
  * Joomla
  * Medium
  * Micro.blog
  * MovableType
  * Neato
  * Obsidian Publish
  * Pandoc
  * Publii
  * Pure Blog
  * Quarto
  * Squarespace
  * Substack
  * Sushy
  * Svbtle
  * Tumblr
  * Typepad
  * Typo3
  * Weebly
  * Wix
  * WordPress
  * Write.as
  * WriteFreely
* Static Site Generators
  * Docusaurus
  * Eleventy
  * Gatsby
  * Gridsome
  * Hexo
  * Hugo
  * Jekyll
  * Lume
  * Metalsmith
  * MkDocs
  * Nikola
  * Octopress
  * VitePress
  * VuePress
* Forum Software
  * Discourse
  * Flarum
  * FUDforum
  * MyBB
  * phpBB
  * Simple Machines Forum
  * Storyden
  * vBulletin
* JavaScript Frameworks
  * Astro
  * Next.js
  * Nuxt.js
  * Scully
* JavaScript Libraries
  * Dojo
  * ExtJS
  * Glow
  * Google Closure
  * jQuery
  * JQuery Mobile
  * jQuery UI
  * Modernizr
  * MooTools
  * Prototype
  * Scriptaculous
  * YUI2
  * YUI3
* Font Embedding (Techniques)
  * Adobe Fonts
  * Bunny Fonts
  * Cufon
  * Google Fonts
  * sIFR
* Commenting Systems
  * Cactus Comments
  * Commento
  * Cusdis
  * Discourse
  * Disqus
  * Giscus
  * Isso
  * OpenWeb
  * Remark42
  * Talkyard
  * Utterances
  * Zoomment
* Analytics
  * Ackee
  * Bear Blog
  * Burst Statistics
  * Cabin
  * Chartbeat
  * Clicky
  * Cloudflare Insights
  * DataFast
  * Fathom
  * Fullres
  * Gauges
  * Ghost Web Analytics
  * GoatCounter
  * Google Analytics (urchin.js, GA3 (=UA, ga.js, analytics.js, gtag.js), and GA4)
  * Google Tag Manager
  * GoSquared
  * Growblog
  * Hotjar
  * Independent Analytics
  * Koko Analytics
  * Matomo
  * Microanalytics
  * Momently
  * Neatstats
  * New Relic
  * Open Web Analytics
  * Pirsch
  * Plausible
  * PostHog
  * Rybbit
  * Seline
  * Simple Analytics
  * Slimstat Analytics
  * Statcounter
  * Statify
  * Statsig
  * TinyAnalytics.io
  * Tinybird
  * Tinylytics
  * Trackboxx
  * Umami
  * Usermaven
  * Vercel Insights
  * W3Counter
  * Webtrends
  * Woopra
  * WordPress Stats
  * WP Statistics
  * Yandex Metrica
* Web Feeds
  * Atom
  * JSON
  * RSS

## Browser Support

This is intended to be used in modern, mobile browsers, although it works in modern desktop browsers as well.

## Installation

1. Visit *this* page in a browser.
2. Bookmark it.
3. Copy all of the code in the following to the clipboard: `javascript:(function()%7Bvar%20c=document.getElementById(%22snpy%22);if(c)%7Bc.classList.toggle(%22closed%22);return%7Dvar%20b=document.createElement(%22link%22);b.setAttribute(%22href%22,%22https://corpco.michaelnordmeyer.com/snoopy/snoopy-min.css%22);b.setAttribute(%22rel%22,%22stylesheet%22);document.head.appendChild(b);var%20a=document.createElement(%22script%22);a.setAttribute(%22src%22,%22https://corpco.michaelnordmeyer.com/snoopy/snoopy-min.js%22);document.body.appendChild(a)%7D)();`
4. Edit saved bookmark.
5. Paste the copied code into the URL field.
6. Change the name of the bookmark to your liking.
7. Save it.

## Dependencies

Snoopy makes use of a few other projects to make it all run nicely:

* [Cleanslate](http://github.com/premasagar/cleanslate) (Heavy-duty reset stylesheet for widgets), MIT license
* [Floodlight.js](https://github.com/aron/floodlight.js) (Lightweight (X)HTML syntax highlighter), MIT license
* [Sniffer](https://github.com/michaelnordmeyer/sniffer) (Page info detection)

## How to Build

Run `package.sh` to create files from source in directory `dist`.

## Contributors

* [Mark Perkins (original author)](https://github.com/allmarkedup)
* [James Brooks](https://github.com/jbrooksuk)
* [Michael Nordmeyer (current maintainer)](https://github.com/michaelnordmeyer)
