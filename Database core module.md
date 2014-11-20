DB core module introduces interfaces and agreements which allows developers to create one or more database connections in order to store data to permanent storage required by their packages. Core will load (using nodejs **require** function) each and every file located in packages **/server/model/** directory. Order of file loading is defined by the operating system, and function used to read directory is documented in **[nodejs documentation](http://nodejs.org/api/fs.html#fs_fs_readdirsync_path)** more thoroughly. Requiring a file using [nodejs require function](http://nodejs.org/api/globals.html#globals_require) gives developer an option to export some functions or variables of interest to external user of required file. In other words, file will be executed and if developer wants something back from that require call, module.exports variable is used. This very convenient mechanism which allows package developer two possibilities. Let's check them out.

## Execute model file and give nothing back
This approach gives developer an opportunity to do almost whatever he wants. Default Mongo db connection is created at bare beginning of DB core module creation (details about default db configuration will be explained later) and, due to mongoose node module package properties, available by default after each and every **require('mongoose')** call at the model file loading time. Developer can simply implement schemata and create models using mongoose API and those will be available to any piece of software via require('mongoose') call. In order to learn more about how to use mongoose, please read the  [mongoose guide](http://mongoosejs.com/docs/guide.html). So, in this regime, developer is one who is responsible for creating schemata and baking models from them, simply load and forget.

There are several notes one should take into consideration with this regime. Most important draw back of this approach is lack of schemata extension possibilities. Once model is created (please, consult mongoose documentation regarding this issue) there is no way for developer to extend that schema used for model with one more field or method or static or any other property. If a extension option is required for your package, this is not a approach that will suite requirements. Here is a simple example: let's thing about users schema which should store some user information within. So, once model is created within some package, there is no way for developer to install a package which will insert some field in users schema. On the other side, since developer has full control over model file and nothing is given to MEANIO system to take care of, some other database systems can be introduced as well, fully independent of MEANIO platform using nodejs module system which should provide an API to create schemata, models and DB connections and fetch data from appropriate resources later in package execution time.

A typical model file should look like this:
``` javascript
'use strict';

/**
 * Module dependencies.
 */
var mongoose = require('mongoose'),
  Schema = mongoose.Schema;


/**
 * Article Schema
 */
var ArticleSchema = new Schema({
  created: {
    type: Date,
    default: Date.now
  },
  title: {
    type: String,
    required: true,
    trim: true
  },
  content: {
    type: String,
    required: true,
    trim: true
  },
  user: {
    type: Schema.ObjectId,
    ref: 'User'
  }
});

/**
 * Validations
 */
ArticleSchema.path('title').validate(function(title) {
  return !!title;
}, 'Title cannot be blank');

ArticleSchema.path('content').validate(function(content) {
  return !!content;
}, 'Content cannot be blank');


/**
 * methods
 */

ArticleSchema.methods.spacesLessTitle = function () {
  return this.title.replace(/\s/g, '');
};

/**
 * Statics
 */
ArticleSchema.statics.load = function(id, cb) {
  this.findOne({
    _id: id
  }).populate('user', 'name username').exec(cb);
};

mongoose.model('Article', ArticleSchema);
```