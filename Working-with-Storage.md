[[Home]](https://github.com/Bapquad/element5/wiki/) > **Working with Storage**
> *This content we learn how to work with data storage in Element5JS API.*

*element5js* allow you open data storage with following types:
* Cookie
* SessionStorage
* LocalStorage
* IndexDB

## Storing Data with Cookie
### Open the datastorage
First you need to open the data storage by using
```javascript
let ds = store5.open("cookie_ds");
```
### Create the data item
Next, we need to create the data item.
```javascript
ds.private("name", "John", 24*60*60);
```
The data has expire period is 1 day.
### Get the record object
We can retrieve the record item by using
```javascript
let record = ds.private("name");
```
Then, we can get the record value.
```javascript
$("#wrapper").text("Name: " + record.getValue());
```
## Storing Data with SessionStorage
### Open the datastorage
First you need to open the data storage by using
```javascript
let ds = store5.open("session_ds");
```
### Create the data item
Next, we need to create the data item.
```javascript
ds.private("name", "John");
```
### Get the record object
We can retrieve the record item by using
```javascript
let record = ds.private("name");
```
Then, we can get the record value.
```javascript
$("#wrapper").text("Name: " + record.getValue());
```
## Storing Data with LocalStorage
### Open the datastorage
First you need to open the data storage by using
```javascript
let ds = store5.open("local_ds");
```
### Create the data item
Next, we need to create the data item.
```javascript
ds.private("name", "John");
```
### Get the record object
We can retrieve the record item by using
```javascript
let record = ds.private("name");
```
Then, we can get the record value.
```javascript
$("#wrapper").text("Name: " + record.getValue());
```
## Storing Data with IndexDB
### Create the data schema
Like as data storage in a back-end server, we need to setup a schema.
```javascript
let score = {
  name: "scores",
  primaryKey: "id", 
  active: true, 
  autoIncrement: true, 
  fields: [
    {
      name: "score",
      data: ["playerName", "score"],
      type: {"unique" : true}
    },
  ],
};
```
### Open a connection to data storage
We would open a data storage connection in order to store data into indexedDB.
```javascript
let store = store5.open("indexed_db", "TestApp", "2");
```
When the connection meet an error, we need to handle the error problems.
```javascript
store.failure = (e) => {
  $("#wrapper").text(e.error);
}
```
Or when the connection is successful, we could add, get and update the data.
```javascript
store.success = (e) => { 
  if(store.database.table('scores')) 
  {
    let item = {
      playerName: "Walk dog", 
      score: 1000
    };
    store.database.table('scores').add(item);
    store.database.table('scores').update({score:1100}, 1);
  } 
};
```