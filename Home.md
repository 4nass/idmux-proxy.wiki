# IdMux Proxy

IdMux Proxy is a small Go reverse proxy. It lets one browser use more than
one active session with the same identity provider (IdP).

The IdP stays unchanged. IdMux stores the selected IdP session in one
encrypted browser cookie and sends only the selected session upstream.

## Read first

- [Getting started](https://github.com/4nass/idmux-proxy/wiki/Getting-started)
- [Configuration](https://github.com/4nass/idmux-proxy/wiki/Configuration)
- [Architecture](https://github.com/4nass/idmux-proxy/wiki/Architecture)
- [Operations](https://github.com/4nass/idmux-proxy/wiki/Operations)
- [Security](https://github.com/4nass/idmux-proxy/wiki/Security)
- [Development](https://github.com/4nass/idmux-proxy/wiki/Development)
- [DevOps & Operations](https://github.com/4nass/idmux-proxy/wiki/DevOps-and-Operations)
- [Contributing](https://github.com/4nass/idmux-proxy/wiki/Contributing)
- [Edit the wiki](https://github.com/4nass/idmux-proxy/wiki/Editing-the-wiki)

## Project status

The secure core is ready for local testing and adapter work. Test IdMux with
the exact IdP version and login flow used by your team before production use.

## Source code

[Open the main repository](https://github.com/4nass/idmux-proxy) for code,
issues, pull requests, releases, and security reports.
