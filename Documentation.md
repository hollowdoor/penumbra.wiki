Welcome to the penumbra wiki docs!

This page is mostly code recipes using [penumbra](https://github.com/hollowdoor/penumbra).

* [Manual Run](#manual_run)

Basic Usage
-----------

### Auto Run

```javascript
var pen = require('penumbra')();

pen.task('ready', function * (){
    console.log('ready to log!');
});
pen.task('log', ['ready'], function * (){
    console.log('log log log every one wants a log!');
});
```

Save that as `log.js` then run it as `node path/to/log.js log`.

The `log` at the end is the task you want to run. If you are unfamiliar with task runners programatic **tasks** are typically like events that listen for an argument on the command line. And sometimes *tasks* are emitted from other *tasks*, or from the program proper.

### <a name="manual_run"></a> Manual Run

Add this code to manually programmatically execute a task:

```javascript
pen.exec('log').then(function(){
    console.log('all done');
});
```

If you run `exec` yourself then the auto execution won't go. Please go to the [Mozilla dev promise docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) to learn more about Promises, or if you need a refresher on them.

### Run a nested task

```javascript
var pen = require('penumbra')();
var fs = require('fs');
pen.task('nested', function * (){
    //If process.argv[3] = 'nested' then something happens here.
    console.log('Okay then?');
    let stuff = yield new Promise(function(resolve, reject){
        fs.readFile('somefile', 'utf8', function(err, str){
            resolve(str);
        });
    });

    console.log('Why are you reading my '+stuff+'?');
});
pen.task('log', ['ready'], function * (){
    console.log('log log log every one wants a log!');
    pen.exec(process.argv[3]);
});
```

Use vinyl-fs to take over the world
-----------------------------------

```javascript
var pen = require('penumbra')();
var map = require('map-stream');
var fs = require('vinyl-fs');

var log = function(file, cb) {
  console.log(file.path);
  cb(null, file);
};
//The original example from the vinyl-fs docs.
//fs.src(['./js/**/*.js', '!./js/vendor/*.js'])
//  .pipe(map(log))
//  .pipe(fs.dest('./output'));

pen.task('vinyl', function * (){
    yield [
        fs.src(['./js/**/*.js', '!./js/vendor/*.js']),
        map(log),
        fs.dest('./output')
    ];
});
```

Multiple browserify build recipe
--------------------------------

Using [file-loop](https://www.npmjs.com/package/file-loop), and assuming the existence of a *dist* directory:

```javascript
var pen = require('penumbra')(),
    finder = require('file-loop'),
    path = require('path'),
    browserify = require('browserify'),
    fs = require('fs');

pen.task('build', function * (){
    var find = yield finder(['*.js'], {ignore: 'build.js'}), file;

    while(file = yield find()){
        console.log('building from '+file.name);
        yield [
            browserify(file.name).bundle(),
            fs.createWriteStream(path.join('dist', file.name))
        ];
    }
});
```

Save the script as **build.js** then run it as `node ./build.js build`.

Handle errors
-------------

Just use a try/catch.

```javascript
pen.task('build', function * (){
    var find = yield finder(['*.js'], {ignore: 'build.js'}), file;
    try{
        while(file = yield find()){
            console.log('building from '+file.name);
            yield [
                browserify(file.name).bundle(),
                fs.createWriteStream(path.join('dist', file.name))
            ];
        }
    }catch(e){
        console.log(e);
    }

});
```

Use browser-sync with penumbra-watch
-----------------------------------

In `penumbra-watch` all `penumbra` tasks are ran before callbacks.

```javascript
var pen = require('penumbra')(),
    browserify = require('browserify'),
    bs = require('browser-sync').create(),
    watch = require('penumbra-watch')(pen),
    fs = require('fs');

pen.task('build', function * (){
    console.log('building');
    try{
        yield [
            browserify(__dirname+'/main.src.js').bundle(),
            fs.createWriteStream('dist/main.js')
        ];

        console.log('build was fine');
    }catch(e){
        console.log(e.message);
    }
});

pen.task('serve', function * (){
    bs.init({server: '.'});
});

pen.task('watch', ['serve'], function * (){
    console.log('watching');
    //The penumbra task 'build' is run first.
    watch('.', bs.reload, 'build');
});

```

If you had saved your file as *tasks.js* in the console you'd run: `node tasks.js watch`
