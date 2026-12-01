# Ryan's Community Gratitudes

A Gratitude Feed (v0.1): one public gratitude for my community, most days.

- Feed: https://gratitude.ryanjacobs.com/feed.xml
- Feed ID: urn:uuid:4185b2db-f523-45ed-b011-f170547fa013
- License: CC BY 4.0

The feed is a single RSS 2.0 file, regenerated from my private gratitude
journal by a fail-closed adapter: only the community gratitude I mark public
is ever published. Private reflections and verses never leave the journal.

## Why start your own gratitude feed?

Because I am hopeful that sharing gratitude is contagious.

Many of us scroll past a hundred things a day designed to make us anxious,
angry, or envious. A gratitude feed is the opposite kind of stream: small,
true, good news from a real person's actual life. A neighbor you're thankful
for. A teacher who changed things. Rain letting up at the right moment. It
takes thirty seconds to read, and it quietly reminds the reader to look for
the good in their own street, their own town, their own day.

Romans 12:2 - **&#160;**Do not conform to the pattern of this world, but be transformed by the renewing of your mind. Then you will be able to test and approve what God’s will is—his good, pleasing and perfect will.

## Make your own — the easy way

You don't need an app or a website. A feed is a single text file. Here's the
whole process, using free GitHub hosting:

**1. Copy this starter file** and save it as `feed.xml`. Change the title,
description, and the example item to your own words. Give your feed its own
ID at [uuidgenerator.net](https://www.uuidgenerator.net) and paste it in
place of the example `feedId`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0"
  xmlns:atom="http://www.w3.org/2005/Atom"
  xmlns:gratitude="https://ryanjacobs.com/gratitude/0.1">
  <channel>
    <title>My Community Gratitudes</title>
    <link>https://example.github.io/my-gratitudes/</link>
    <description>One public gratitude for my community, most days.</description>
    <language>en-us</language>
    <atom:link href="https://example.github.io/my-gratitudes/feed.xml" rel="self" type="application/rss+xml"/>
    <gratitude:feedId>urn:uuid:PASTE-YOUR-OWN-UUID-HERE</gratitude:feedId>
    <gratitude:license>CC BY 4.0</gratitude:license>
    <item>
      <title>Today I am grateful for…</title>
      <description>Write your gratitude here, in your own words.</description>
      <pubDate>Mon, 01 Dec 2026 07:00:00 -0500</pubDate>
      <guid isPermaLink="false">urn:uuid:PASTE-A-NEW-UUID-FOR-THIS-ITEM</guid>
      <gratitude:date>2026-12-01</gratitude:date>
      <gratitude:visibility>public</gratitude:visibility>
      <gratitude:scope>community</gratitude:scope>
    </item>
  </channel>
</rss>
```

**2. Put it on GitHub.** Create a free account at github.com if you need
one, create a new public repository (any name you like), and upload
`feed.xml` — the web upload button works fine, no tools to install.

**3. Turn on GitHub Pages.** In the repository: Settings → Pages → "Deploy
from a branch" → branch `main`, folder `/ (root)` → Save. After a minute
your feed is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/feed.xml`.

**4. Share that link.** That's your feed's address. Anyone can subscribe to
it in a feed reader, and someday soon, find it through a gratitude index.

**5. To add a gratitude,** edit `feed.xml` (the pencil icon on GitHub
works), copy your last `<item>…</item>` block, paste it above the previous
one, change the words, the date, and give it a fresh UUID as its `guid`.
Save (commit) — your feed is updated. Newest first, that's all there is
to it.

Optional, whenever you're ready: point a subdomain of your own domain at it
(a single CNAME record, like this feed does), and add your neighborhood or
city to an item with `gratitude:place`, `gratitude:locality`,
`gratitude:region`, and `gratitude:country` — only if you want to be found
by place. Coarse is kind: a neighborhood or town, never an address.

One rule above all: \*\*only put in the file what you want the world to
read.\*\* The feed is public by design — that's its gift. Keep everything
else in your journal, where it belongs.