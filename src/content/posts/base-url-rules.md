---
author: remux team
pubDatetime: 2026-12-18T10:00:00+08:00
title: "Base URL rules: when /v1 belongs and when it breaks things"
featured: true
draft: false
tags:
  - base url
  - api
description: "OpenAI-compatible endpoints want /v1 in the base URL, Anthropic-compatible ones do not. Here is what each mistake returns, measured against a live endpoint."
---

Most "my key doesn't work" reports are not key problems. They are base URL problems, and the single most common one is the `/v1` suffix: present where it should be absent, or absent where it is required.

The rule follows from how each protocol builds paths:

- **OpenAI-compatible**: the client appends `/chat/completions`, `/models`, and friends. The base URL must therefore end at the version segment: `https://api.drami.ai/v1`
- **Anthropic-compatible**: the client appends `/v1/messages` itself. The base URL is just the host: `https://api.drami.ai`

## What each mistake returns

Measured on 2026-12-17 against the remux endpoint with a deliberately invalid key, so auth failures and routing failures stay distinguishable.

**Missing `/v1` on the OpenAI side.** `GET https://api.drami.ai/models` returns 404 with a plain-text hint:

```
This host serves the API under /v1.
```

**Doubled `/v1`.** `GET https://api.drami.ai/v1/v1/models` returns 404 with an empty body. This usually happens when a full endpoint path gets pasted into a base URL field and the client appends its own path on top.

**Correct URL, bad key.** `GET https://api.drami.ai/v1/models` with an invalid key returns 401:

```json
{"error":{"message":"invalid api key","type":"invalid_api_key","code":401}}
```

The Anthropic endpoint, `POST https://api.drami.ai/v1/messages`, returns the same 401 body for an invalid key.

## The takeaway

404 means routing: fix the URL. 401 means auth: fix the key. Reading the status code before touching anything saves the usual round of random config edits.

If you need a key to test with, the note at the bottom of this page explains what remux is. It is our own service, stated plainly.
