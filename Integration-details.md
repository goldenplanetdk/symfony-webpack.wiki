As it was mentioned earlier, this bundle focuses on DRY principles. No need to learn two APIs, wrap any webpack configuration with PHP code. 
Provide the minimal required config to this bundle, read [the official documentation](https://webpack.js.org/configuration/) and write your personal webpack configuration to get the job done.

Here's a list of what this bundle does for you:

- scans specified (or all) Symfony Bundle's twig files to find all webpack entry points.
- appends a hash of the asset's full path to the file name. That is useful for entry points with same file names, e.g. multiple `main.js` files, thus there's no need to specify a specific file name for the output (unlike Assetic)
- runs `webpack` to build assets for production or restarts `webpack-dev-server` (that is used for development environment) with updated entry points
- supports hash string in file names for cache busting by using data provided from [assets-webpack-plugin](https://github.com/sporto/assets-webpack-plugin).

List of data that is provided from this Symfony bundle to `symfony-webpack.config.js`:
- **environment**, e.g. `dev` or `prod`
- **entry points** that are collected from twig files
- **custom entry points** for cases when twig is not used or scripts should be included in some non-standard way.
- **aliases**
    - for bundles, e.g. `@AcmeSuperBundle` and `@acme_super`
    - custom ones that needs to be shared between your Symfony app and webpack
- **additional parameters** to `webpack` and `webpack-dev-server`
