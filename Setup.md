### 1. Get the source code

You can get started by using either Yeoman generator (recommended) or by cloning the repository.

#### Using Yeoman

Install [Yeoman](http://yeoman.io/) and [generator-arc](https://github.com/diegohaz/arc/tree/generator-arc). Then, run `yo arc`:
```sh
$ npm install -g yo generator-arc
$ yo arc
```

#### Cloning the repository

Just clone one of the ARc [branches](https://github.com/diegohaz/arc#branches), remove or rename `src` and rename `src-clean` to `src`:
```sh
$ git clone -b master https://github.com/diegohaz/arc.git my-app
$ cd my-app
$ mv src src-example # or just rm -rf src
$ mv src-clean src
```

You will probably want to remove ARc git history and start a brand new repository:
```sh
$ rm -rf .git
$ git init
```

### 2. Install dependencies

```sh
$ npm install
```

### 3. Run the app

```sh
$ npm start # for master/redux
$ npm run dev # for redux-ssr 
```

It will start the development server with [HMR](https://webpack.github.io/docs/hot-module-replacement) on top of it.

> [http://localhost:3000](http://localhost:3000) — Development server<br>
> [http://localhost:3001](http://localhost:3001) — Webpack assets server (for redux-ssr only)<br>

Now you can open [http://localhost:3000](http://localhost:3000) in browser and start developing.
