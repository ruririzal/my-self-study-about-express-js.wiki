### Connecting DB
```
const connectDB = async () => {
    try {
        console.log(process.env.MONGO_URI);
        const conn = await mongoose.connect(process.env.MONGO_URI);

        console.log(`MonggoDB Connected : ${conn.connection.host}`);
    } catch (err) {
        console.error(err);
        process.exit(1);
    }
};
```
### Mongoose schema, schema type and Model
By default, Mongoose adds an _id property to your schemas. The type assigned is an ObjectId to coincide with MongoDB's default behavior. Mongoose can't save a document without knowing its _id.<br>
Mongoose will, by default, "minimize" schemas by removing empty objects.<br>
The strict option, (enabled by default), ensures that values passed to our model constructor that were not specified in our schema do not get saved to the db.<br>
- You can also add [query helper functions, mirip dengan scope di laravel model](https://mongoosejs.com/docs/guide.html#query-helpers), which are like instance methods but for mongoose queries.<br>
- MongoDB supports [secondary indexes](http://docs.mongodb.org/manual/indexes/). With mongoose, we define these indexes within our ``Schema`` [at the path level or the schema level](https://mongoosejs.com/docs/api.html#schematype_SchemaType-index). Defining indexes at the schema level is necessary when creating [compound indexes](https://docs.mongodb.com/manual/core/index-compound/).<br>
- <b>Virtuals</b> are document properties that you can get and set but that do not get persisted to MongoDB. The getters are useful for formatting or combining fields, while setters are useful for de-composing a single value into multiple values for storage.
- <b>Aliases</b> are a particular type of virtual where the getter and setter seamlessly get and set another property. This is handy for saving network bandwidth, so you can convert a short property name stored in the database into a longer name for code readability.
- <b>Options</b> Schemas have a few configurable options which can be passed to the constructor or to the set method. Valid options: autoIndex, autoCreate, bufferCommands, bufferTimeoutMS, capped, collection, discriminatorKey, id, _id, minimize, read, writeConcern, shardKey, strict, strictQuery, toJSON, toObject, typeKey, validateBeforeSave, versionKey, optimisticConcurrency, collation, timeseries, selectPopulatedPaths, skipVersioning, timestamps, storeSubdocValidationError
- Discriminators are a schema inheritance mechanism. They enable you to have multiple models with overlapping schemas on top of the same underlying MongoDB collection. <br>
Suppose you wanted to track different types of events in a single collection. Every event will have a timestamp, but events that represent clicked links should have a URL.

- https://mongoosejs.com/docs/schematypes.html
```
const UserSchema = new mongoose.Schema({
  googleId: {
    type: String,
    required: true,
  },
  firstName: {
    type: String,
    required: true,
  },
  lastName: {
    type: String,
    required: true,
  },
});

// NOTE: methods must be added to the schema before compiling it with mongoose.model()
// NOTE: Do not declare "methods" and "statics functions" using ES6 arrow functions (=>). Arrow functions explicitly prevent binding this, so the above examples will not work because of the value of this.

UserSchema.methods.getFullName = function() {
  if(this.firstName && this.lastName){
    return this.firstName + ' ' + this.lastName;
  }else if(this.firstName){
    return this.firstName;
  }else if(this.lastName){
    return this.lastName;
  }else{
    return 'No Name';
  }
};

// compiling schema into a Model
module.exports = mongoose.model('User', UserSchema);
```
### Production optimization
- Creating indexes automatically is great for development and test environments. But index builds can also create significant load on your production database. manage indexes carefully in production. https://mongoosejs.com/docs/guide.html#autoIndex
- Like autoIndex, autoCreate is helpful for development and test environments, but you may want to disable it for production to avoid unnecessary database calls.

