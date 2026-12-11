# Updating documents by updateOne and updateMany

[1 - $set operator](#set-operator)

[2 - $ipsert operator](#upsert-operator)


[3 - $push operator](#push)

[4 - updating many](#updating-many)


### $set operator
 The $set operator replaces the value of a field with the specified value, as shown in the following code:

```json
db.podcasts.updateOne(
  {
    _id: ObjectId("5e8f8f8f8f8f8f8f8f8f8f8"),
  },

  {
    $set: {
      subscribers: 98562,
    },
  }
)
```


### upsert
The upsert option creates a new document if no documents match the filtered criteria. 
```json
db.podcasts.updateOne(
  { title: "The Developer Hub" },
  { $set: { topics: ["databases", "MongoDB"] } },
  { upsert: true }
)
```

### $push
The $push operator adds a new value to the hosts array field. Here's an example:

```json
db.podcasts.updateOne(
  { _id: ObjectId("5e8f8f8f8f8f8f8f8f8f8f8") },
  { $push: { hosts: "Nic Raboy" } }
)
```

### $updating many
```json
db.books.updateMany(
  { publishedDate: { $lt: new Date("2019-01-01") } },
  { $set: { status: "LEGACY" } }
)
```
