In development environment the [webpack-dev-server](https://webpack.github.io/docs/webpack-dev-server.html) is used to serve and regenerate assets when they are changed. 
It is restarted whenever one of the monitored `twig` template is changed and/or when webpack configuration is changed.

`app/console webpack:dev-server` runs `webpack-dev-server `as a separate process, it listens on `localhost:8080`. 
Options for the `webpack-dev-server` should be added into webpack config under `devServer` key. 
[Check documentation for a list of available options](https://webpack.github.io/docs/webpack-dev-server.html#additional-configuration-options).

By default, assets in development environment are pointed to `http://localhost:8080/compiled/*`.

Configuration
---

This should be added to the webpack config that is returned in `symfony-webpack.config.js`

```js
module.exports = function makeWebpackConfig(symfonyConfig) {
    
    return {
        devServer: {
            hot: true,
            historyApiFallback: true,
            inline: true,,
            host: '0.0.0.0',
            port: 8080,
        }
    };
}
```
