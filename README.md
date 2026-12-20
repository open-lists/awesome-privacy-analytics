# Awesome Privacy Analytics [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Web and product analytics that work without cookies or run on your own server, with the SDKs and tools around them.

![Entries](https://img.shields.io/badge/entries-21-blue) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE)

Belongs here: web and product analytics tools that work without cookies or can be self-hosted, their SDKs and integrations, mobile and desktop clients, and MCP servers or other AI tools that read their data. Does not belong here: advertising and marketing trackers, tools that require a consent banner in their default setup, archived or abandoned projects, and general business intelligence software.

## Contents

- [Hosted Services](#hosted-services)
- [Self-Hosted](#self-hosted)
- [SDKs and Integrations](#sdks-and-integrations)
- [Mobile and Desktop Clients](#mobile-and-desktop-clients)
- [MCP and AI Tools](#mcp-and-ai-tools)

## Hosted Services

Analytics run by the vendor, with no server of your own to maintain.

- [DotRelay](https://katalog.nks-hub.cz/en/entries/dotrelay) - Cookie-less web analytics with a server-side Meta and TikTok conversion relay and an MCP server for querying traffic. · [web](https://dotrelay.app/)
- [Fathom Analytics](https://katalog.nks-hub.cz/en/entries/fathom-analytics) - Hosted website analytics from a Canadian company that works without cookies and needs no consent banner. · [web](https://usefathom.com/)
- [Pirsch](https://katalog.nks-hub.cz/en/entries/pirsch) - Cookie-free web analytics made and hosted in Germany, built on an open-source Go library for server-side tracking. · [web](https://pirsch.io/) · [repo](https://github.com/pirsch-analytics/pirsch) ![stars](https://img.shields.io/github/stars/pirsch-analytics/pirsch?style=flat)
- [Simple Analytics](https://katalog.nks-hub.cz/en/entries/simple-analytics) - EU-hosted website analytics that sets no cookies and stores no personal data or visitor identifiers. · [web](https://www.simpleanalytics.com/)

## Self-Hosted

Analytics platforms you can install on your own infrastructure.

- [Ackee](https://katalog.nks-hub.cz/en/entries/ackee) - Self-hosted analytics tool built on Node.js that shows anonymized visitor statistics in a minimal dashboard. · [web](https://ackee.electerious.com/) · [repo](https://github.com/electerious/Ackee) ![stars](https://img.shields.io/github/stars/electerious/Ackee?style=flat)
- [GoatCounter](https://katalog.nks-hub.cz/en/entries/goatcounter) - Web statistics that count visits without cookies or stored personal data, offered as a donation-supported hosted service or a self-hosted app. · [web](https://www.goatcounter.com/) · [repo](https://github.com/arp242/goatcounter) ![stars](https://img.shields.io/github/stars/arp242/goatcounter?style=flat)
- [Matomo](https://katalog.nks-hub.cz/en/entries/matomo) - PHP analytics platform that keeps all visitor data on your own server and offers a cookieless tracking mode. · [web](https://matomo.org/) · [repo](https://github.com/matomo-org/matomo) ![stars](https://img.shields.io/github/stars/matomo-org/matomo?style=flat)
- [OpenPanel](https://katalog.nks-hub.cz/en/entries/openpanel) - Web and product analytics platform built as an open-source alternative to Mixpanel, with optional self-hosting. · [web](https://openpanel.dev/) · [repo](https://github.com/Openpanel-dev/openpanel) ![stars](https://img.shields.io/github/stars/Openpanel-dev/openpanel?style=flat)
- [Plausible Analytics](https://katalog.nks-hub.cz/en/entries/plausible-analytics) - Web analytics without cookies that shows all reports on one page, available as a cloud service or a self-hosted Community Edition. · [web](https://plausible.io/) · [repo](https://github.com/plausible/analytics) ![stars](https://img.shields.io/github/stars/plausible/analytics?style=flat)
- [PostHog](https://katalog.nks-hub.cz/en/entries/posthog) - Product analytics suite with session replay, feature flags and experiments that can be self-hosted. · [web](https://posthog.com/) · [repo](https://github.com/PostHog/posthog) ![stars](https://img.shields.io/github/stars/PostHog/posthog?style=flat)
- [Rybbit](https://katalog.nks-hub.cz/en/entries/rybbit) - Cookieless web analytics with session replay, funnels, goals and error tracking, available as an EU-hosted cloud or self-hosted. · [web](https://rybbit.com/) · [repo](https://github.com/rybbit-io/rybbit) ![stars](https://img.shields.io/github/stars/rybbit-io/rybbit?style=flat)
- [Swetrix](https://katalog.nks-hub.cz/en/entries/swetrix) - Cookieless web analytics with built-in error tracking and performance monitoring, available as a cloud service or self-hosted. · [web](https://swetrix.com/) · [repo](https://github.com/Swetrix/swetrix) ![stars](https://img.shields.io/github/stars/Swetrix/swetrix?style=flat)
- [Umami](https://katalog.nks-hub.cz/en/entries/umami) - Web analytics platform that tracks page views and custom events without cookies and can run on your own server. · [web](https://umami.is/) · [repo](https://github.com/umami-software/umami) ![stars](https://img.shields.io/github/stars/umami-software/umami?style=flat)

## SDKs and Integrations

Libraries that send events to these platforms from apps and frameworks.

- [@nks-hub/rybbit-ts](https://katalog.nks-hub.cz/en/entries/nks-hub-rybbit-ts) - TypeScript SDK for Rybbit Analytics with typed GA4-compatible events, a Google Tag Manager bridge and an event queue. · [web](https://www.npmjs.com/package/@nks-hub/rybbit-ts) · [repo](https://github.com/nks-hub/rybbit-ts) ![stars](https://img.shields.io/github/stars/nks-hub/rybbit-ts?style=flat)
- [next-plausible](https://katalog.nks-hub.cz/en/entries/next-plausible) - Next.js integration for Plausible Analytics that adds the tracking script, custom events and a proxy for the script. · [web](https://next-plausible.vercel.app/) · [repo](https://github.com/4lejandrito/next-plausible) ![stars](https://img.shields.io/github/stars/4lejandrito/next-plausible?style=flat)
- [Rybbit Flutter SDK](https://katalog.nks-hub.cz/en/entries/rybbit-flutter-sdk) - Flutter SDK for Rybbit Analytics that tracks screen views, events and errors and keeps a persistent offline queue. · [web](https://nks-hub.cz/reference/repo-rybbit-flutter-sdk) · [repo](https://github.com/nks-hub/rybbit-flutter-sdk) ![stars](https://img.shields.io/github/stars/nks-hub/rybbit-flutter-sdk?style=flat)

## Mobile and Desktop Clients

Apps for reading your statistics outside the browser.

- [Matomo Mobile](https://katalog.nks-hub.cz/en/entries/matomo-mobile) - Official Matomo app for Android and iOS phones and tablets that shows reports from your Matomo instance. · [web](https://matomo.org/mobile/) · [repo](https://github.com/matomo-org/matomo-mobile-2) ![stars](https://img.shields.io/github/stars/matomo-org/matomo-mobile-2?style=flat)
- [Rybbit Mobile](https://katalog.nks-hub.cz/en/entries/rybbit-mobile) - Unofficial Android and iOS client for Rybbit that shows traffic, sessions, events, errors, goals and site performance. · [web](https://nks-hub.cz/reference/repo-rybbit-app) · [repo](https://github.com/nks-hub/rybbit-app) ![stars](https://img.shields.io/github/stars/nks-hub/rybbit-app?style=flat)

## MCP and AI Tools

MCP servers that let AI assistants query analytics data.

- [Plausible MCP](https://katalog.nks-hub.cz/en/entries/plausible-mcp) - Official remote MCP server that lets AI assistants sign in with OAuth and answer questions from your Plausible stats. · [web](https://plausible.io/docs/mcp)
- [Rybbit MCP](https://katalog.nks-hub.cz/en/entries/rybbit-mcp) - Lets MCP clients query Rybbit Analytics for traffic statistics, sessions, users, errors, funnels, goals and performance metrics. · [web](https://nks-hub.cz/reference/repo-rybbit-mcp) · [repo](https://github.com/nks-hub/rybbit-mcp) ![stars](https://img.shields.io/github/stars/nks-hub/rybbit-mcp?style=flat)
- [Umami MCP Server](https://katalog.nks-hub.cz/en/entries/umami-mcp-server) - MCP server written in Go that connects Claude Desktop, Cursor and other MCP clients to Umami analytics. · [web](https://umami-mcp.macawls.dev/) · [repo](https://github.com/Macawls/umami-mcp-server) ![stars](https://img.shields.io/github/stars/Macawls/umami-mcp-server?style=flat)

## Contributing

One project is one JSON file in `entries/`. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to propose one, and [AGENTS.md](AGENTS.md) holds the file format and the rules for people and coding agents.
This README is generated after every merge, so changes made to it by hand are overwritten.

Every entry is also published in the [NKS Hub catalog](https://katalog.nks-hub.cz), and each project name above links to its catalog page.

The list data is dedicated to the public domain under CC0 1.0. Icons and images belong to their projects; CC0 does not cover them.
