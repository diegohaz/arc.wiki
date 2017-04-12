### `master`/`redux`

You just need to `npm run build`.

It'll transpile the `src` code into the `dist` folder together with the files from the `public` folder. Those are all static files, so you can deploy them on any web server.

```
dist
├── 405aaeeb621471c41441dbbf8bfebafb.svg
├── app.f18f97c7aa4bf5ecf566.js
├── icon.png
├── index.html
├── thumbnail.png
└── vendor.781a0a9544de9fca1ce8.js
```


### `redux-ssr`

Running `npm run build` on the `redux-ssr` branch will transpile both client and server code into the `dist` folder. It'll look like this:

```
dist
├── public
│   ├── 405aaeeb621471c41441dbbf8bfebafb.svg
│   ├── app.d23c8888dbea41aec884.js
│   ├── icon.png
│   ├── thumbnail.png
│   └── vendor.27cc3fbd60bd8ea8d0f6.js
├── assets.json
└── server.js
```

Unlike `master` and `redux` branches, **you'll need to deploy the entire project**.

Example on [Heroku](https://heroku.com/) using [Heroku CLI](https://devcenter.heroku.com/articles/heroku-command-line):

```sh
# start a new local git repository if you haven't done yet
git init

# create a new heroku app
heroku apps:create my-new-app

# add heroku remote reference to the local repository
heroku git:remote --app my-new-app

# commit and push the files
git add -A
git commit -m "Initial commit"
git push heroku master

# open the deployed app in the browser
heroku open
```

The second time you deploy, you just need to:

```sh
git add -A
git commit -m "Update code"
git push heroku master
```

### Building for non-root URL paths

There're cases when you will want to build the app to run on non-root URL paths, such as https://username.github.io/foo. Just pass a `PUBLIC_PATH` environment variable when building:
```sh
$ PUBLIC_PATH=foo npm run build
```

> If you are using `redux-ssr`, keep in mind that you will also need to set that environment variable on your server (`PUBLIC_PATH=foo npm start`).

### Building the example app

```sh
$ npm run build:example
```