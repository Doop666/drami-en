---
author: remux team
pubDatetime: 2026-12-18T10:20:00+08:00
title: "Reading API error responses: 401, 403, 404, 429 without guessing"
featured: false
draft: false
tags:
  - errors
  - api
description: "Four status codes cover almost every LLM API setup failure. What each one means, what to check first, and which ones retrying will never fix."
---

LLM API setup failures look mysterious inside tools and mundane in raw responses. Four status codes account for nearly all of them.

## 401: the key is not recognized

The provider looked at your key and said no. Measured example from this endpoint with an invalid key:

```json
{"error":{"message":"invalid api key","type":"invalid_api_key","code":401}}
```

Check, in order: the key was copied whole with no stray spaces; it has not expired or been deleted; it belongs to the same provider as the base URL. Retrying changes nothing.

## 404: the address does not exist

Routing, not auth. The path your client built does not exist on that host. On OpenAI-compatible endpoints this is usually a missing or doubled `/v1`; see the [base URL rules](/posts/base-url-rules/) note for the measured responses. A mistyped model name also surfaces as 404 on some providers, so copy model names from the provider's list instead of typing them.

## 403: recognized, but not allowed

Your key is real, yet this specific call is refused: the model is not enabled on your account, the account is restricted or unverified, or the key was created with a narrow permission scope. The error body usually names the reason, so read it before changing anything. A quick discriminator: call a model you know is enabled. If that works, the problem is per-model permission; if it also returns 403, look at account status.

We have not reproduced a 403 with a test key, because it requires a real account state. This section is guidance, not a measurement, and it is labeled that way on purpose.

## 429: slow down, or top up

Two different problems share this code. Rate limiting says you sent too much too fast; the body tends to mention rate limits or a retry delay, and waiting fixes it. An empty balance or exhausted quota also returns 429 on many providers; the body tends to mention balance or quota, and waiting fixes nothing. Read the body, wait once, and if it persists, check the balance. On remux, treat 429 as balance first.

## The habit that saves time

Status code first, body second, config third. Most setup debugging goes wrong by starting at step three.
