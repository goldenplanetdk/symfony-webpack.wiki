Here we'll discuss what exactly happens when the `app/console webpack:[compile|watch|devserver]` command is called.

### Asset collection

- Existing `webpack_manifest.json` file (left from previous compilation) is removed
- Collect all data for the main `webpack.config.js` with `WebpackConfigManager->collectAndDump()` and create that file in `app/cache` directory.

  Eventually that file will be excecuted with `webpack`. 

  It requires `webpack.symfony.config.js` and provides the collected data in the `options` object:
    - aliases
    - entry points
    - commons chunk(s)

  Also the `WebpackConfigModel` will have a `cacheContext` property which will contain modification time and an array of collected assets. It is required for caching purposes, to avoid restarting the webpack process

- The `twig` files are parsed with the registered `WebpackTokenParser`

Under the hood `symfony-webpack` uses the `assets-webpack-plugin`. That plugin generates a `webpack_manifest.json` file in `/app/cache` dir. That file has mappings to the compiled file names in the following form:

```
{ 
    [entryPoint]: [compiledFilePath],
    [commonsChunk]: [compiledFilePath],
    [asset]: [compiledFilePath],
}
```

Eventually it is converted to the `webpack_manifest.php` file

### `webpack_manifest.php`

This file contains mappings to the compiled files

### Predictable long term caching with Webpack

https://medium.com/webpack/predictable-long-term-caching-with-webpack-d3eee1d3fa31