Here we'll discuss what exactly happens when the `app/console webpack:[compile|watch|devserver]` command is called.

- Existing `webpack_manifest.json` file is removed (that was left from previous compilation)
- Dump a 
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