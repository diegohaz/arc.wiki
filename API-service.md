The API service ([`src/services/api`](https://github.com/diegohaz/arc/blob/redux/src/services/api/index.js)) is a convenient wrapper around [`fetch`](https://github.com/github/fetch).

### Basic usage
```js
import api from 'services/api'

// calling directly
api.post('/resources', { title: 'Hello, World!' })
   .then(data => console.log(data.title))
   .catch(...)

// or in a worker saga
const data = yield call([api, api.post], '/resources', { title: 'Hello, World!' })
```

As you can see, you don't need to specify the API domain. It'll automatically prepend `apiUrl` set on [`src/config.js`](https://github.com/diegohaz/arc/blob/ec0f5c11cac6dded774a63e2781d72680c556c5f/src/config.js#L6). But you can, of course, pass another API domain:

```js
api.get('https://api.github.com/users/octocat/orgs')
```

### Setting access tokens

Another way to use that is by creating an API instance so you can set a state (like `access tokens`) once and use it within your application:
```js
const apiInstance = api.create()

apiInstance.setToken('123')

// these requests will be sent with `Authorization: Bearer 123` header
apiInstance.post('/resources', { title: 'Hello, World!' })
apiInstance.get('/resources/1')

// these requests will be sent with no custom headers
api.post('/resources', { title: 'Hello, World!' })
api.get('/resources/1')
```