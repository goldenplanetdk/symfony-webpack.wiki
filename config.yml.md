# Defaults

```yml
golden_planet_webpack:

    cache_dir: '%dir.user.app%/cache'

    enabled_bundles: ~

    twig:
        additional_directories:
            - %kernel.root_dir%/Resources/partials
        suppress_errors:  true

    config:
        path:        '%kernel.root_dir%/config/webpack.config.js'
        parameters:  []

    aliases:
        path_in_bundle: /Resources/assets
        additional:     []

    bin:
        working_directory: '%dir.repo%' 

        webpack:
            executable:
                - node
                - node_modules/webpack/bin/webpack.js
            arguments: []

        dev_server:
            executable:
                - node
                - node_modules/webpack-dev-server/bin/webpack-dev-server.js
            arguments:
                - --hot
                - --history-api-fallback
                - --inline

        disable_tty: false

    dashboard:
        enabled: dev_server
        executable:
            - node_modules/.bin/webpack-dashboard
```

# `cache_dir`
This advanced option is useful for Symfony apps that have multiple kernels, e.g. `app/backend` and `app/frontend`

# `enabled_bundles`
Analyses twig templates inside given bundles to find entry points
Leave empty to parse twig templates in all bundles (including vendor)

Example:
```yml
    enabled_bundles:
        - BackendBundle
        - FrontendBundle
```

# `twig`
### `twig.suppress_errors`
Whether files not found or twig parse errors should be ignored
- defaults to `true` in dev environment
- defaults to `ignore_unkwowns` in prod - this option ignores unknown functions etc., but fails on syntax errors

Set this to `false` to always fail on any twig error

# `config`
Additional parameters passed to webpack config file.
See the default `webpack.symfony.config.js` how they are used:
- outputPath is an absolute path to the publicly available assets. Usually it is the `web/` directory. By default it's pointed to `%kernel.root_dir%/..`
- publicCompiled overrides the default `/compiled/` dir
- the devServerHost can override the default `localhost:8080` with an IP of the VM (where the app is actually running)

# `aliases`
This setting allows to set aliases inside require() in your JS files

### `aliases.path_in_bundle`
This means that `require('@acmeHello/a.js')` will include something like
```
src/Acme/Bundles/AcmeHelloBundle/Resources/assets/a.js
```
See [`aliases`](aliases) section for more information

### `aliases.additional`
Provide any other aliases, prefix (@) is always added automatically

# `bin`
### `bin.working_directory`
This advanced option is useful for Symfony apps that are located in a descendant directory e.g. `repo/core/symfony/app`

### `bin.webpack.executable`
How `webpack:compile` executes webpack. Should be an array e.g. `[webpack]`

### `bin.webpack.arguments`
Additional parameters to pass to webpack `--config` with configuration path is always passed

## `bin.dev_server`
`app/console webpack:dev-server` runs `webpack-dev-server` as a separate process, it listens on `localhost:8080`. By default, assets in development environment are pointed to `//localhost:8080/compiled/*`

If you run this command inside VM, docker container etc., configure `golden_planet_webpack.config.parameters.dev_server_public_path` to use correct host. 

Also, as `dev-server` listens only to `localhost` connections by default, add this to configuration:
```yml
    bin:
        dev_server:
            arguments:
                - --hot                     # these are default options - leave them if needed
                - --history-api-fallback
                - --inline
                - --host                    # let's add host option
                - 0.0.0.0                   # each line is escaped, so option comes in it's own line
                - --public                  # this is also needed from webpack-dev-server 2.4.3
                - dev-server-host.dev:8080  # change to whatever host you are using
    config:
        parameters:                         # this is where the assets will be loaded from
            dev_server_public_path: //dev-server-host.dev:8080/compiled/
            dev_server: {}                  # any additional parameters to pass to `devServer` configuration
```
If you need to provide different port, be sure to put `--port` and the port itself into separate lines.

When compiling assets with `webpack-dev-server`, `webpack-dashboard` is used for more user-friendly experience. You can disable it by setting `tty_prefix` option to `[]`. You can also remove `DashboardPlugin` in such case from `webpack.symfony.config.js`

### `bin.dev_server.executable`
How `webpack:dev-server` executes `webpack-dev-server`

### `bin.dev_server.arguments`
Additional parameters to pass to webpack-dev-server; these are default ones

### `bin.disable_tty`
Disables TTY setting. Defaults to false in dev environment, true in others. TTY is needed to run dashboard and/or to display colors, but does not work in some environments like AWS

# `dashboard`
Configuration for dashboard plugin - only works when TTY available

### `dashboard.enabled`
`always` for both compile and dev-server, `false` to disable