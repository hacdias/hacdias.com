---
title: 'Owning My Scrobbles: From Last.fm to Teal.fm'
date: 2026-12-28T13:17:58+01:00
categories:
  - writings
tags:
  - at protocol
  - self-hosting
  - tracking
  - user agency
syndication:
  - at://did:plc:xsx3bphrwkgeo3qnfjhzmdra/app.bsky.feed.post/3n5q4p2amg2ji
  - at://did:plc:xsx3bphrwkgeo3qnfjhzmdra/site.standard.document/3n5q4p2amg2ji
  - https://fosstodon.org/@hacdias/117863916795583476
---

I've been a user of [Last.fm](https://www.last.fm) since 2012. Well, a "user" is an overstatement since I only created an account then. I only started scrobbling 8 years later, in 2020. Since then, I've been using the service's free API to back up my data regularly. Unfortunately, the part of the API I need for that is [no longer available](https://support.last.fm/t/api-keys-will-require-pro-from-1st-december/121030) for free users.

<!--more-->

In the 6 years I've been using Last.fm, I've accumulated more than 118k scrobbles. That's a lot! I had [already been considering](/2026/02/08/atmosphere/) moving away from Last.fm, and their decision to limit most of the API to Pro users was the last trigger.

I looked into possible alternatives in the ATmosphere, that is, built on the [AT Protocol](https://atproto.com), and I ended up deciding on [Teal.fm](https://teal.fm). The idea is quite simple: I scrobble to my <abbr title="Personal Data Server">PDS</abbr> and then I can visualize the scrobbles on [the website](https://teal.fm/profile/hacdias.com). The data stays with me, even if Teal.fm disappears one day.

As you might've deduced, Teal.fm is not a scrobbler. For that, I chose to self-host [Multi Scrobbler](https://multi-scrobbler.app/). It looked like a good app that could be used to both import all the historical data from Last.fm and continue scrobbling from Spotify to Teal.fm.

Setup was reasonably easy. I just had to create a developer account on [Spotify](https://docs.multi-scrobbler.app/configuration/sources/spotify/), generate an [app password](https://docs.multi-scrobbler.app/configuration/clients/tealfm/) for my [Atmosphere account](https://atmosphereaccount.com) and install Multi Scrobbler. It runs on my VPN (using [Netbird](https://netbird.io)) so that only I have access.

If you're thinking about doing a similar setup, don't forget to use the [MusicBrainz Transformer](https://docs.multi-scrobbler.app/configuration/transforms/musicbrainz/) in order to enhance the data from Spotify. By using this transformer, [MusicBrainz IDs](https://musicbrainz.org/doc/MusicBrainz_Identifier) can be added to the scrobble data, allowing for richer metadata and potentially a nicer display.

For importing the historical data, I couldn't use Last.fm's integration because of the API issues. However, I already had the data from my backups! But converting it was a bit more of a hassle than I had expected. Instead, I found this website that somehow just exported all my scrobbles from Last.fm into a CSV: [lastfm.ghan.nl](https://lastfm.ghan.nl/export/). That worked.

In addition, I had had a few oopsies with Last.fm in the past where the Spotify connection had stopped working at some point. So there were a few periods with missing scrobbles. To solve this, I asked Spotify for my [historical listening data](https://www.spotify.com/account/privacy/). When I received it, I asked Claude to build a small script to convert it to the same format as the CSV above. That took maybe 5 minutes.

With both CSVs at hand, I just had to [import them](https://docs.multi-scrobbler.app/transfer/importing/) via the "Jobs" page of Multi Scrobbler. There you can import the data from the CSV and choose which client to scrobble to. Scrobbles are being imported as I write. Over 107k scrobbles have been imported, and there are some 16k more to go. It's taking a while because there's [rate limiting](https://docs.bsky.app/docs/advanced-guides/rate-limits) on the PDS side, so I can't just import it all in one go.

I think the next step might be to self-host my PDS, but I'm not ready for that yet. In the meantime, feel free to head over to my [Teal.fm profile](https://teal.fm/profile/hacdias.com) and see what I've been listening to!
