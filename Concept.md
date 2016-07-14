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

Proposal 2:
```js
  // Stream<BemBundle>
  .pipe(builder((bundle, src, filter) => {
    filter(['styl'], stylus());
    filter(['es'], babel());
    return {
      js: src('js', ['js', 'es']) // Making client JS code with templates
        .pipe(grabTemplates(pipe(concat()).pipe(bemxjst.bemhtml()))) // Can we?
        .pipe(concat()),
      css: src('css', ['css', 'styl']) // CSS. What to do with duplicates?
        .pipe(filterDuplicates())
        .pipe(concat())
        .pipe(postcss(...)),
      'bemhtml.js': src(['bemhtml.js']) // Server templates
        .pipe(concat())
        .pipe(bemxjst.bemhtml())
    };
  }))
  // Stream<Vinyl>
```

Proposal 3:
```js
  src(sourceTechs: String|String[], techsFilter: ?String|String[]): Stream<Vinyl>;

  // Stream<BemBundle>
  .pipe(builder({
    js: (bundle, src) => merge(
        src(['js'], ['js']), // Making client JS code with templates
        src(['js'], ['bemhtml.js']).pipe(concat('all.bemhtml.js')).pipe(bemxjst.bemhtml())
      )
      .pipe(concat(bundle.name + '.js')),
    css: (bundle, src) => src(['styl', 'css']) // CSS. What to do with duplicates?
      .pipe(concat(bundle.name + '.css'))
      .pipe(stylus())
      .pipe(postcss(...)),
    'bemhtml.js': (bundle, src) => src(['bemhtml.js']) // Server templates
      .pipe(concat(bundle.name + '.bemhtml.js'))
      .pipe(bemxjst.bemhtml())
  }))
  // Stream<Vinyl>
```

Proposal 4:
```js
  src(techs: String|String[]): Stream<Vinyl>;

  // Stream<BemBundle>
  .pipe(builder({
src → bundle.src
    js: (bundle, src) => merge(
        src('js').pipe(tech('js')), // Making client JS code with templates
        src('js').pipe(tech('bemhtml.js').pipe(concat('all.bemhtml.js')).pipe(bemxjst.bemhtml())
      )
      .pipe(concat(bundle.name + '.js')),
    css: (bundle, src) => src(['styl', 'css']) // CSS. What to do with duplicates?
      .pipe(concat(bundle.name + '.css'))
      .pipe(stylus())
      .pipe(postcss(...)),
    'bemhtml.js': (bundle, src) => src(['bemhtml.js']) // Server templates
      .pipe(concat(bundle.name + '.bemhtml.js'))
      .pipe(bemxjst.bemhtml())
  }))
  // Stream<Vinyl>
```

## gulp-bem-bundler-fs

```js
const fsBundler = require('gulp-bem-bundler-fs');

fsBundler('bundles/*') // Stream<BemBundle>
```
