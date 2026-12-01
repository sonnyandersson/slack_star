# Authentication — manual test reference

**MCP agents need no manual login.** The MCP server sends its workspace Bearer token, or
uses the trusted local connection where that runtime supports it. A token is workspace-bound;
changing the active workspace does not extend access. No token belongs in a chat or log.

Read the following only for an explicitly authorized manual HTTP test in a runtime known to
provide these endpoints. It is not a fallback when MCP is unavailable; the
[development capability gate](dev-api-reference.md) and shared escalation rule still apply.

## Standalone password session

The standalone `api/docs/auth.php` accepts a password through POST, reports authentication
through GET, and logs out through DELETE. Its password comes from `SPECVIBER_ADMIN_PASSWORD`
(compatible fallback `SPEVI_ADMIN_PASSWORD`). Discover the actual local installation URL and
read the configured test credential without exposing its value.

For a manual PowerShell test, use a `WebRequestSession` and send the login JSON as UTF-8 bytes
with `Content-Type: application/json; charset=utf-8`. Reuse that session and send the explicit
workspace selector on subsequent requests. Do not hardcode example credentials or copy an
unrelated installation's paths.

The standalone password flow is not the hosted SaaS user-login or system-admin flow.
Use the established client flow for that runtime; do not substitute legacy development-login
endpoints or change runtime mode to make a password example work.
