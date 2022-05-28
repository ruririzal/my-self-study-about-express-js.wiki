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
By default, Mongoose adds an _id property to your schemas.<br>
- You can also add [query helper functions, mirip dengan scope di laravel model](https://mongoosejs.com/docs/guide.html#query-helpers), which are like instance methods but for mongoose queries.<br>
- MongoDB supports [secondary indexes](http://docs.mongodb.org/manual/indexes/). With mongoose, we define these indexes within our ``Schema`` [at the path level or the schema level](https://mongoosejs.com/docs/api.html#schematype_SchemaType-index). Defining indexes at the schema level is necessary when creating [compound indexes](https://docs.mongodb.com/manual/core/index-compound/).<br>
- <b>Virtuals</b> are document properties that you can get and set but that do not get persisted to MongoDB. The getters are useful for formatting or combining fields, while setters are useful for de-composing a single value into multiple values for storage.
- <b>Aliases</b> are a particular type of virtual where the getter and setter seamlessly get and set another property. This is handy for saving network bandwidth, so you can convert a short property name stored in the database into a longer name for code readability.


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

