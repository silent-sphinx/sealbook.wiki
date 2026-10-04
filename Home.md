# Sealbook

Documentation for [Sealbook](https://github.com/silent-sphinx/sealbook), a fully
end-to-end encrypted, self-hosted vault for contacts, calendars and notes. The
repository's README covers deploying it; the longer-form documentation lives
here.

- [Threat Model](Threat-Model) — what the server can and cannot do, what it
  learns anyway, and what your password and recovery phrase are each worth. Read
  this before trusting Sealbook with anything.
- [Deployment and configuration](Deployment-and-Configuration) — Docker, TLS,
  environment variables, storage limits, reverse proxies, backups, and running
  from source.
- [Self‐Hosting Sealbook](Self‐Hosting-Sealbook) — putting Sealbook behind
  Tailscale, including why it has to be `tailscale serve --tcp`.
