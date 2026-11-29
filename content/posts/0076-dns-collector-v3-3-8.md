---
title: "DNS-collector v3.3.8: Security Fix and Bugfixes"
summary: "DNS-collector v3.3.8 fixes a moderate security issue in the DNSTap fast decoder, along with other maintenance updates."
date: 2026-11-29T00:00:00+01:00
draft: false
tags: ['dns', 'dns-collector', 'release', 'security']
pin: false
---

# DNS-collector v3.3.8: Security Fix and Bugfixes

I've been working on [DNS-collector](https://github.com/dmachard/DNS-collector) in my spare time for about five years. Whether you're handling a small DNS infrastructure or large volumes of DNS traffic, the project helps make sense of the data and find the details that might otherwise get missed.

Version **3.3.8** is a maintenance release with bug fixes, including an important security fix. It addresses an unauthenticated panic in the DNSTap fast decoder by rejecting protobuf varint lengths that exceed the remaining buffer.

The issue is rated **Moderate**. If you use DNS-collector, please update as soon as possible. Thanks to [@NotAFlightRisk](https://github.com/NotAFlightRisk) for reporting it.

- [Release notes for v3.3.8](https://github.com/dmachard/DNS-collector/releases/tag/v3.3.8)
- [Security advisory GHSA-q93h-3h7f-7cg6](https://github.com/dmachard/DNS-collector/security/advisories/GHSA-q93h-3h7f-7cg6)
- [Project website](https://dmachard.github.io/DNS-collector/)

Thanks to everyone using and contributing to DNS-collector!
