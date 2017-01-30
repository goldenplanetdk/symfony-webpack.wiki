config.yml
---

[Example](https://github.com/goldenplanetdk/symfony-webpack/wiki/config.yml)

symfony-webpack.config.js
---

There are several examples of configurations available. They apply to both `webpack` and `webpack-dev-server`.
The most simple one, that is created with `webpack:setup` command, works with images, `css`, `less`, `sass`, `ts`, `jsx`, `tsx` files out-of-the-box.

`symfony-webpack.config.js` must export a function with a single argument `symfonyConfig` (see examples) and should return a valid webpack config.

[Configuration for `webpack-dev-server`](https://github.com/goldenplanetdk/symfony-webpack/wiki/webpack-dev-server) should be also exported.

webpack-dev-server
---

[Example](https://github.com/goldenplanetdk/symfony-webpack/wiki/webpack-dev-server)

