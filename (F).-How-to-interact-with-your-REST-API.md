# Introduction

Welcome back!

In the previous section, we created our first REST API endpoint. However, we must test it before allowing clients to interact with it to ensure that it functions as intended. This section will teach you how to test your REST API by sending HTTP requests and receiving responses. Here's the code from our last session:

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

### There are two fundamental ways to test the API  

1. You can use manual exploratory testing.
2. You can use automated tests. 

Exploratory testing allows us to interact with the API and validate its behavior; the first step is to conduct exploratory testing and then automate those manual tests. This tutorial solely focuses on exploratory testing; we will use Insomnia, a user-friendly HTTP client, for sending and receiving requests.

# Pre-requisite for testing the API
Before testing our REST API using Insomnia, we must install it on our machine; you can get Insomnia from its website ([insomnia.rest](https://insomnia.rest)) and install it based on your device's operating system.


# The Steps to test and interact with the REST API
## **Step 1**: Use the following steps to create a project for this tutorial:

1. Open the Insomnia client.

2. Navigate to the home button, then personal projects, and to **create a new project**, click the plus (**`+`**) sign next to the Filter tab.

</p align=""center>
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Create%20a%20new%20project%20040923.png">
</p>

3. You can call this project '**REST API Tutorial**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Rename%20the%20Project%20-%20REST%20API%20Tutorial%20040923.png">
</p>


## **Step 2**: Use the following steps to create a new Request Collection:

1. Navigate to the far-right corner, select the **Create** tab, and in a dropdown list, select '**Request Collection**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Create%20a%20new%20Request%20Collection%20040923.png">
</p>

2. You can call this collection '**Stores REST API**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Enter%20the%20title%20of%20the%20Request%20Collection%20040923.png">
</p>


## **Step 3**: Use the following steps to create your first HTTP request:**`GET/store`**

We will make a '**`GET`**' request to the API to retrieve the stores using our first defined endpoint. Here's the code for our first endpoint:

```python

# Our first endpoint - Get all store data
@app.get("/store")   # http://127.0.0.1:5000/store
def get_stores():
    return {"stores": stores}
```

Before we make the **HTTP requests** in the Request Collection, let us first define what makes up a typical **HTTP request**:

1. **Request Line:** The first line of an HTTP request, includes the ****HTTP method****, **target URL**, **endpoint**, and a **version,** as shown in the following URL.

```python
 GET http://127.0.0.1:5000/store
```

2. **Request Headers:** Offer additional information about the request context that the server can use to tailor responses; some standard headers include `Host`, `Content-Type`, and `Authorization`.

```
Host: www.api.kurro.com
Content-Type: application/json
Authorization: Bearer <token>
```

3. **Request Body (Optional)**: The request body contains additional data, usually sent along with the request. You can use the request body when making requests with methods like **`POST`** or **`PUT`** to send data to the server. The presence or absence of a request body depends on the specific server and the HTTP method used.

## Here are the steps to create your first HTTP request, **`GET/store`**:
1. To make a request, click on the project you created and then click the Request Collection.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/To%20Create%20an%20HTTP%20REquest-1.png">
</p>

2. Select the plus (**`+`**) sign next to the **Filter** tab, and in a dropdown list, select the '**`HTTP Request`**' tab. Alternatively, enter '**`CTRL+N`**' from the keyboard.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Create%20New%20HTTP%20Request%20040923.png">
</p>

3. To enter the title of your request, double-click the '**New Request**' tab. Keep the method as **`GET`**.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Enter%20the%20Request%20Title%20040923.png">
</p>

4. You can call this request '**`/store Get all store data`**.'

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Get%20all%20store%20data.v1-1.png">
</p>

4. Enter the Base URL (**`http://127.0.0.1:5000`**) and include the endpoint (**`/store`**) we will use for our request.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Get%20all%20store%20data-2.png">
</p>

5. After finishing, confirm that your Flask application is running. Remember to activate your virtual environment before running the app.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Running%20the%20Flask%20APP.png">
</p>

### Results:
* The Flask app will run, by default, on port **`5000`**. An error will occur if you have another app running because the port will be busy. Check for any other Flask apps running on the same port when encountering an error.

* Once your Flask app is up and running, send a request using the Insomnia client, and you can see the JSON response from your API.

</p align="center">
<img src="https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/blob/main/Get%20all%20store%20data-%20Results-2.png">
</p>

## Conclusion

You have completed your first REST API; if you did not encounter any problems and can see the response in JSON format. Now we can continue developing our REST API. Always remember to create new HTTP Requests in Insomnia and test our code as we progress!

To move on to the next section of the tutorial, use this link: [How to Create Stores within a REST API](https://github.com/ZamaZoe/Kurro-REST-API-Tutorial_Basic-REST-API/wiki/(G).-How-to-Create-Stores-in-a-REST-API).











***
