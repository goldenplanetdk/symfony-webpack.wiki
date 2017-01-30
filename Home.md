Welcome to the symfony-webpack wiki!

Here you can find more detailed info about integration of Webpack into a Symfony application and documentation about specific features of this bundle.

---

Table of Contents
---

- [Introduction](#introduction)
- [Documentation conventions](#documentation-conventions)
- [Webpack](#webpack)
- [Integration details](https://github.com/goldenplanetdk/symfony-webpack/wiki/Integration-details)
- [Configuration](https://github.com/goldenplanetdk/symfony-webpack/wiki/Configuration)
  - [config.yml](https://github.com/goldenplanetdk/symfony-webpack/wiki/config.yml)
  - [webpack-dev-server](https://github.com/goldenplanetdk/symfony-webpack/wiki/webpack-dev-server)
  - [Aliases](https://github.com/goldenplanetdk/symfony-webpack/wiki/Aliases)
- [Stylesheets](https://github.com/goldenplanetdk/symfony-webpack/wiki/Stylesheets)

---

Advanced usage docs:
- [Dashboard Plugin](https://github.com/goldenplanetdk/symfony-webpack/wiki/webpack-dashboard)
- [Increasing memory for node.js](https://github.com/goldenplanetdk/symfony-webpack/wiki/Increasing-memory-for-node.js)
- [Test coverage for this repo](https://github.com/goldenplanetdk/symfony-webpack/wiki/Repository-test-coverage)

---

Introduction
============

This Symfony bundle integrates webpack into a [Symfony](http://symfony.com/) project in a way that minimizes the time required for setup and maintenance.

Both [webpack v1.x](https://webpack.github.io/) and [v2.x](https://webpack.js.org/) are supported. 

Amount of required parameters in Symfony `app/config` is minimized to avoid any issues and give you freedom in the main `webpack.config.js`.

Documentation conventions
===

config.yml
---

In most cases Symfony app configuration is written in `yaml` format hence we reference it simply as `config.yml`.  

symfony-webpack.config.js
---

To distinguish the standard `webpack.config.js`, that is described in webpack documentation, from the one that expects a special `symfonyConfig` object we refer to this script as `symfony-webpack.config.js`.  

Webpack
===

Webpack raised the bar for web performance and developer experience with one tool. It comprises a module bundler (e.g. CommonJS / AMD / ES6 imports) and a task runner (e.g. Grunt, Gulp, Broccoli).

The `symfony-webpack` bundle aims to be a perfect replacement to the well-known and over-limited `assetic` bundle that is still widely used in Symfony projects.
