# JQuery

The file `public/jquery.min.js` is the slim build of JQuery (`dist/jquery.slim.min.js` from the [jquery](https://www.npmjs.com/package/jquery) npm package). This is injected in the modules `Initialiser`.

The current version is prescribed in `JQueryVersion.VERSION` (so this should be updated if the version is updated).

Note that the slim build excludes the effects and AJAX modules, so the effects methods declared on `JQueryElement` (such as `animate` and `fadeIn`) are not available at runtime.
