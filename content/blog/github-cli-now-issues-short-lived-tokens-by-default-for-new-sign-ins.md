---
title: "GitHub CLI Now Issues Short-Lived Tokens by Default for New Sign-Ins"
description: "Starting with version 2.108, GitHub CLI uses short-lived OAuth tokens by default for the OAuth device flow, improving security for developers."
date: 2026-12-30
tags: [GitHub CLI, OAuth, Security, Developer Tools]
cover: true
---

## Enhanced Security with Short-Lived OAuth Tokens in GitHub CLI

Starting with version 2.108, GitHub CLI has updated its authentication mechanism when signing in using the OAuth device flow in a browser.

## What Has Changed?

Previously, OAuth tokens issued were long-lived, which, while convenient, posed certain security risks if compromised. Now, GitHub CLI requests short-lived OAuth access tokens by default, minimizing exposure by limiting token lifespan.

## Why This Matters

Short-lived tokens reduce the window of opportunity for unauthorized access, aligning with modern security practices. Developers benefit from enhanced account protection without impacting the ease of use.

## Timeline & Adoption

This change has been effective since October, and new sign-ins will adopt this by default, promoting safer authentication standards across the board.

Staying informed about such updates enables builders and organizations to adapt security measures proactively.