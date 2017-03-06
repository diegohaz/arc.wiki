### Requirements

  * Mac OS X, Windows, or Linux
  * [Yarn](https://yarnpkg.com/) package
  * [Node.js](https://nodejs.org/) ??? or newer

### Quick Start

#### 1. Get the latest version

You can start by cloning one the latest versions (see [Branches section](https://github.com/diegohaz/arc#branches)) of **ARc** (Atomic React) on your
local machine by running:

```shell
$ git clone -o arc -b master --single-branch \
      https://github.com/diegohaz/arc.git MyApp
$ cd MyApp
```

#### 2. Run `yarn install`

This will install both run-time project dependencies listed
in [package.json](../blob/master/package.json) file.

#### 3. Run `yarn dev`

This command will build the app from the source files (`/src`) into the output
`/dist` folder. As soon as the initial build completes, it will start the
Node.js server with [HMR](https://webpack.github.io/docs/hot-module-replacement) on top of it.

> [http://localhost:3000/](http://localhost:3000/) — Node.js server<br>
> [http://localhost:3001/](http://localhost:3001/) — HMR<br>

Now you can open your app in browser and start developing.
