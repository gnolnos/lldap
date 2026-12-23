# Vietnamese build — deploy notes

This branch (`deploy-vi`) is the **deployment** branch of the fork. It carries the
Vietnamese translation from the pull request
[lldap#1583](https://github.com/lldap/lldap/pull/1583) plus two fork-only files that
never appear in the upstream PR:

- `.github/workflows/publish-vi-image.yml` — builds the repository `Dockerfile`
  (server + tools + wasm frontend, all from source) and pushes the result to ghcr.
- `Dockerfile` — adds the runtime user and a writable `/data`, so the image boots
  like the release images do.

## Images

```
ghcr.io/gnolnos/lldap:vi              # latest build of this branch
ghcr.io/gnolnos/lldap:vi-YYYYMMDD     # dated build
ghcr.io/gnolnos/lldap:vi-sha-<short>  # one tag per commit
```

AMD64 only — built on a native runner, no QEMU. Add `linux/arm64` to
`platforms:` in the workflow if an ARM host is needed (expect a much longer build,
the whole Rust workspace compiles under emulation).

## Run it

```yaml
services:
  lldap:
    image: ghcr.io/gnolnos/lldap:vi
    container_name: lldap
    restart: unless-stopped
    ports:
      - "3890:3890"   # LDAP
      - "17170:17170" # web UI + API
    volumes:
      - lldap_data:/data
    environment:
      LLDAP_JWT_SECRET: "change-me"
      LLDAP_LDAP_USER_PASS: "change-me-too"
      LLDAP_LDAP_BASE_DN: "dc=example,dc=com"
      LLDAP_HTTP_URL: "http://lldap.example.com:17170"

volumes:
  lldap_data:
```

The interface follows the browser language; the selector in the top bar
(English / Tiếng Việt) overrides it and stores the choice in the `lang` cookie.
Deployments that should default to Vietnamese can send
`Set-Cookie: lang=vi` from their reverse proxy, or leave the browser in Vietnamese.

## Rebuild

Push any change to `deploy-vi`, or run the workflow manually
(*Actions → Publish Vietnamese image → Run workflow*). Docs-only pushes are
ignored. When upstream releases a new version, merge `upstream/main` into this
branch and push; the workflow rebuilds with the same translations on top.
