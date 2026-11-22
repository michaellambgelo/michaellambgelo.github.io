---
layout: post
title: "Tinder for Letterboxd Reviews"
image: "/seo/2026-11-21-tinder-for-letterboxd-reviews.png"
category: software
tags:
- letterboxd
- javascript
- userscript
---

## I like every review in my feed

I have a habit on Letterboxd: I like every review written by the people I follow. If you
took the time to write something about a film, I want you to know I read it.

The activity feed makes that slow. Reviews are mixed in with ratings, list updates, follows
and watchlist additions, and each one has a small Like button somewhere under the text. On a
busy week I was scrolling, hunting for the button, clicking, and scrolling again, and I was
never sure I'd got them all.

So I wrote a userscript that turns the feed into a stack of cards. One review at a time,
swipe right to like it, swipe left to move on. It is the Tinder interaction, pointed at film
reviews, and this post is about what it does, how to install it, and how it works.

It also fits something I wrote last month in
[No More More Pages]({% post_url 2026-10-13-no-more-more-pages %}): I like feeds that end.
Letterboxd's feed is chronological and it stops when you reach things you've already seen.
The stack leans on that. When it runs out of cards, you're caught up, and you can close the
tab.

## What it does

![A mock-up of the review stack: a dark overlay with a review card tilted to the right mid-swipe, a green LIKE stamp in its corner, a second card underneath, and round dismiss, undo and like buttons below.](/img/2026-11-21-review-stack.png)

That image is a mock-up with an invented review, because real cards show other people's
names and writing. The layout is the real thing.

If you know [Boxd Card]({% post_url 2026-11-18-boxd-card-updates-v0.12.0 %}), this is a
different kind of tool. Boxd Card is an extension for sharing your Letterboxd pages. This is
a small script for reading other people's.

