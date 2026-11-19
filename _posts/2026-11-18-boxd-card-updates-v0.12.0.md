---
layout: post
title: "Boxd Card Updates: v0.12.0"
image: "/seo/2026-11-18-boxd-card-updates-v0.12.0.png"
category: software
tags:
- chrome-extension
- letterboxd
- boxd-card
---

## Seven releases since the last post

The last time I wrote about [Boxd Card](https://boxd-card.com) it was at
[v0.8.3]({% post_url 2026-08-19-boxd-card-v0.8.3-release-journey %}). It is now at v0.12.0,
with seven releases in between. This post is the rundown of what changed, newest first.

## v0.12.0: Share, and choosing your buttons

- **Share button in the extension.** The popup now has a Share button that hands the card
  image to your system share sheet. It only appears where Chrome can share files.
- **Card buttons setting.** Settings has a new "Card buttons" section where you can remove
  either the Download button or the Share button. You can't remove both, and Download only
  goes away where Share is there to replace it. The setting is in the extension and the web
  app, and each remembers its own choice.
- **A clearer message for empty favorites.** If a profile has no favorite films, the web
  app now says so instead of asking you to check the URL.

## New on boxd-card.com: remember my username

This one is in the web app only, and shipped after v0.12.0 was tagged.

The extension knows who you are because you're signed in to Letterboxd. The web app
doesn't, so now you can type your username once in Settings and it remembers it.

- A member button in the header shows your avatar. Tapping it opens a menu of Profile,
  Diary and Reviews; each one fills in the URL field for you.
- Cards made from your own pages use your saved avatar and drop the share icon, matching
  what the extension does.
- The username and a copy of your avatar are stored in your browser, and "Forget" removes
  them. The [privacy policy](https://boxd-card.com/privacy) has a new section describing
  this.

## v0.11.0: Feedback and error reports

The extension sends no telemetry, so until now an error only reached me if someone went
out of their way to tell me about it. v0.11.0 adds a way to do that from inside the
extension.

- **A feedback button** sits next to the settings gear in the popup.
- **"Report this error"** appears under any card that fails to generate or copy.
- **You see exactly what is sent** before you send it. Error messages are scrubbed of URLs
  and Letterboxd usernames, and the report doesn't include the page you were on.

Feedback is optional. Apart from TMDB enrichment, if you've switched that on, it is the
only time the extension contacts my server, and only when you press Send. The privacy
policy and the Chrome Web Store listing both say so.

## v0.10.2: Alt text you can read

Alt text used to be one long comma-joined sentence, which was unreadable for a 20-film
diary card. Now the heading gets its own line and every film gets a line of its own, with
the title, year, rating and date separated by `|`.

The [About page](https://boxd-card.com/about) also changed around this release. Its
example cards were an HTML imitation that had drifted from the real thing. They are now
drawn in your browser by the same renderer the product uses, and "Shuffle the gradient"
redraws them with a new backdrop.

## v0.10.1: Detailed list views

A list's `/detail/` view used to produce "No films found" in both the extension and the
web app. That included `boxd.it` share links that resolve to the detail view. Those lists
generate cards now, and the list owner's star ratings come through.

## v0.10.0: Filtered pages, and an outage

- **Filtered pages make filtered cards.** Filter your diary to the 1990s, or your films to
  a genre, and the card is made from that filtered page. Before this, some filters were
  rejected as unsupported URLs. Others were quietly dropped, so the card looked correct
  while showing the wrong entries. The card's label now carries the filter, such as
  "Recent Diary · 1990s", so a shared card says what it was drawn from.
- **Tag filters work in the extension only.** Letterboxd blocks outside requests to tag
  pages, so the web app tells you that instead of handing back an unfiltered card.
- **Posters came back.** In early September, Letterboxd changed how posters are delivered
  in its page markup, and every card generation on boxd-card.com failed for over a week.
  The same change silently switched off TMDB enrichment in the extension, and List cards
  had stopped finding films. v0.10.0 fixed all three.

## v0.9.0: A typeface, and tidier cards

- **Cards are set in Inter.** Cards used to draw in whatever sans-serif your system
  picked, so the same card looked different on a Mac and on Linux. Inter is now embedded,
  and a card looks the same everywhere.
- **Review cards only show reviews that fit.** Most layouts have a fixed height. If you
  asked for four reviews on a Banner card and only one and a half fit, the card used to
  draw them anyway and chop the second one off mid-sentence. Now it shows as many reviews
  as fit and leaves out the rest. Right now it does that without telling you. A notice
  that says when reviews were left out, with one-click ways to fit them all, is coming in
  a later release.
- **Years and ratings line up.** When one film's title wrapped to two lines and its
  neighbour's didn't, their years and ratings sat at different heights. Each row of
  posters now shares a baseline.

## v0.8.4: Sharper custom posters

Custom posters looked soft, close to illegible on a 20-film card. Boxd Card was using
the small thumbnails from the page and stretching them to about three times their size.
It now asks Letterboxd's image CDN for a poster large enough to draw.

## Have an idea? Tell me

Several of the changes above started as something a person ran into. If there's a card
you wish Boxd Card could make, or one that came out wrong, there are two ways to say so.

### GitHub Discussions

[Discussions](https://github.com/michaellambgelo/boxd-card/discussions) on the Boxd Card
repository is the place for ideas. It's public, so other people can read your suggestion
and add to it, and you need a GitHub account to post.

- **[Ideas](https://github.com/michaellambgelo/boxd-card/discussions/categories/ideas)**
  is for new card types, layouts, settings, or anything else you'd like to see.
- **[Bug report](https://github.com/michaellambgelo/boxd-card/discussions/categories/bug-report)**
  is for cards that came out wrong. Say which page you were on and which card type and
  layout you picked.
- **[Q&A](https://github.com/michaellambgelo/boxd-card/discussions/categories/q-a)** is
  for questions about how something works.

This is also the route if you use the web app, which doesn't have a feedback form.

### The feedback button in the extension

If you'd rather not post in public, or don't have a GitHub account, use the feedback
button next to the settings gear in the extension popup.

- **Write whatever you like.** An idea, a complaint, a card that looked odd.
- **Leave an email address if you want a reply.** It's optional and only used to answer
  you.
- **Diagnostics are a checkbox.** Ticked, the report includes the extension version,
  browser version, your card settings and any error text. It never includes the
  Letterboxd page you were on or your username.
- **Reports are deleted after 180 days.**

When a card fails, "Report this error" under the error message opens the same form with
the error already filled in.

## Use Boxd Card today

v0.12.0 is live on the [Chrome Web Store](https://chromewebstore.google.com/detail/boxd-card/kcholfdhfcojahebmneeeikelffkokdj).

The app lives at [boxd-card.com](https://boxd-card.com) if you don't want to install an extension. It's great as a PWA installed on your home screen.
