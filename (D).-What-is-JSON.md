# Introduction

Welcome back!

Before we develop our basic REST API, let us expand our understanding of **JSON**.

**JSON** is an acronym for '**JavaScript Object Notation**;' It's a simple, compact, efficient, and web-friendly data interchange format typically used to transfer data between a client and a server. Web developers and API creators often choose it because of its compatibility, readability, and ease of use. Therefore, when working with REST APIs, you will receive JSON data in the HTTP request and respond with JSON data in the HTTP response.

## Here's an example of JSON

```json
{
    "key": "value",
    "students": 25,
    "listic_data": [
        1,
        3,
        7
    ],
    "sub_objects": {
        "name": "Zoe",
        "age": 25
    }
}
```
# JSON Data Structure

**JSON** (JavaScript Object Notation) supports two primary data structures at the top level: **objects** or **arrays** (lists).

1. **An object** (akin to dictionaries in Python): An object in JSON is a collection of key-value pairs enclosed in curly braces '**`{}`**.' Each key is a string; the corresponding value can be a **string**, **number**, **boolean**, **object**, **array**, or **null**. Objects utilize named properties to represent structured data.
2. **An array**: An array in JSON is an ordered list of values enclosed in square brackets '**`[]`**.' Each value can be a **string**, **number**, **boolean**, **object**, **array**, or **null**. In simple terms, arrays represent ordered collections of values.
Here's a simple example illustrating both an object and an array at the top level of JSON:

```json
[
    {
        "name": "Zoe",
        "age": 25
    },
    {
        "name": "Jonathan",
        "age": 27
    },
    {
        "name": "John",
        "age": 23
    }
]
```

# Conclusion 
Flask provides us with the benefit of automatically converting a Python dictionary into JSON when we return it in a Flask route, saving us time and effort.
### Note that "turning it into JSON" means two things:
* Change Python keywords and values to match the JSON standard (e.g., **`True`** to **`true`**).
* Turn the whole JSON data into a single string that our API can return.
* As shown in the previous example, JSON can be "prettified." However, our API usually returns JSON in a "not-prettified" format.

```json
[{"name":"Zoe","age":25},{"name":"Jonathan","age":27},{"name":"John","age":23}]

```

* Removing newlines and spaces adds up and can save a lot of bandwidth since there is less data to transfer between the API server and the client.
