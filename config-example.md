```js
import BEM from 'gulp-bem';
import lazypipe from 'lazypipe';
import postcss from 'gulp-postcss';
import babel from 'gulp-babel';
import concat from 'gulp-concat';

let cssCompiler = lazypipe()
    .pipe(postcss());

let jsCompiler = lazypipe()
    .pipe(babel());

let bem = new BEM({
    levels: {
        'lib/bem-core/common.blocks': { scheme: 'nested' },
        'lib/bem-core/desktop.blocks': { scheme: 'nested' },
        'common.blocks': { scheme: 'flat' },
        'desktop.blocks': { scheme: 'flat' },
        'examples.blocks': { scheme: 'flat' }
    },
    compilers: {
        js: jsCompiler,
        css: cssCompiler
    }
});

let commonOpts = {
    levels: ['*common.blocks', '*desktop.blocks'],
    decl: 'desktop.pages/<page>/<page>.bemdecl.js',
};

gulp.task('build pages', () => {
    bem.src(Object.assign({}, commonOpts, {tech: 'styl'}))
        .pipe(cssCompiler)
        .pipe(concat('<page>.css'))
        .pipe(bem.dest('pages/'));

    bem.src(Object.assign({}, commonOpts, {tech: 'js'}))
        .pipe(jsCompiler)
        .pipe(concat('<page>.js'))
        .pipe(bem.dest('pages/'));
});

gulp.task('build examples', () => {
    bem.src(Object.assign({}, commonOpts, {levels: ['*.blocks'], tech: 'styl'}))
        .pipe(cssCompiler)
        .pipe(concat('<page>.css'))
        .pipe(bem.dest('pages/'));

    bem.src(Object.assign({}, commonOpts, {levels: ['*.blocks'], tech: 'js'}))
        .pipe(jsCompiler)
        .pipe(concat('<page>.js'))
        .pipe(bem.dest('pages/'));
});
```