## Mongodb code sheets

[1 - Create a new or select a databse](#Create-a-new-or-select-db)


[2 - Show databases](#show-dbs)


[3 - Create new collection](#new-collection)


[4 - Show collections](#show-collections-from-a-specific-database)

[5 - Insert data](#insert-data)

[6 - Find document](#find-document)

[7 - Find many document](#find-many-documents)


[8 - $in Operator](#in-operator)

[9 - Updating document](updating.md)

[10 - Deleting document](deleting.md)

[11 - Comparison operators](comparison_operator.md)

[12 - Logical operators](logical_operator.md)

[13 - find data into a array](elem-match.md)

[14 - Sort and limit numbers of documents](sorting-limiting.md)

[15 - Limit fields using projection](projection.md)

[16 - Counting documents](counting.md)


#### Create a new or select db


```
use new_database;
```

#### show dbs
```
show dbs;
```

#### New collection

```json
--Option 1
db.createCollection(NAME);

--Option 2
db.mi_coleccion.insertOne({ titulo: "Primer registro" })

```

#### Show collections from a specific database

```js
use database;
show collections;
```
#### Insert data
```json
db.grades.insertOne({
  student_id: 654321,
  products: [
    {
      type: "exam",
      score: 90,
    },
    {
      type: "homework",
      score: 59,
    },
    {
      type: "quiz",
      score: 75,
    },
    {
      type: "homework",
      score: 88,
    },
  ],
  class_id: 550,
})
```

#### Insert Many

```json
db.grades.insertMany([
  {
    student_id: 546789,
    products: [
      {
        type: "quiz",
        score: 50,
      },
      {
        type: "homework",
        score: 70,
      },
      {
        type: "quiz",
        score: 66,
      },
      {
        type: "exam",
        score: 70,
      },
    ],
    class_id: 551,
  },
  {
    student_id: 777777,
    products: [
      {
        type: "exam",
        score: 83,
      },
      {
        type: "quiz",
        score: 59,
      },
      {
        type: "quiz",
        score: 72,
      },
      {
        type: "quiz",
        score: 67,
      },
    ],
    class_id: 550,
  },
  {
    student_id: 223344,
    products: [
      {
        type: "exam",
        score: 45,
      },
      {
        type: "homework",
        score: 39,
      },
      {
        type: "quiz",
        score: 40,
      },
      {
        type: "homework",
        score: 88,
      },
    ],
    class_id: 551,
  },
])
```
#### Find document

```json
-- Option 1
db.books.findOne({title: {$eq: "Brave New World"}})

-- Option 2
db.books.findOne({title: "Brave New World"})

```

#### Find many documents

```json
db.books.find({publisher: "MongoDB Press"})
```
#### $in Operator

```json
db.zips.find({ city: { $in: ["PHOENIX", "CHICAGO"] } })
```



