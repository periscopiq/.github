# PeriscopIQ

PeriscopIQ is privacy-first product analytics for apps and websites, built on Cloudflare's edge.
It answers product questions (which features are used, where people drop off, how a release is
doing) without building profiles of the people using your app.

> **Status: early access.** The hosted service is being prepared for launch and is not yet
> generally available. SDKs are open source under MIT; package-registry releases (npm, PyPI,
> pub.dev, Maven and others) have not been published yet, so install from these repositories for now (the Go module is tagged v0.1.0).

## Privacy approach

- **Zero-ID by default.** The SDKs send events without user identifiers, device IDs or IP-based
  profiles. Results are aggregate counts.
- **Anonymous Cohort mode (opt-in).** For retention-style questions, an app can opt in to a derived,
  app-scoped pseudonymous hash. It is never a raw user or device ID.
- **Small-count suppression.** Aggregates below a threshold (5 by default) are hidden in results.
- **EU data region.** New organizations default to the EU data region: analytics data at rest
  (rollups, the raw event archive and event queues) uses EU-jurisdiction storage. Some processing
  is not region-bound (for example, Workers run on Cloudflare's global network, and account data
  lives in a global control database). See the documentation for the exact breakdown.

We do not claim certifications or legal compliance status; privacy and legal documents are drafts
pending legal review.

## SDKs

| Platform | Repository |
| --- | --- |
| Swift (iOS, macOS, tvOS, watchOS, visionOS) | [periscopiq-swift](https://github.com/periscopiq/periscopiq-swift) |
| Kotlin (Android) | [periscopiq-kotlin](https://github.com/periscopiq/periscopiq-kotlin) |
| Flutter | [periscopiq-flutter](https://github.com/periscopiq/periscopiq-flutter) |
| React Native | [periscopiq-react-native](https://github.com/periscopiq/periscopiq-react-native) |
| Expo | [periscopiq-expo](https://github.com/periscopiq/periscopiq-expo) |
| Web (browser) | [periscopiq-web](https://github.com/periscopiq/periscopiq-web) |
| Capacitor | [periscopiq-capacitor](https://github.com/periscopiq/periscopiq-capacitor) |
| Electron | [periscopiq-electron](https://github.com/periscopiq/periscopiq-electron) |
| Tauri | [periscopiq-tauri](https://github.com/periscopiq/periscopiq-tauri) |
| Unity | [periscopiq-unity](https://github.com/periscopiq/periscopiq-unity) |
| Godot | [periscopiq-godot](https://github.com/periscopiq/periscopiq-godot) |
| Node.js (server) | [periscopiq-node](https://github.com/periscopiq/periscopiq-node) |
| Python (server) | [periscopiq-python](https://github.com/periscopiq/periscopiq-python) |
| Go (server) | [periscopiq-go](https://github.com/periscopiq/periscopiq-go) |

All SDKs share one event contract and a common conformance suite.

## APIs

- **Ingest API**: batched event ingestion for the SDKs and for servers.
- **Query API**: read aggregate metrics, funnels and breakdowns with scoped API tokens.
- **MCP server**: lets AI assistants query your analytics through the Model Context Protocol.
- **Webhooks and integrations**: outbound alerts (signed webhooks, Slack, Discord, email) and inbound
  revenue events from services such as RevenueCat and App Store Server Notifications.
- **Export**: scheduled exports of aggregate data to your own storage.

Some of these are switched off by default until the service is generally available.
Documentation: [docs.periscopiq.com](https://docs.periscopiq.com).

## Licence

The SDKs are released under the [MIT licence](https://opensource.org/licenses/MIT),
Copyright (c) 2026 PeriscopIQ. The hosted service is proprietary.
