Aliases are prefixed with an `@` symbol and point to an absolute path. There are special kind of aliases available that point to Symfony bundles.
They work the same in `twig` templates and other required files, e.g. `js`, `css`, `ts`, `less`, `pug`, etc. See some examples in [Requiring assets](#requiring-assets) section.


Default aliases:

- `@root` points to `%kernel.root_dir%/..` (in a usual single-kernel environment it is the root of repository)
- for a Symfony bundle the following aliases are registered:
    - `@AcmeSuperBundle` or `@AcmeSuper` points to the root of the bundle
    - `@acmeSuper` points to `assets` dir under `Resources`, i.e. `@AcmeSuperBundle/Resources/assets`
      (notice the difference in the first lowercase character)
    - *Not implemented yet: `@acmeSuperCustom` may point to any dir under `Resources` e.g. `@AcmeSuperBundle/Resources/public/scripts/shared/modules`*

Additional aliases can be created for other dirs in `Resources`, e.g. `/scripts`, `/public/fonts`, `/public/images`, `/public/styles`. (*Not implmented yet:*)

The default `assets` dir can be changed too. Example:

```yml
webpack:
    aliases:
        bundle_default: scripts       # @acmeSuper will point to @AcmeSuperBundle/Resources/scripts`

        bundle_additional: # Not implemented yet
            fonts: public/fonts       # @acmeSuperFonts => @AcmeSuperBundle/Resources/public/fonts`
            images: public/images
            scripts: scripts
            styles: public/styles 
            angularServices: assets/apps/angular-shared/services 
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

