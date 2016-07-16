## bem-bundle

See https://github.com/bem-sdk/bem-bundle/issues/1

## gulp-bem-src

Using `bem-walk` and `@bem/deps` it should return an ordered stream of required files for a bemjson/bemdecl.

https://github.com/gulp-bem/gulp-bem-src/issues/2
```js
const src = require('gulp-bem-src');

src({
  config: BemConfig,
  sources: String[],
  bemdecl: *,
  techs: String[],
  techsAliases: ?Object<String,String[]>
}): Stream<BemVinyl>

class BemVynil extends Vynil {
  entity: BemEntity
}
```

## gulp-bem-bundle-builder

```js
const Builder = require('gulp-bem-bundle-builder');
const BemConfig = require('bem-config');

const { filter, uniq, map } = require('gulp-bem-util');
const streamFromArray = require('stream-from-array');
const stylus = require('gulp-stylus');
const babel = require('gulp-babel');
const bemhtml = require('gulp-bem-xjst').bemhtml;
const merge2 = require('merge2');

const builder = Builder({config: BemConfig()});

gulp.src('desktop.bundles/**.bemjson.js')
  .pipe(bemjsonToBemdecl()) // Harvest entities from bemjson and mutate Vinyl, store original bemjson
  // Stream<Vinyl>
  .pipe(bundlifyVinyls()) // Extend Vinyl objects with BEM-oriented data (levels)
  // Stream<VinylBundle>
  .pipe(builder({
    js: bundle => merge(
        // Prepending BEMHTML block
        bundle.src('js').pipe(filter({tech: 'bemhtml.js'})
          .pipe(concat('all.bemhtml.js')).pipe(bemhtml()),
        // Making client JS code with templates
        bundle.src('js').pipe(filter({tech: 'js'}))
      )
      .pipe(concat(bundle.name + '.js')),
    css: bundle => bundle.src(['styl', 'css'])
      .pipe(uniq()) // if blocks
      .pipe(map({styl: stylus())}))
      .pipe(concat(bundle.name + '.css'))
      .pipe(postcss({ ... })),
    'bemhtml.js': bundle => bundle.src(['bemhtml.js']) // Server templates
      .pipe(concat(bundle.name + '.bemhtml.js'))
      .pipe(bemhtml()),
    html: bundle => bundle.target('bemhtml.js').apply(bundle.bemjson)
  }))
  // Stream<Vinyl> of js and css files with paths related to bundle.path
```

Proposal 1:
```js
  // Stream<BemBundle>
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
  }))
  // Stream<Vinyl>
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
  bundle.src(techs: String|String[]): Stream<Vinyl>;

  // Stream<BemBundle>
  .pipe(builder({
    js: bundle => merge(
        // Prepending BEMHTML block
        bundle.src('js').pipe(filter({tech: 'bemhtml.js'})
          .pipe(concat('all.bemhtml.js')).pipe(bemhtml()),
        // Making client JS code with templates
        bundle.src('js').pipe(filter({tech: 'js'}))
      )
      .pipe(concat(bundle.name + '.js')),
    css: bundle => bundle.src(['styl', 'css'])
      .pipe(uniq()) // if blocks
      .pipe(map({styl: stylus())}))
      .pipe(concat(bundle.name + '.css'))
      .pipe(postcss({ ... })),
    'bemhtml.js': bundle => bundle.src(['bemhtml.js']) // Server templates
      .pipe(concat(bundle.name + '.bemhtml.js'))
      .pipe(bemhtml())
  }))
  // Stream<Vinyl> of js and css files with paths related to bundle.path
```

Proposal 5:
```
gulp.src('desktop.bundles/**.bemjson.js')
  .pipe(bemjsonToBemdecl()) // Harvest entities from bemjson and mutate Vinyl, store original bemjson
  // Stream<Vinyl>
  .pipe(bundlifyVinyls()) // Extend Vinyl objects with BEM-oriented data (levels)
  // Stream<VinylBundle>
  .pipe(builder({
    js: bundle => merge(
        // Prepending BEMHTML block
        bundle.src('js').pipe(filter({tech: 'bemhtml.js'})
          .pipe(concat('all.bemhtml.js')).pipe(bemhtml()),
        // Making client JS code with templates
        bundle.src('js').pipe(filter({tech: 'js'}))
      )
      .pipe(concat(bundle.name + '.js')),
    css: bundle => bundle.src(['styl', 'css'])
      .pipe(uniq()) // if blocks
      .pipe(map({styl: stylus())}))
      .pipe(concat(bundle.name + '.css'))
      .pipe(postcss({ ... })),
    'bemhtml.js': bundle => bundle.src(['bemhtml.js']) // Server templates
      .pipe(concat(bundle.name + '.bemhtml.js'))
      .pipe(bemhtml()),
    html: bundle => bundle.target('bemhtml.js').apply(bundle.bemjson)
  }))
  // Stream<Vinyl> of js and css files with paths related to bundle.path
```

## gulp-bem-bundler-fs

```js
const fsBundler = require('gulp-bem-bundler-fs');

fsBundler('bundles/*') // Stream<BemBundle>
```
