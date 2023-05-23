# What is JSON?

Welcome back!

Let us take a moment to expand our understanding of **JSON**. It's essential because REST APIs usually work with JSON. You will receive JSON data in the request and respond with JSON data in the response.
 
So, **JSON** stands for '**JavaScript Object Notation**.' It is a long string of data. But the contents must follow a specific format, so the client can understand what is inside it. In short, it is a lightweight data interchange format that transfers data between a client and a server or stores structured data. It is language-independent, human-readable, writable, and easy for machines to parse and generate.

Its primary representation is a string that follows a precise syntax; JSON comprises key-value pairs, where the keys are strings, and the values can be: 

* strings 
* numbers 
* Boolean (**`true`** or **`false`**)
* null, arrays, 
* or nested objects (akin to dictionaries in Python). 

### Here's an example of a JSON data structure: 

```json
{
    "key": "value",
    "another": 25,
    "listic_data": [
        1,
        3,
        7
    ],
    "sub_objects": {
        "name": "Rolf",
        "age": 25
    }
}
```


At the top level of a piece of JSON, you can have an object or a list. So this is also valid JSON:

```json
[
    {
        "name": "Rolf",
        "age": 25
    },
    {
        "name": "Anne",
        "age": 27
    },
    {
        "name": "Adam",
        "age": 23
    }
]
```

When working with JSON, data can be serialized (converted) from its native format (e.g., a Python dictionary) into a JSON string and vice versa. That enables easy data transmission, storage, and manipulation across different platforms and technologies.

### For example: 

When we return a Python dictionary on a Flask route, Flask automatically turns it into JSON for us, so we don't have to. Note also that "turning it into JSON" means two things:

1. Change Python keywords and values to match the JSON standard (e.g., **`True`** to **`true`**).
2. Turn the whole thing into a single string that our API can return.

JSON can be "prettified" by adding white space and indentation to improve readability. Still, it can be returned more compactly without unnecessary white space to reduce data size and optimize capacity usage.

```json
[{"name":"Rolf","age":25},{"name":"Anne","age":27},{"name":"Adam","age":23}]
```

### In Conclusion: 
JSON is a popular and flexible data format used in web development and distributed systems due to its lightweight nature. And that's how clients and APIs often communicate.

