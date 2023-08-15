# Introduction
Welcome back!

Congratulations on finishing your first REST API. We will gradually build our REST API; to prevent restarting the app repeatedly during endpoint testing, we will move our project to a database. But before we move to the next section, here is the complete code for our basic REST API.

***

```python
from flask import Flask, request

app = Flask(__name__)

stores = [
    {
        "name": "Kurro Stores",
        "items": [
            {
                "name": "iMac",
                "price": 37.99
            }
        ]
    }
]


# Get all store data
@app.get("/store")
def get_stores():
    return {"stores": stores}


# Create a new store
@app.post("/store")
def create_store():
    request_data = request.get_json()
    new_store = {"name": request_data["name"], "items": []}
    stores.append(new_store)
    return new_store, 201

# Create item within a store
@app.post("/store/<string:name>/item")
def create_item(name):
    request_data = request.get_json()
    for store in stores:
        if store["name"] == name:
            new_item = {"name": request_data["name"], "price": request_data["price"]}
            store["items"].append(new_item)
            return new_item, 201
    return {"message": "Store not found"}, 404

# Retrieve a specific store
@app.get("/store/<string:name>")
def get_store(name):
    for store in stores:
        if store["name"] == name:
            return store
    return {"message": "Store not found"}, 404

# Retrieve items within a store
@app.get("/store/<string:name>/item")
def get_item_in_store(name):
    for store in stores:
        if store["name"] == name:
            return {"items": store["items"]}
    return {"message": "Store not found"}, 404
```

***

Let's move our project to the database now. Click on this link to access the following section of the tutorial: [Introduction to Docker ](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Introduction-to-Docker/wiki/Introduction-to-Docker)