# Basic started

Install it in your project:

    yarn add tatsy

and add a script to your **package.json** like this:

```JS
{
  "scripts": {
    "start": "tatsy",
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