For `master` and `redux` branches, you just need to `npm run build` to transpile the code into the `dist` folder. Those are all static files, so you can deploy them anywhere.

---------------

For `redux-ssr`, you will need to deploy the entire project on a NodeJS environment that triggers `npm start`.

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