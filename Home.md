Notes for building:

* `yarn install`,
* `brew install closure-compiler`,
* `brew --prefix closure-compiler`,
* `ls $(brew --prefix closure-compiler)/libexec`,
* take note of the full path of the jar file,
* edit `./node_modules/grunt-closure-compiler/tasks/closure-compiler.js`, ~line 36 to read `var command = 'java -jar "' + closurePath + '"';`,
* edit `./Gruntfile.js`, ~line 31 to read `closurePath: '/usr/local/opt/closure-compiler/libexec/closure-compiler-v20170626.jar',`, substituting the noted path from earlier,
* `grunt`,
* build directory will have resulting js file.