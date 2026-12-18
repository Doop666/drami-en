---
author: remux team
pubDatetime: 2026-12-18T10:10:00+08:00
title: "Curl first: verify your key before configuring any tool"
featured: false
draft: false
tags:
  - curl
  - debugging
description: "One curl command splits API setup problems in half: provider side or tool side. The three responses you can get, and what each one proves."
---

When an AI coding tool fails to connect, the error message inside the tool is usually a wrapped, shortened version of the real one. Debugging through that layer is slow.

Split the problem instead. Test the provider directly, with no tool in between:

```bash
curl -i https://api.drami.ai/v1/models \
  -H "Authorization: Bearer YOUR_KEY"
```

This asks for the model list. It costs no chat tokens and answers the only question that matters first: do this URL and this key work together?

## Reading the result

**200 with a model list.** URL and key are fine. If the tool still fails, the problem lives in the tool's config: wrong protocol selected, a hand-typed model name, or a stale environment variable in an old terminal session.

**401 with `invalid api key`.** The provider does not recognize the key. Re-copy it from the console as one block, check for leading or trailing spaces, and confirm the key was created at the same provider the URL points to. Editing tool settings will not fix a key the provider rejects.

**404.** The URL is assembled wrong. On this endpoint, a missing `/v1` returns a hint sentence (`This host serves the API under /v1.`), while a doubled `/v1/v1` returns an empty 404. The [base URL rules](/posts/base-url-rules/) note covers both.

## Why this order

Provider first, tool second. Each test eliminates half the search space, and the raw response body tells you which half you are in. Ten seconds of curl beats an hour of toggling settings.

The endpoint above belongs to remux, our own service. The same test works against any OpenAI-compatible provider; swap the host and keep the shape.
