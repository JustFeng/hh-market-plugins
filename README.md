# Runtime clock

This original demo extension follows the [hi harness plugin API](https://github.com/hi-harness/hi-harness/blob/576d3445c3cfd90e621d2a6424af7451f549c298/docs/developers/plugin.md). The only grant is `http:register`. The desktop page reads `GET /status` on the extension, displays UTC and stops its timer on unmount. It supports English and Simplified Chinese and has no runtime dependencies or lifecycle scripts.

The JavaScript in `packages/demo-clock/src/index.js` ships unchanged as `dist/index.js`. To reproduce the archive from the tagged source, run `npm pack --ignore-scripts` in that package using npm 10.9.8. Check the SHA-512 integrity against the [catalog lock](items/demo-clock/release.lock.json) before using the archive with the isolated demo registry. Never publish it to a public package registry.

The demo registry serves the exact archive in `releases/`. The lock uses the approved repository alias `plugins` and a separate source tag `v1.2.3`.
