Aliases are prefixed with an `@` symbol and point to an absolute path. There are special kind of aliases available that point to Symfony bundles.
They work the same in `twig` templates and other required files, e.g. `js`, `css`, `ts`, `less`, `pug`, etc. See some examples in [Requiring assets](#requiring-assets) section.


Default aliases:

- `@root` points to `%kernel.root_dir%/..` (in a usual single-kernel environment it is the root of repository)
- for a Symfony bundle the following aliases are registered:
    - `@AcmeSuperBundle` points to the root of the bundle
    - `@acme_super` points to `assets` dir under `Resources`, i.e. `@AcmeSuperBundle/Resources/assets`
    - `@acme_super_custom` may point to any dir under `Resources` e.g. `@AcmeSuperBundle/Resources/public/scripts/shared/modules`
    
Additional aliases can be created for other dirs in `Resources`, e.g. `/scripts`, `/public/fonts`, `/public/images`, `/public/styles`. 
The default `assets` dir can be changed too. Example:

```yml
webpack:
    aliases:
        bundle_default: scripts       # @acme_super will point to @AcmeSuperBundle/Resources/scripts`
        bundle_resources:
            fonts: public/fonts       # @acme_super_fonts => @AcmeSuperBundle/Resources/public/fonts`
            images: public/images
            scripts: scripts
            styles: public/styles 
            angular_services: assets/apps/angular-shared/services 
```

Usually aliases should be created within `webpack.confing.js` but there could be cases when they should be shared with Symfony config. 
Custom aliases can be registered in `webpack.aliases.additional` namespace of the `config.yml`:  

```yml
webpack:
    aliases:
        additional:
            npm: %node_modules%
            bower: %bower_components%
            vendor: %symfony_vendor%
```

Inside your JavaScript files:

```js
var _ = require('@npm/lodash');
```

In case of using ES6 module loader:

```js
import _ from '@npm/lodash';
```

