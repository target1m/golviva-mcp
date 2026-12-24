# Security policy

## Reporting a vulnerability

Email **support@golviva.com** with "SECURITY" in the subject, a description, the affected part (this plugin or
Golviva's connector) and steps to reproduce. Please do not open a public issue for a vulnerability. We aim to
acknowledge reports within a few business days.

## Scope and design

- This plugin is a manifest, one connector address and four skills written in Markdown. It has no code of its own.
- Every tool of the connector is read-only: none of them writes, posts, buys or deletes anything.
- You sign in on Golviva's own page, with Apple or Google. Access is checked on every call, so disconnecting an app
  on your [account page](https://golviva.com/mcp#account) ends its access immediately.

## Supported versions

Only the latest version of this plugin and the current connector are supported.
