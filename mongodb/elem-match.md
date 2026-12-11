## Querying on Array Elements in MongoDB

Find Documents with an Array That Contains a Specified Value

```json
db.accounts.find({ products: "InvestmentFund"})
```

Find a Document by Using the $elemMatch Operator
Use the $elemMatch operator to find all documents that contain the specified subdocument. For example:

```json
db.sales.find({
  items: {
    $elemMatch: { name: "laptop", price: { $gt: 800 }, quantity: { $gte: 1 } },
  },
})
```
