# Ovi Duty Packs

Create, inspect, validate, and share reusable AI-agent responsibilities. A pack contains a plain-language duty, suggested schedule, capability declarations, approval boundary, run budget, prohibitions, and expected evidence.

**Nothing executes.** Importing a pack never starts a schedule, grants tools, contacts a runtime, or sends a message. Do not put credentials, chat histories, personal data, or private memory in a pack. Storage is local to the browser; there is no backend, telemetry, or account.

## Try it

From this directory:

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open http://127.0.0.1:4173. (Python 3 is required.) The app is static and uses browser localStorage. For file:// mode, imports may work but browser storage / module rules vary; use localhost.

## Use

- Adapt one of three included example duties.
- Save to this browser, review the exact permissions and expected proof, and inspect a best-effort portability mapping for Hermes and OpenClaw.
- Export a versioned `.ovi-duty.json` file or import one for review. Imports receive a new local ID and are never activated.
- Delete a local pack from My packs.

Portability is guidance, not an installer. Runtime docs and local configurations change; verify before using a pack. The displayed “manual review” means no runtime config is created.

## Schema

See [schema/ovi-duty-pack.schema.json](schema/ovi-duty-pack.schema.json). JSON schema validation is independent of runtime configuration. Only known capability identifiers are accepted. A pack does not define executable code or a tool implementation.

## Development

Requires Node.js 20+ for tests, Python 3 for serving. No runtime dependencies.

```sh
npm test
npm run serve
```

## Upstream references

- [Hermes profiles](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/profiles.md)
- [Hermes cron](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/cron.md)
- [OpenClaw cron](https://github.com/openclaw/openclaw/blob/main/docs/cli/cron.md)
- [OpenClaw portable agent bundle request](https://github.com/openclaw/openclaw/issues/97885)

## Licence

MIT. See [LICENSE](LICENSE).

Free-text fields are not a secret scanner. Review descriptions and instructions before sharing. The export format does not include separately stored credentials, agent memory or chat fields. Unknown capabilities are rejected rather than silently dropped.
