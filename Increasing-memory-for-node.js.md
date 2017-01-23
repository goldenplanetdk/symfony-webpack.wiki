Configuring memory limit for Node.js applications
---

Webpack is a node.js application. If you are experiencing "heap out of memory" error when running `webpack:compile`
and/or `webpack:dev-server`, try to give more memory for Node.js process:

```yml
golden_planet_webpack:
    bin:
        # same for webpack_dev_server
        webpack:
            executable:
                - node
                - "--max-old-space-size=4096"   # 4GB
                - node_modules/webpack/bin/webpack.js
```

