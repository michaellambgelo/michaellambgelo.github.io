---
layout: post
title: "Grafana Metrics, Traces, and Logs for Embed Builder"
image: "/seo/2026-11-29-grafana-metrics-traces-logs-embed-builder.png"
category: software
tags:
- grafana
- opentelemetry
- cloudflare
- discord
- claude-code
---

## One request, three services

When you log in to [Embed Builder](https://embed-builder.michaellamb.dev), three programs do work on your behalf. The page in your browser calls a Cloudflare Worker. The Worker talks to Discord, stores your session, and then tells a small admin app on a Raspberry Pi in my house that a login happened.

Until this week I could see each of those in isolation, at best. The browser sent page-load telemetry to Grafana. The Worker wrote plain text logs that nobody collected. The admin app reported nothing at all. If a login was slow, I had no way to say which of the three was slow.

Now a login produces one trace in Grafana with all three in it: the browser's request at the top, nine spans from the Worker under it, and six from the admin app under those. This post explains how that link works, because the mechanism is simpler than the vocabulary around it. I wrote [a build log of the app itself]({% post_url 2026-09-21-discord-embed-builder %}) in September if you want the background.

## What a trace is

A **span** is a record of one piece of work: a name, a start time, a duration, and a few attributes. A **trace** is a tree of spans that share one id.

The whole trick is getting that id from one program to the next. OpenTelemetry does it with an HTTP header called `traceparent`:

```text
traceparent: 00-23cfead7d3a3819b847c95337fba91ab-fcb9a6b7494afa03-01
```

The long middle part is the trace id. The part after it is the id of the span that made the request, so the receiver knows where to attach its own spans. Each service sends its spans to Grafana separately. Grafana stitches them into one tree because they carry the same trace id.

```text
browser      POST /api/auth/callback
  Worker       POST /api/auth/callback
    Worker       KV SESSIONS put
    Worker       fetch POST discord.com
    Worker       fetch POST admin (usage event)
      admin        POST /embed/ingest/event
        admin        sqlite insert_event
```

So linking three tiers comes down to two hops: the browser has to send the header to the Worker, and the Worker has to send it on to the admin app.

## Hop one: the browser to the Worker

The browser side uses Grafana Faro, which I already had for page-load metrics. Adding its tracing package makes it wrap `fetch` and attach the header. The important setting is which hosts get it:

```ts
new TracingInstrumentation({
  instrumentationOptions: {
    // Only the Worker's exact origin. Never Discord.
    propagateTraceHeaderCorsUrls: tracePropagationUrls(apiBase),
  },
})
```

That restriction is not tidiness. Embed Builder posts to Discord webhooks straight from your browser. An extra header on that request makes the browser ask Discord for permission first, Discord says no, and publishing breaks. A test asserts that `discord.com` and look-alike hostnames never match the pattern.

The Worker also has to agree to receive the header, which meant adding `traceparent` to its CORS allow-list and shipping that before the browser change. Order mattered: the other way round, the browser would have blocked every request to the Worker.

## Hop two: the Worker to the admin app

Cloudflare has built-in tracing for Workers, and I did not use it. A Worker that sends webhooks has Discord webhook URLs in its outbound requests, and the last part of a webhook URL is a password. Built-in tracing records those URLs and gives me no place to remove them.

A tracing library that runs inside the Worker does give me that place. Every span passes through a scrubber before it leaves: webhook tokens are replaced, query strings are dropped, and for a user's RSS feed only the hostname is kept. If the scrubber ever fails, the batch is thrown away instead of exported.

The same library forwards `traceparent`, and I restricted that too. The header goes to the admin app and nowhere else, so Discord and feed hosts never see it. On the Pi, the admin app runs the standard OpenTelemetry SDK for Node, reads the header, and reports its spans, metrics and logs directly to Grafana Cloud.

## What the trace found on day one

The Worker has handled Discord slash commands since they launched, and each one was supposed to send a small telemetry event. I had never seen one arrive and assumed nobody was using the commands.

The first slash command I ran with tracing on showed otherwise. The trace had a span for the telemetry request, and that span said HTTP 400. Every send had been rejected, every time, for three separate reasons: a missing session header, a missing SDK version, and attribute values sent as numbers where the collector only accepts text. The code swallowed the error, as fire-and-forget telemetry code tends to.

Finding out why was on my list. I never had to dig: the answer was sitting in the first trace I opened. Being able to see the requests a program makes on the side, and what came back, is most of the argument for tracing.

## Three things the platform does that I did not expect

**Cloudflare adds its own trace id to exported logs.** The Worker's logs go to Grafana through Cloudflare's log export. Each line arrives with a `trace_id` attached by Cloudflare that matches nothing in my traces. The real one is the id my code writes into the log line itself:

```json
{"level":"info","message":"[Discord API] GET /guilds/1/roles using Bot",
 "trace_id":"38a78e24d088b1f6dab88c75ff1c922a","span_id":"9d78ac5c911f3221"}
```

After parsing the line in a query, the useful one shows up under a different name:

```text
{service_name="discord-oauth-proxy"} | json | trace_id_extracted != ""
```

**A 500 response is not automatically a failed span.** The library marks a span as failed when the handler throws. My error handler catches every throw and returns a tidy 500, so nothing ever threw, and failing requests looked healthy. An alert on failed spans would have stayed green forever. The Worker now marks the span itself when the status is 500 or above.

**Counting requests from span metrics undercounts a quiet service.** Grafana can turn spans into counters, but a counter that sits idle for fifteen minutes is dropped and later starts again at one. The usual "how much did this grow" query misses that first request. On an app this quiet, that is most of them. The dashboard counts spans directly for totals and uses the derived metrics only for latency.

## How the work was done

I did this with Claude Code, and the way we worked is worth describing because it shaped the result.

It started as a plan, not code. I answered questions about scope, Claude researched the options, and we settled the decisions in writing: which library, where the admin app sends its data, what must never appear in a span. Then the work went out one phase at a time, each as its own pull request, eight in the app's repository by the end. Nothing was pushed or merged without my approval.

Each phase ended with a check against production, not a passing test suite. Send a request with a hand-made trace id and read that trace back from Grafana. Load the live site in a headless browser and confirm the header goes to the Worker and not to Discord. Search the stored traces for a planted fake token and expect nothing. That last kind of check is the one I would not have been patient enough to do by hand for every phase.

## What I can see now

- **Traces** for requests, linked across the browser, the Worker and the admin app
- **Metrics** from the admin app: events accepted and rejected, database timings, and how long since the bot's presence process last heard from Discord
- **Logs** from the Worker and the admin app, redacted, each carrying its trace id
- **Four alerts**, including one for the case where the Worker and the admin app disagree about their shared secret, which used to fail silently

Embed Builder is a small app, and this is more instrumentation than its traffic demands. That is deliberate. This blog began as a log of things I built in order to understand them, and a three-tier app with real users is a better place to learn tracing than a tutorial. If you want to generate real traffic for me to observe, [try the app](https://embed-builder.michaellamb.dev).
