---
title: The Trouble With QR Code Sign-Ins
date: 2026-12-09T17:32:25+01:00
categories:
  - writings
tags:
  - work
  - security
  - identity
  - standards
  - browsers
syndication:
  - at://did:plc:xsx3bphrwkgeo3qnfjhzmdra/app.bsky.feed.post/3n4as2kaa42q2
  - at://did:plc:xsx3bphrwkgeo3qnfjhzmdra/site.standard.document/3n4as2kaa42q2
  - https://fosstodon.org/@hacdias/117757320400185854
---

Today I want to tackle another more technical topic: QR codes and signing in. You've done this before: scanning a QR code to log in to Signal, or scanning a QR code to make a payment. You authenticate on one device, and the session ends up on another one. At work we've had a similar problem to solve, but with a sign-in service, like "Sign in with Google", where you present a credential from your wallet instead of typing a password.

<!--more-->

A credential is a digital document, like an ID card, that you keep in a digital wallet on your phone. The question is: who is allowed to finish the sign-in? When you present a credential, you want to be sure that it ends up in the session of the person who presented it, and not in someone else's. While that may sound trivial, it actually isn't.

There are two ways of presenting a credential. On the same device, the website opens the wallet on your phone, and the wallet redirects you back to the browser when you're done. Straightforward. On a different device -- for example, when you're signing in on your laptop -- you scan a QR code with your phone instead, and this is the tricky one.

In general, it comes down to: only the browser that started the sign-in can finish it. This browser gets a cookie when it starts, and on the same device the wallet's redirect brings a single-use code back to it. This way, the whole flow is bound to that browser. If you don't do this, a sign-in could be finished in a browser that [didn't start it](https://en.wikipedia.org/wiki/Session_fixation). For example, an attacker could start a sign-in and send you the link. With the binding, your wallet's redirect lands in your browser, which doesn't have the cookie, and the attacker's browser never gets the code.

There's an interesting edge case when you're using a browser that isn't the default one on your phone, like the browser inside another app. The wallet redirects to the default browser, where the cookie doesn't exist. In that case, you'll be told to go back to the browser where you started instead of failing the whole sign-in.

For a cross-device request there's no redirect. The wallet tells the backend that the request has been submitted, and the original browser keeps polling until it gets the green light to continue ahead with the sign-in.

One thing that none of these measures stops is phishing. A cross-device flow only proves which browser started the sign-in, and that could be the attacker's browser: they start the sign-in, show the QR code to the victim, and the victim's credential lands in their session. This is called [QRLjacking](https://owasp.org/www-community/attacks/Qrljacking). Over the years this sort of attacks have been documented, like in [2025 with Signal](https://cloud.google.com/blog/topics/threat-intelligence/russia-targeting-signal-messenger).

So what can we actually do today? A cross-device sign-in can't be fully bound, but we can be honest about it. When you sign in, the website is told which flow happened (in the `acr` claim for example). It can then refuse cross-device sign-ins, or only allow same-device sign-ins from the start.

The real fix is proximity, and this is what the [Digital Credentials API](https://www.w3.org/TR/digital-credentials/) does. With it, the website asks the browser, which asks the operating system, which shows the wallet. Cross-device, the phone and the computer set up a tunnel and prove they're near each other over Bluetooth, using the same hybrid transport as passkeys. It's essentially the same as when you use a passkey from your phone to sign in on your laptop.

Proximity ensures that a relayed QR code doesn't work remotely. On top of that, it's the browser, not the page, that tells the wallet which website is asking, so the response is bound to that website. A phishing site can't just forward it. At the moment of writing, the API [has shipped](https://caniuse.com/wf-digital-credentials) in Chrome, Edge and Safari, but not yet in Firefox, where it's still behind a flag. Safari only supports mdoc credentials for now.

---

Until proximity is available everywhere, there are things you can and can't prove. For cross-device flows, the best you can do is say so and let the website decide. Passkeys already solved this problem with proximity, and the Digital Credentials API brings the same fix to digital credentials.
