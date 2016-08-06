# Installation

## npm

```bash
$ npm install --save-dev booo
```

## Usage

#### With gulp 
For gulp use [gulp-stylus](https://www.npmjs.com/package/gulp-stylus) and include **Booo** in your ``use``.

Gulpfile example :
```javascript
var gulp = require('gulp');
var stylus = require('gulp-stylus');
var booo = require('booo');

/* Compile stylus */

gulp.task('compile', function() {
    return gulp.src('./css/main.styl')
    .pipe(stylus({ use: booo()}))
    .pipe(gulp.dest('./css'))
});
```

In your stylus file add:

```stylus
@import 'booo'
```
