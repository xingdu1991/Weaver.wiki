## Event Schema
```
var eventSchema = mongoose.Schema({
  name: String,
  date: Date,
  location: String,
  description: String,
  creator: {type: mongoose.Schema.ObjectId, ref:"UserModel"},
  attendees: String,
  collectors: [{type: mongoose.Schema.ObjectId, ref:"UserModel"}],
  dateCreated: {type: Date, default: Date.now}
}, {collections: 'event'});
```

## User Schema
```
var userSchema = mongoose.Schema({
  username: String,
  password: String,
  firstName: String,
  lastName: String,
  email: String,
  postevents: {type: mongoose.Schema.Types.ObjectId, ref: "EventModel"},
  goingevents: {type: mongoose.Schema.Types.ObjectId, ref: "EventModel"},
  dateCreated: {type: Date, default: Date.now}
}, {collections: 'user'});
```