On your [activity page](https://letterboxd.com/activity/), the script adds a green
**♥ Review stack** button to the bottom-right corner. Press it and the page is covered by a
stack of cards, one for each review in the loaded feed that you haven't liked yet. Each card
shows who wrote it, the film and year, their star rating, and the full text of the review.

| Action | Mouse or touch | Keyboard |
| --- | --- | --- |
| Like the review | Swipe right, or the ♥ button | → |
| Dismiss it | Swipe left, or the ✕ button | ← |
| Add the film to your watchlist | The button on the card | W |
| Undo the last card | The ↺ button | Z or Backspace |
| Close the stack | Close | Esc |

A few details:

- **Likes are real likes.** Swiping right presses Letterboxd's own Like button on that
  review. If the like doesn't register, the card stays put and a message says so.
- **Undo really undoes.** If the last card was a like, undo unlikes it and puts the card
  back.
- **Spoilers stay hidden for films you haven't seen.** A review marked as containing
  spoilers is blurred unless Letterboxd shows you've watched the film. Tap the text to
  reveal it anyway.
- **Long reviews are shown in full.** The feed cuts long reviews short. The card fetches the
  rest and scrolls inside itself.
- **The watchlist button only appears for films you haven't watched.** It uses the menu on
  the film's poster. If the film was already on your watchlist, the card says so instead of
  adding it again.
- **"Open on Letterboxd"** at the bottom of each card opens the review in a new tab, for when
  you'd like to comment.
- **Your own reviews are skipped**, and so are the ad slots in the feed.

## Install it

The script is a single file in a public gist:
[letterboxd-review-stack.user.js](https://gist.github.com/michaellambgelo/72ff23ebb75e2cd4ca585b8bb0e929f8).

You need a userscript manager, which is a browser extension that runs small scripts like
this one on the sites they name. I use [Tampermonkey](https://www.tampermonkey.net/).

1. **Install Tampermonkey** from its site, which lists the browsers it supports.
2. **On Chrome or Edge, let it run scripts.** These browsers make you switch this on
   yourself. In Chrome 138 or newer, right-click the Tampermonkey icon, choose "Manage
   extension", and turn on "Allow User Scripts". On older versions of Chrome, open
   `chrome://extensions` and turn on "Developer mode" at the top right. For Edge, follow
   Tampermonkey's [own instructions](https://www.tampermonkey.net/faq.php?locale=en&q=Q209),
   which cover both browsers.
3. **Open the script's
   [raw file](https://gist.githubusercontent.com/michaellambgelo/72ff23ebb75e2cd4ca585b8bb0e929f8/raw/letterboxd-review-stack.user.js).**
   Tampermonkey recognises the `.user.js` ending and shows an install page. Read the script
   if you like, then press Install. If you get a page of plain text instead, check steps 1
   and 2.
4. **Go to your [activity page](https://letterboxd.com/activity/)** while signed in to
   Letterboxd, and reload it. The green button is in the bottom-right corner.

The script tells Tampermonkey where the gist is, so it can check there for new versions.

**Other managers.** The script stores its memory with `GM_getValue` and `GM_setValue`.
[Violentmonkey](https://violentmonkey.github.io/) supports those too. Greasemonkey 4 and the
free Userscripts app for Safari only document a newer, different form of them, so I don't
expect the script to work there.

**Phones.** Swiping works with touch, and Tampermonkey is available for Firefox and Edge on
Android and as a paid app for Safari on iOS. I've only used the script on a desktop
browser, so I can't promise how it behaves on a phone.

**To remove it,** open the Tampermonkey dashboard and delete the script.

## Getting the most out of it

**Load the feed first.** The stack only works through what is already on the page. It never
presses "Load older activity" for you. If you've been away for a while, scroll to the bottom
of the feed, press "Load older activity" until you see reviews you recognise, and then open
the stack. Rows you load while the stack is closed are picked up the next time you open it.

**"All caught up" assumes you like everything.** The stack decides you're caught up when it
finds a review you've already liked among the loaded rows. That works for me because I like
every review, so the first liked one marks where I stopped last time. If you only like some
reviews, treat that message as "nothing left in what's loaded" and load more if you want to
go further back.

**Dismissed reviews don't come back.** The script remembers which stretch of the feed you've
been through, so a review you swiped left on won't be on top of the stack tomorrow. The
header shows a running count of likes and dismissals.

**Reset memory starts over.** The "Reset memory" button in the header forgets everything
you've been through and zeroes the counts. It doesn't unlike anything.

## How it works

I built this as a userscript on purpose. The activity feed is behind your login, and I
don't want my Letterboxd session anywhere but my own browser. A userscript runs inside the
page you already have open, as you.

### It presses the buttons you would press

The rule I set for the script is that it drives Letterboxd's own controls and nothing else.
A like is a click on the real Like button, and the script then waits for that button to
report itself as pressed before it counts the card as done. Adding to a watchlist opens the poster's
own menu, clicks "Add to watchlist", then opens the menu again to confirm it now says
"Remove from watchlist". Letterboxd's code handles the request, the way it would if you'd
clicked.

The one request the script makes itself is for the full text of a long review, from the
same address the feed's own "more" link uses.

That rule has a cost. Letterboxd only loads a poster once its row scrolls into view, so the
script scrolls the real feed along behind the overlay to keep up with the cards.

### Remembering what you've seen with two numbers

Every row in the feed has an activity id, and newer rows have bigger ids. The stack walks
the feed from newest to oldest without skipping anything, so one sitting covers one unbroken
run of ids. That means the script doesn't need a list of every review you've seen. It stores
the lowest and highest id of each run, and merges runs that touch:

```javascript
/** Merge overlapping/touching [lo, hi] ranges. */
function merge(ranges) {
  const sorted = ranges.filter(Boolean).map(([a, b]) => [Math.min(a, b), Math.max(a, b)]).sort((a, b) => a[0] - b[0]);
  const out = [];
  for (const r of sorted) {
    const last = out[out.length - 1];
    if (last && r[0] <= last[1] + 1) last[1] = Math.max(last[1], r[1]);
    else out.push([...r]);
  }
  return out;
}
```

A review is "seen" if its id falls inside any stored run. After months of use, the memory is
still a handful of number pairs.

There's one catch. A run only grows across reviews you've actually decided on, counted from
the top. If you close the stack with ten cards left, those ten are not marked as seen, even
if older reviews below them were skipped for being already liked.

### The overlay lives in a shadow root

The stack is drawn inside a shadow root, which keeps Letterboxd's stylesheet from restyling
the cards and keeps the script's CSS from leaking into the site. While the stack is open it
also catches its own keys first, so an arrow key or W doesn't also trigger a Letterboxd
shortcut underneath it.

### Two things I got wrong

**Capturing the pointer too early.** To follow a swipe, the card captures the pointer. An
early version did that the moment you pressed down, which meant every tap was delivered to
the card instead of the thing you tapped. The spoiler reveal and the watchlist button both
stopped working. Now the capture starts only once the pointer has moved sideways far enough
to be a swipe, and a mostly vertical drag is left alone so it scrolls the review.

**Paging the feed automatically.** An earlier version pressed "Load older activity" by
itself until it reached reviews I'd already liked. It never worked reliably on the live
feed, so I took it out. Having to ask for more is the part of Letterboxd's feed I said I
liked, so the script now leaves that to you.

## Limits, and what it does with your data

- **It can break.** The script finds reviews and buttons by Letterboxd's page markup, which
  I read from the live site on November 3, 2026. When Letterboxd changes its markup the
  script will stop finding things until I update it. The markup it depends on is listed at
  the top of the file.
- **Nothing leaves your browser.** The script only runs on `letterboxd.com/activity/`. What
  it remembers is the id ranges and the two counts, kept in your userscript manager's
  storage. It has no analytics and talks to no server other than Letterboxd.
- **It's a personal tool.** It isn't made by, or affiliated with, Letterboxd or Tinder.
- **My own copy does one more thing.** It reads my watchlist from
  [my Letterboxd stats site](https://letterboxd.michaellamb.dev) so a card can say a film is
  already on my watchlist before I press anything. That only makes sense for my account, so
  the public version asks the poster's menu instead.

## Tell me how it goes

If it breaks, or you'd like it to do something else, leave a comment on
[the gist](https://gist.github.com/michaellambgelo/72ff23ebb75e2cd4ca585b8bb0e929f8) or
find me on [Discord](https://discord.gg/5tYHVRresd). And if you write reviews on Letterboxd,
[follow me](https://letterboxd.com/michaellamb/) and I'll swipe right on them.
