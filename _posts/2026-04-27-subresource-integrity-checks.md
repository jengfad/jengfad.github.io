---
layout: post
title: "Subresource Integrity Checks"
date: 2026-04-27
---

In chapter 2 of *Web Application Security*, I came across Subresource Integrity checks. Out of curiosity, I decided to check one of the React apps I maintain - and it had zero SRI checks. I told myself I need to file a report about this, so here's both the finding and the fix.

But first, why does this matter? When your app loads external scripts or stylesheets - like from a CDN or third-party libraries - the browser will just load them without any verification. So if that CDN gets compromised and someone replaces the file with a malicious one, your users will be affected and you won't even know. SRI solves this by letting you specify the exact hash of the file you are expecting, and if the content does not match, the browser will not load it. I searched for `integrity=` attributes in the HTML templates and the Vite config, and nothing came back. Then I checked the generated `dist/index.html` to confirm - and sure enough, no `integrity` attributes anywhere in the build output either.

---

Here's how I wrote it up in the report:

**Audit finding: missing subresource integrity checks**

> **Finding:** Missing Subresource Integrity (SRI) Checks
> **Severity:** Medium
> **Status:** Open
>
> **Description:**
> The app does not implement Subresource Integrity checks on externally loaded scripts and stylesheets. No `integrity` attributes were found in the HTML templates or build configuration.
>
> **Risk:**
> Without SRI, the browser has no way to verify that the files loaded from external sources have not been tampered with. If a CDN or third-party host is compromised, malicious code could be served to users without detection.
>
> **Recommendation:**
> Integrate `vite-plugin-subresource-integrity` into the build pipeline to automatically generate and inject `integrity` hashes for all external assets during production builds.

---

The fix I found is `vite-plugin-subresource-integrity`. What it does is it hooks into Vite's build pipeline and automatically adds `integrity` hashes to all the script and link tags in your output HTML. So you don't have to do it manually anymore. You just install it and add it to your `vite.config.ts` plugins:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import sri from 'vite-plugin-subresource-integrity'

export default defineConfig({
  plugins: [react(), sri()],
})
```

Every production build will already have proper SRI attributes injected. I will post a follow-up once I have tested it more in production - specifically, I want to verify that the browser actually blocks a request when the file hash doesn't match, and check how it behaves with any assets loaded from a CDN rather than bundled locally.
