# Runtime clock · 运行时时钟

This original, private demo extension follows the [hi harness plugin API](https://github.com/hi-harness/hi-harness/blob/576d3445c3cfd90e621d2a6424af7451f549c298/docs/developers/plugin.md). The only grant is `http:register`. The desktop page reads `GET /status` on the extension, displays UTC and stops its timer on unmount. It has no runtime dependencies or lifecycle scripts.

The JavaScript in `packages/demo-clock/src/index.js` ships unchanged as `dist/index.js`. To reproduce the archive from the tagged source, run `npm pack --ignore-scripts` in that package using npm 10.9.8. Check the SHA-512 integrity against the catalog lock before using the archive with the isolated demo registry. Never publish it to a public registry.

这是原创演示插件，只注册一个读取当前时间的接口。桌面页显示协调世界时，退出页面时释放定时器。只在本机演示注册表中使用核验过摘要的包，不公开发布。

The demo registry serves the exact archive in `releases/`. The lock uses the approved repository alias `plugins` and a separate source tag `v1.2.3`.
