# Sorting and Limiting Query Results in MongoDB


#### Sorting Results

Syntax:

```json
db.collection.find(<query>).sort(<sort>)
```

// Return data on all music companies, sorted alphabetically from A to Z.
```json
db.companies.find({ category_code: "music" }).sort({ name: 1 });
```

To ensure documents are returned in a consistent order, include a field that contains unique values in the sort. An easy way to do this is to include the _id field in the sort. Here's an example:

// Return data on all music companies, sorted alphabetically from A to Z. Ensure consistent sort order
```json
db.companies.find({ category_code: "music" }).sort({ name: 1, _id: 1 });
```

#### Limiting Results
Use cursor.limit() to specify the maximum number of documents the cursor will return. Within the parentheses of limit(), specify the maximum number of documents to return.

Syntax:

```json
db.companies.find(<query>).limit(<number>)
```
Example:

// Return the three music companies with the highest number of employees. Ensure consistent sort order.
```json
db.companies
  .find({ category_code: "music" })
  .sort({ number_of_employees: -1, _id: 1 })
  .limit(3);
```
