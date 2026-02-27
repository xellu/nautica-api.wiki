https://github.com/xellu/nautica-api/blob/main/nautica/services/database/xeldb.py

XelDB is designed for lightweight storage (sessions, caching, small internal datasets). It is not intended to replace a full database like MongoDB for large scale or high workloads.

# Features
- Thread-safe operations
- Primary-key lookup (optional)
- ZLib Compression for a bit more efficient storage

# Usage
## Making an Instance
```
myDb = XelDB("users", primary_key="username")
#              ^
#              |
#              |--- Database file path  (without ".xdb" extension)
```
This code will load or create a `users.xdb` file in the root of the project, with primary_key "username". To disable primary keys, set the value to None, or don't define it at all.

Beware, that this creates a instance for the XelDB driver, and a new thread as well. The best practice is to create a file in `src/lib` with the instance defined there. Then just import the instance from there.

## Adding an Item
To create an item you can use the `create(**item)` method. This method returns an internal key `_id`, which can later be used to reference this item
```py
itemId = myDb.create(
    username = "Martin",
    age = 26
) # returns UUID4 hex as string

myDb.create( #or just don't save the _id, if you don't need it.
   username = "Alex",
   age = 15
)
```
All primary keys and _ids must be unique. If you try to create an item with a primary key that's already in use, you'll get a `KeyError`. Likewise, make sure your item is JSON-serializable, any unsupported data types in the item will trigger a `ValueError`
> Note that if you set `_id` in the method call, it will get overwritten.

## Removing an Item
You can effectively delete an item by using 2 methods: `removeById` and `removeByKey`
```py
myDb.removeById(itemId)
# or
myDb.removeByKey("Martin")
```
Both of these method calls return a `bool`, that tells you if the item was removed. Note that it may return False, when the item didn't exist in the first place.

## Getting an Item
You can use 3 methods for getting an item, these are: `getById`, `getByKey` and `getByProp`.
Beware that using `getByProp` is the slowest way, as it scans each item one by one.
```py
myDb.getById(itemId)
myDb.getByKey("Martin")
myDb.getByProp("age", 26) #returns the first item that matches this
```
All of the methods return `None` if the item does not exist. Additionally `getByProp` returns only the first item, that matches the parameters.

## Updating an Item
Unlike the get methods, there are only 2 methods for setting a property: `setById` and `setByKey`, *with setByProp missing*.
All 2 methods return a `bool`, indicating if the item was found and edited.
```py
myDb.setById(itemId, "age", 27) # returns 'True', since this item exists
#              ^       ^     ^
#              |       |     |
#              |       |     |--- New Value
#              |       |--- Property to edit
#              |--- Item ID that you're updating

myDb.setByKey("Adam", "age", 23) # returns 'False', since item with a username 'Adam' does not exist
```

## Filtering
Filter is as slow as `getByProp`, with time complexity of `O(n)`, so expect it to be slow. The filter returns a list of items, which match a certain pattern, defined by a function or a lambda.
```py
def isAdult(item: dict):
   return item["age"] >= 18

adults = myDb.filter(isAdult)
# only returns Martin, since Alex's age is below 18.
```
A Lambda can also be used.

# Method Overview
| Method                     | Time Complexity | Notes    |
|----------------------------|-----------------|----------|
| load()                     | O(n)            | Load database contents from disk into memory. Automatically rebuilds the primary-key index if one is defined.|
| save()                     | O(n)            | Persist the current database state to disk. Data is written atomically using a temporary file. |
| stop()                     | N/A             | Stop the background persistence thread and force a final save. |
| create(**item)             | O(1)            | Insert a new item into the database. |
| filter(func)               | O(n)            | Filter items using a predicate function. |
| getByProp(property, value) | O(n)            | Retrieve the first item where a property matches a value. (linear scan) |
| getById(itemId)            | O(1)            | Retrieve an item by its internal `_id`. |
| setById(itemId, property, value) | O(1)      | Update a property on an item by `_id`. |
| removeById(itemId)         | O(1)            | Remove an item by `_id`. |
| getByKey(primary_key)      | O(1)            | Retrieve an item using the configured primary key. |
| setByKey(primary_key, ...) | O(1)            | Update an item using the primary key. |
| removeByKey(primary_key)   | O(1)            | Remove an item using the primary key. |

# Limitations
XelDB is designed to be lightweight and simple. It is not a replacement for a full database system. Keep the following limitations in mind:

## In-Memory Storage
- The entire database is loaded into memory
- Large datasets will increase memory usage and may impact performance
- Not suitable for very large collections of data

## Single-Process Design
- XelDB is intended for single-process usage
- Running multiple processes that access the same `.xdb` file may lead to data corruption or race conditions
- It is not designed for distributed environments

## Linear Scans for Some Operations
- `filter()` and `getByProp()` perform linear scans (`O(n)`)
- Performance will degrade as the dataset grows
- For frequent lookups, use a `primary_key` to enable `O(1)` access

## Limited Query Capabilities
- No advanced querying (no joins, indexing beyond primary key, aggregation pipelines, etc.)
- Complex queries should be handled by a full database solution like MongoDB

### Concurrency Scope
- Thread-safe within a single process.
- Does not provide cross-process locking or transaction support.

### Data Type Restrictions
- All stored data must be JSON-serializable.
- Custom Python objects or unsupported types will raise a `ValueError`.