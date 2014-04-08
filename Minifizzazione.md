Creare il file Gruntfile.js

```
module.exports = function(grunt) {

  // Project configuration.
  grunt.initConfig({
    pkg: grunt.file.readJSON('package.json'),
    uglify: {
      common: {
        src: ['js/loadLibrary.js', 'js/plugins.js', 'js/common.js'],
        dest: 'js/build/common.min.js'
      },
      main: {
        src: ['js/main.js'],
        dest: 'js/build/main.min.js'
      },
      contact: {
        src: ['js/model/ContactModel.js', 'js/view/ContactView.js', 'js/controller/ContactController.js'],
        dest: 'js/build/contact.min.js'
      },
      company: {
        src: ['js/view/CompanyView.js', 'js/controller/CompanyController.js'],
        dest: 'js/build/company.min.js'
      },
      helpdesk: {
        src: ['js/view/HelpDeskView.js', 'js/controller/HelpDeskView.js', 'js/controller/HelpDeskController.js'],
        dest: 'js/build/helpdesk.min.js'
      }
    }
  });

  // Load the plugin that provides the "uglify" task.
  grunt.loadNpmTasks('grunt-contrib-uglify');
  grunt.loadNpmTasks('grunt-contrib-cssmin');
  grunt.loadNpmTasks('grunt-contrib-imagemin');
  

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
npm install grunt-contrib-imagemin --save-dev
npm install grunt-contrib-cssmin --save-dev
```


