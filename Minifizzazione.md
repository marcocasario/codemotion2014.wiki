Creare il file Gruntfile.js

```
module.exports = function(grunt) {

  // Project configuration.
  grunt.initConfig({
    pkg: grunt.file.readJSON('package.json'),
    uglify: {
      build: {
        src: 'js/*.js',
        dest: 'build/<%= pkg.name %>.min.js'
      }
    }
  });

  // Load the plugin that provides the "uglify" task.
  grunt.loadNpmTasks('grunt-contrib-uglify');

  // Default task(s).
  grunt.registerTask('default', ['uglify']);

};
```


lanciare da command line il comando:
```
# npm init
```
In questo modo avremo un nostro file: package.js

A questo punto possiamo installare tutti i pacchetti necessari:

```
npm install grunt-contrib-uglify
```


