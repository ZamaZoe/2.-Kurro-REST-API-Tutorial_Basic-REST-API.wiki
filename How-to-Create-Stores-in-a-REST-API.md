# Introduction

Welcome back!

Here, you will learn how to create stores in a REST API. We will continue to expand and develop our current code. 

```python
from flask import Flask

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

# Our first endpoint
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}
```

## Prerequisite for this section
You must have Visual Studio Code and Insomnia client screens placed side by side, as shown in the following screenshot. Always be in the Insomnia client, running requests, testing your app, and ensuring your writing is correct.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Side%20by%20side%20screen%20-1.png" width="1025" height="475">
</p>

## About this task:
* We will receive data in JSON format from a client to create a store. For this tutorial, our client is the Insomnia client, but it could be another Python app, a JavaScript app, some mobile app, a web app, et cetera. 

* We will use the information from the client to create a resource and call this resource store. Our client will send us the store name, and we will add it to the database (or Python list).

```python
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
```

* We will use an HTTP method **`POST`**, which is applicable when creating resources. 
* To access the JSON body of a request, we will need to import '**`request`**' from '**`flask`**.' Your import list should now look like this:

```python
from flask import Flask, request
```

* Now you can create your endpoint. 

# Here are the steps to create a store endpoint:
1. Let us expand our code by importing **``request``** and adding the store endpoint. Please copy and paste the following code to update your code:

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


# Our first endpoint
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}

# Store endpoint
@app.post("/store") 
def create_store():
    request_data = request.get_json()
    new_store = {"name": request_data["name"], "items": []}
    stores.append(new_store)
    return new_store, 201
```

2. Here, we use '**``request.get_json()``**' to retrieve the JSON content of our request.

```python
request_data = request.get_json()
```

3. Then we create a new dictionary that represents our store. It has a **`name`** and **`items`** (which is an empty list).

```python
new_store = {"name": request_data["name"], "items": []}
```
4. Then we append this store to our **`stores`** list.

```python
stores.append(new_store)
```
5. Finally, we return the newly created **`store`**, which has an empty list, but it serves as a **success message** to tell our client (Insomnia) that we have successfully added the store to the REST API.

```python
return new_store, 201
```

## Results: 