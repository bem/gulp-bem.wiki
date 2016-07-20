## bem-bundle

See https://github.com/bem-sdk/bem-bundle/issues/1

## gulp-bem-src

Using `bem-walk` and `@bem/deps` it should return an ordered stream of required files for a bemjson/bemdecl.

https://github.com/gulp-bem/gulp-bem-src/issues/2
```js
const src = require('gulp-bem-src');

src(sources: String[], decl: Tenorok[], techs: String[], options: {
  config: ?BemConfig,
  techsAliases: ?(Object<String,String[]>),
  // + VFS.src options
  // + Through2 options
}): Stream<Vinyl>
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

// Builder object instance is a key here
const builder = Builder({
  // simple way to pass in custom bemConfig instance
  config: BemConfig(),
  // default (common) levels
  levels: ['common.blocks'],
  // aliases needed to link techs in fs with techs in deps files
  techAliases: {
    // if tech name in deps js mismatch tech name in fs we should link these two names
    // with these we can fetch 'es'-files with templates both template files
    bemhtml: ['bh.js', 'bemhtml.js'],
    js: ['es']
    // ['file.es', 'file.bh.js', 'file.bemhtml.js'] but not 'file.js'
  }
});

// Just read needed bemjsons or bemdecls and build files for them
gulp.src('desktop.bundles/**.bemjson.js')
  // Stream<Vinyl> - will look at common.blocks level

// or read bemjsons and extend Vinyl objects with BEM-oriented data (levels)
gulp.src('desktop.bundles/**.bemjson.js')
  .pipe(bundlifyVinyls({levels: ['desktop.blocks']}))
  // Stream<VinylBundle> - will look at common.blocks and desktop.blocks levels

// or just use fsBundler module to read typical bundles from your folders
fsBundler('desktop.bundles/*', {levels: ['desktop.blocks']})
  // Stream<BemBundle> - will look at common.blocks and desktop.blocks levels

// then use builder object to build files for each bundle in a stream
  .pipe(builder({
    // keys in this object are targets
    // each target should be described with a callback that await for bundle object
    js: bundle =>
      // callback should return a pure vinyl stream (actually it can return anything)
      // making client JS code with templates:
      merge(
        // here we prepending compiled teplates to the rest of js-code
        bundle.src('js').pipe(filter(file => file.tech === 'bemhtml.js')
          // concatting and compiling all bemhtml.js files used in js
          .pipe(concat('all.bemhtml.js')).pipe(bemhtml()),
        // and filtering out the rest of the js stream (any except templates)
        bundle.src('js').pipe(filter(file => file.tech !== 'bemhtml.js'))
      )
      // outgoing streams for each target will be merged to the one as soon as they ready
      .pipe(concat(bundle.name + '.js')),

    // to use styl as css file just put it into 
    css: bundle => bundle.src(['styl', 'css'])
      // filter out case when some of your library has both (file.css with file.styl)
      .pipe(uniq())
      // you can easily transform specific tech with some pipe: styl with gulp-stylus
      .pipe(map({styl: stylus())}))
      .pipe(concat(bundle.name + '.css'))
      .pipe(postcss({ ... })),

     // building all templates for server
    'bemhtml.js': bundle =>
      // also you can get all 'bemhtml.js' files, but remember about dependencies like i18n
      bundle.src(['bemhtml.js']).pipe(filter(file => file.tech === 'bemhtml.js'))
      .pipe(concat(bundle.name + '.bemhtml.js'))
      .pipe(bemhtml()),

    // building html for bemjson
    html: bundle =>
      // to get stream of previously described target just use bundle.target helper
      // you can get another target files (like bemjson.js) too
      gulp.target('bemjson.js').pipe(bemhtml.toHtml(bundle.target('bemhtml.js')))
  }))
  // Stream<Vinyl> of js and css files with paths related to bundle.path

// You can also do some non-trivial stuff with that
// like if you building bundle with many bemjson.js files
gulp.src('desktop.bundles/**.bemjson.js')
  // collecting all decls in one
  .pipe(reduce((res, file) => res.data.concat(bemjsonToDecl(_eval(file)), new File({path: 'bemdecl.js'})))
  .pipe(builder({
    'bemhtml.js': bundle =>
      // also you can get all 'bemhtml.js' files, but remember about dependencies like i18n
      bundle.src(['bemhtml.js']).pipe(filter(file => file.tech === 'bemhtml.js'))
      .pipe(concat(bundle.name + '.bemhtml.js'))
      .pipe(bemhtml()),

    // and then build 
    htmls: bundle => 
      gulp.src('desktop.bundles/**.bemjson.js')
        .pipe(bemhtml.toHtml(bundle.target('bemhtml.js')))
  }))
  // Stream<Vinyl> of js and css files with paths related to bundle.path
```

<!--
// Commented out to reduce noise factor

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
-->

## gulp-bem-bundler-fs

```js
const fsBundler = require('gulp-bem-bundler-fs');

fsBundler('bundles/*', bundle => (bundle.levels = ['yolka-palka.blocks'], bundle)) // Stream<BemBundle>
```
