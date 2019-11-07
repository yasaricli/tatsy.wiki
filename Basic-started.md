Install it in your project:

    yarn add tatsy

and add a script to your **package.json** like this:

```JS
{
  "scripts": {
    "start": "tatsy --start",
    "build": "tatsy --build"
  }
}
```

After that, the file-system is the main API. Every `./endpoints/*.js` file becomes a route that gets automatically build.

Populate **./endpoints/books.js** inside your project:

```JS
Tatsy.Collection('books', {
  schema: {
    title: String,
    author: String
  }
})
```

and then just run **yarn start** and go to http://localhost:3000/api/books.

**Sample requests and responses for each endpoint are included below:**

#### `post`
Request:
```bash
curl -X POST http://localhost:3000/api/books -d "title=Tatilsepeti" -d "author=Yaşar İçli"
```

Response:

Status Code: `201`
```json
{
  "status": "success",
  "data": {
    "_id": "LrcEYNojn5N7NPRdo",
    "title": "Tatilsepeti",
    "author": "Yaşar İçli"
  }
}
```

#### `getAll`
Request:
```bash
curl -X GET http://localhost:3000/api/books/
```

Response:
```json
{
  "status": "success",
  "data": [
    {
      "_id": "LrcEYNojn5N7NPRdo",
      "title": "Tatilsepeti",
      "author": "Yaşar İçli",
    },
    {
      "_id": "7F89EFivTnAcPMcY5",
      "title": "Tatilsepeti",
      "author": "Can",
    }
  ]
}
```

#### `get`
Request:
```bash
curl -X GET http://localhost:3000/api/books/LrcEYNojn5N7NPRdo
```

Response:
```json
{
  "status": "success",
  "data": {
    "_id": "LrcEYNojn5N7NPRdo",
    "title": "Tatilsepeti",
    "author": "Yaşar İçli",
  }
}
```

#### `put`
Request:
```bash
curl -X PUT http://localhost:3000/api/books/LrcEYNojn5N7NPRdo -d "title=Tatilsepeti" -d "author=İlhan"
```

Response:
```json
{
  "status": "success",
  "data": {
    "_id": "LrcEYNojn5N7NPRdo",
    "title": "Tatilsepeti",
    "author": "İlhan"
  }
}
```

#### `delete`
Request:
```bash
curl -X DELETE http://localhost:3000/api/books/LrcEYNojn5N7NPRdo
```

Response:
```json
{
  "status": "success",
  "data": {
    "message": "Item removed"
  }
}
```