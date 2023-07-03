# Introduction
This section will teach you how to create items within a store. 

## Here's how that's going to work:
1. The client will send us the store name where they want us to add their new item.
2. They will also send us the **`name`** and **`price`** of the new item.
3. We will go through the stores one at a time until we find the correct one (whose name matches what the user gave us).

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
4. We will append a new item dictionary to that store's **`items`**.

## The Ways of Obtaining Client Data 
In a RESTful API, there are multiple ways of receiving client data. The specific approach depends on the requirements and design of the API. [Here are some common ways of receiving client data in a REST API](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/The-Ways-of-Receiving-Client-Data-in-a-REST-API/_edit). 


Previously, we received client data in a JSON body (**Request Body**), which enabled us to create the **`store`** endpoint. How the client sends their data to us; also determines how we will code a route for this endpoint. For this request, the client will send us data in two ways; in a **Request Body** and in a **Dynamic URL Parameters**. 
