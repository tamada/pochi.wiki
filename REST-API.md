## REST API

### GET /api/birthmarks

Returns an array of the available birthmark types.

#### Response Example

```js
{ 
    types: [ "smc", "uc", "fuc", "kgram", "wsp" ]
}
```

### GET /api/birthmarks/{types}

Returns the description of the specified birthmark type.

#### Response Example

The response of `/api/birthmarks/kgram` is as follows.

```js
{
     type: "kgram",
     description: "",
     parameters: [
         name: "k",
         required: true,
         description: ""
     ]
}
```

The parameters should give as query param.

#### Errors

* 404 Not Found
    * Given `type` was not supported (given type was not included in the response from `/api/birthmarks`).

### POST /api/birthmarks/{type}

Request to extract the specified type of birthmarks from given jar/war/class files.
The source of birthmarks are given by form data (`application/x-www-form-urlencoded`) or urls formatted by the following json form.

#### Request json form

```js
{
    urls: [ "url1", "url2", ... ]
}
```

If the given url requires the authorization, the current version of pochi did not support.

#### Response

The request is allowed and success, the status code is `202` (Accepted), and respond json.
The response contains the result url, key, status and expired date.
Because, usually the birthmark extraction needs much time.

```js
{
    result_url: "http://hostname/pochi/api/results/{id}?key={key}",
    status: working, // preparing, working, or done
    expire: "2018-10-20T24:00:00.000Z"
}
```

#### Errors

* 404 Not Found
    * Given `type` was not supported (given type was not included in the response from `/api/birthmarks`).
* 400 Bad Request
    * Required values are not specified.
    * The given files are invalid.
    * The url in given urls are 

### GET /api/similarities

Response the available type and corresponding comparing algorithms.

#### Response Example

```js
{
    algorithms: [
        { type: "smc", algorithms: [ "jaccard", ... ] },
        { type: "uc", algorithms: [ "jaccard", ... ] },
        ....
    ]
}
```

### POST /api/similarities?algorithm={algorithm}



### GET /api/results/{id}?key={key}

This endpoint responds the result of pochi.
The query param `{key}` was required.
The `{id}` and `{key}` are presented by the response of `/api/birthmarks/{type}` or `api/similarities`.

#### Response Example

```js
{
    status: "done", // preparing, working, or done
    results: "extraction", // extraction, or comparison
    expire: "2018-10-20T24:00:00.000Z",
    class-names: [
        { id: 1, class-name: "fully/qualified/class/name", source: "load/from/" },
        ...
    ],
    extraction-results: { // this element is included the results is "extraction".
        type: "kgram",
        parameters: { k: 2 },
        birthmarks: [ {
            id: 1,
            elements: [ "8934", "afaf", ... ]
        }, ... ]
    },
    comparison-results: { // this element is included the results is "comparison".
        type: "kgram",
        parameters: { k: 2 },
        algorithm: "comparison_algorithm",
        similarities: [
            { id1: 1, id2: 2, similarity: 0.78 },
        ]
    }
}
```
