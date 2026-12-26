# Dynamic Bot Menu

An independent React demo showing a radial quick-action menu attached to `@bot-avatar/core`. It demonstrates long-press activation, drag-to-select and release-to-run, right-click support, and keyboard navigation without adding React to the Vue Playground.

## Run

From the monorepo root:

```sh
pnpm dev:dynamic-menu    # http://127.0.0.1:5174
pnpm build:dynamic-menu  # apps/dynamic-menu/dist
```

The demo imports the existing Nadeshiko pack and fallback image from `avatars/`. Those character assets remain subject to the non-commercial demo-only terms described in the top-level README; they are not covered by this app's MIT code license.

## License

The menu implementation in this app is licensed under MIT; see [LICENSE](LICENSE). Third-party notices are preserved in [third-party/](third-party/).

Project branch: <https://github.com/taocatawa/bot-avatar/tree/dynamic-bot-menu>
