# Concept

## bem-bundle

See https://github.com/bem-sdk/bem-bundle/issues/1

## gulp-bem-src

Using `bem-walk` and `@bem/deps` it should return an ordered stream of required files for a bemjson/bemdecl.

```js
const src = require('gulp-bem-src');

src({levels: ['*.blocks'], tech: 'styl'}) // ? Stream<Vinyl>
```

## gulp-bem-bundle-builder

```js
const streamFromArray = require('stream-from-array');
const builder = require('gulp-bem-bundle-builder');
const stylus = require('gulp-stylus');
const babel = require('gulp-babel');
const bemxjst = require('gulp-bem-xjst');
const merge2 = require('merge2');

streamFromArray.obj([
    new BemBundle({
      path: 'path-to/bundle',
      bemdecl: [tenorok, tenorok],
      levels: ['bundle.blocks']
    })
  ]) // Stream<BemBundle>
  .pipe(builder({
    techs: (bundle, src) => {
      return {
        css: src(['css', 'styl']).pipe(concat()).pipe(stylus())
        //? 'bemhtml.js': concat().pipe(bemxjst.bemhtml()),
        js: merge(
          src(['js', 'es']).pipe(concat()).pipe(babel()),
          //? src(['bemhtml.js'])
        ).pipe(concat())
      };
    }
  })) // Stream<Vinyl> of js and css files with paths related to bundle.path
```

## gulp-bem-bundler-fs

```js
const fsBundler = require('gulp-bem-bundler-fs');

fsBundler('bundles/*') // Stream<BemBundle>
```
