```yml
golden_planet_webpack:

    # this configures providers which gives all entry points
    # you can create your own type if you need to provide entry points in any other way
    asset_providers:    # if you overwrite this, be sure to explicitly provide default configuration if needed
        -
            type:     twig_bundles  # analyses twig templates inside given bundles
            resource: [ApplicationBundle] # leave empty for all the bundles (including vendor)
        -
            type:     twig_directory # analyses twig templates inside given directory
            resource: %kernel.root_dir%/Resources/views

    twig:
        suppress_errors:      true              # whether files not found or twig parse errors should be ignored
                                                # defaults to true in dev environment
                                                # defaults to "ignore_unkwowns" in prod - this option ignores
                                                #     unknown functions etc., but fails on syntax errors
                                                # set to false to always fail on any twig error

    config:
        path:                 '%kernel.root_dir%/config/webpack.config.js'
        parameters:           []        # additional parameters passed to webpack config file
                                        # see the default symfony.webpack.config.js how they are used:
                                        # - outputPath is an absolute path to the publicly available assets
                                        #   usually it is the "web" directory
                                        #   by default it's pointed to "%kernel.root_dir%/.."
                                        # - compiledDirName overrides the default "/compiled/" dir
                                        # - the customDevServerHost can override the default localhost:8080
                                        #   with an IP of the VM (where the app is actually running)

    aliases:                            # allows to set aliases inside require() in your JS files

        register_bundles:               # defaults to all bundles
            - ApplicationBundle
            - AnyOtherBundle

        path_in_bundle:       /Resources/assets     # this means that require('@acme_hello/a.js')
                                                    # will include something like
                                                    # src/Acme/Bundles/AcmeHelloBundle/Resources/assets/a.js
                                                    # see "Aliases" for more information

        additional:           []            # provide any other aliases, prefix (@) is always added automatically

    bin:

        webpack:
            executable: # how maba:webpack:compile executes webpack
                        # should be array, for example [webpack]
                - node
                - node_modules/webpack/bin/webpack.js
            tty_prefix: []              # prefix for command, only in TTY mode
            arguments:            []    # additional parameters to pass to webpack
                                        # --config with configuration path is always passed

        dev_server:
            executable: # how maba:webpack:dev-server executes webpack-dev-server
                - node
                - node_modules/webpack-dev-server/bin/webpack-dev-server.js
            tty_prefix: # prefix for command, only in TTY mode. Set to [] to disable dashboard
                - node
                - node_modules/webpack-dashboard/bin/webpack-dashboard.js
                - "--"
            arguments:  # additional parameters to pass to webpack-dev-server; these are default ones
                - --hot
                - --history-api-fallback
                - --inline

        disable_tty: false      # disables TTY setting. Defaults to false in dev environment, true in others.
                                # TTY is needed to run dashboard and/or to display colors, but does not work
                                # in some environments like AWS

    working_dir: '%dir.repo%'         # this advanced option is useful for Symfony apps that are 
                                      # located in a descendant directory e.g. repo/core/symfony/app
    cache_dir: '%dir.user.app%/cache' # this advanced option is useful for Symfony apps that have
                                      # multiple kernels, e.g. app/backend and app/frontend
```