https://github.com/xellu/nautica-api/blob/main/nautica/services/database/mongo.py

# Features
The `MongoDBWrapper` is, as it's name suggests, a wrapper for MongoDB. It handles connections and provides configuration to the actual `MongoClient`.

## Usage
```py
from nautica.api import MongoDB #The MongoDBWrapper instance

#or alternatively 'from nautica import Core'
#and refer to MongoDB as 'Core.MongoDB'

MongoDB("myservice").users.find_one({"username": "some_value"})
#          ^
#          |
#          |--- Returns `pymongo.database.Database` class
```

The `__call__` method in `MongoDBWrapper` returns a `Database` class from `pymongo.database`, On how to use MongoDB in python, refer to PyMongo docs: https://pymongo.readthedocs.io/en/stable/index.html