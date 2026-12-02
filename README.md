# Mark Heydon - Profile Site

My About Me Profile pages stuff.

## Viewing locally

### Dev Container / GitHub Codespaces

Open the repo in a Dev Container or Codespace. On create, [`scripts/install-build-tools.sh`](scripts/install-build-tools.sh) installs the same pinned Hugo, Dart Sass, and Go versions as [`.github/workflows/hugo.yml`](.github/workflows/hugo.yml) (see the workflow `env` block and the script defaults).

From the project root:

```bash
hugo server
```

Open the forwarded URL for port 1313 (typically `http://localhost:1313`). Content changes rebuild automatically.

For a static preview of the production build, use `./scripts/invoke-hugo-site.sh preview` (serves on port 8080).

### Docker/Podman (no local Hugo install)

```bash
./scripts/invoke-hugo-site.sh serve
```

Runs a containerized Hugo dev server at `http://localhost:1313`. Also supports `build` (production-parity build to `public/`) and `preview` (build + serve the static output via nginx). Run with `--help` for all options.

### Local Hugo install

For development outside a Dev Container or Codespace:

1. Install [Hugo](https://gohugo.io/installation/) (this site pins 0.171.0 in CI; run `scripts/install-build-tools.sh` in Codespaces or use the Dev Container) and Dart Sass, and ensure both are on your PATH.
2. From the project directory, start the development server:

    ```bash
    hugo server
    ```

3. Open your browser to the URL displayed (typically `http://localhost:1313`).
4. Changes to content files will automatically rebuild and refresh in the browser.

## Theme

The site pulls in the [hugo-profile](https://github.com/gurusabarish/hugo-profile) theme as a [Hugo Module](https://gohugo.io/hugo-modules/), declared under `module.imports` in [hugo.yml](hugo.yml) and pinned via [go.mod](go.mod)/[go.sum](go.sum). There is no `themes/` folder or git submodule. Hugo resolves and caches the module automatically at build time.

To bump to a newer theme commit/release (use the same Hugo version as CI, not the container helper image):

```bash
hugo mod get -u github.com/gurusabarish/hugo-profile
```

`scripts/invoke-hugo-site.sh` still uses `docker.io/hugomods/hugo:0.165.0` for build/serve/preview. That image has not been published for Hugo 0.166.0 and newer; CI and `install-build-tools.sh` install 0.171.0 from GitHub releases instead.

## Custom assets

`assets/scss/custom.scss` and `assets/js/custom.js` are placeholders for future custom styles/scripts processed via Hugo Pipes. They aren't referenced by any layout yet; wire one in by adding a template that calls `resources.Get` (with `resources.ToCSS`/`js.Build` and fingerprinting) and outputs the resulting `<link>`/`<script>` tag.

## License

- **Code and configuration**: [MIT License](LICENSE.md).
- **Content (text, images)**: © Mark Heydon, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
- **Personal content**: You may not copy, modify, or reuse personal content without permission.
