# Patches to the `web` submodule

`web/` is the upstream frontend ([genshen/webConsole](https://github.com/genshen/webConsole)), pinned as a git submodule.
This fork does not maintain its own copy of it. Changes are kept here as patch files instead, and applied on top of the
pinned commit before `yarn build`. The Dockerfile does this, and so does the Build&Release workflow.

| Patch | What it does |
|---|---|
| `web-host-query-param.patch` | `/?host=<ip>` (optional `&user=<name>`) opens the sign-in form with the host (and username) filled in, so that other tools can link to a device. Without `host`, `/` behaves as before. |
| `web-runtime-base-path.patch` | Builds with relative asset paths (`homepage: "."`), and reads the base path from the bundle's own URL at runtime. The same image then works at `/` and behind a reverse proxy under a subpath such as `/ssh/`. `REACT_APP_ROUTER_BASE` and `REACT_APP_API_BASE_URL` still win if set at build time. |

To build locally without Docker: `cd web && git apply ../patches/*.patch && yarn && yarn build`.
To change a patch: apply it, edit the files, then `git -C web diff > patches/<name>.patch` and `git -C web checkout -- .`
