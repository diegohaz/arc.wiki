There're a bunch of [`redux modules`](https://github.com/diegohaz/arc/wiki/Redux-modules) already on the [`example app`](https://github.com/diegohaz/arc/wiki/Example-app). Here's an explanation of each of them.

### [`entities`](https://github.com/diegohaz/arc/tree/redux/src-example/store/entities)

The `entities` module handles normalization through the [normalizr](https://github.com/paularmstrong/normalizr) library. The middleware does 3 things:

- intercepts [`actions`](https://github.com/diegohaz/arc/wiki/Actions) dispatched with `meta.entities` property;
- normalizes the action `payload` property based on the value of `meta.entities`;
- dispatches an `ENTITIES_RECEIVE` action with normalized entities, which will be handled by the entities reducer.

To be able to have an entity normalized, you need to do 3 things:

- add `meta.entities` to the success action:

    ```diff
      const resourceCreateSuccess = (resource, detail) => ({
        type: RESOURCE_CREATE_SUCCESS,
        payload: detail,
    +   meta: {
    +     entities: resource,
    +   },
      })
    ```

- create `resource` schema on [`store/entities/schemas.js`](https://github.com/diegohaz/arc/blob/redux/src-example/store/entities/schemas.js)

    ```js
    export const resource = new schema.Entity('resource')
    ```

- on containers, use [`selectors`](https://github.com/diegohaz/arc/wiki/Selectors) from the entities store instead of the resource one:

    ```diff
    - import { fromResource } from 'store/selectors'
    + import { fromResource, fromEntities } from 'store/selectors'
      ...
      const mapStateToProps = state => ({
    -   list: fromResource.getList(state, 'resource'),
    +   list: fromEntities.getList(state, 'resource', fromResource.getList(state, 'resource')),
      })
    ```

### [`gtm`](https://github.com/diegohaz/arc/tree/redux/src-example/store/gtm)

TODO

### [`modal`](https://github.com/diegohaz/arc/tree/redux/src-example/store/modal)

TODO

### [`resource`](https://github.com/diegohaz/arc/tree/redux/src-example/store/resource)

The `resource` has generic CRUD operations within redux.

Example action:
```js
store.dispatch(resourceCreateRequest('posts', { title: 'foo' }))
                                      ^ resource endpoint
```

The first parameter (called `resource`) is important as it will be used both to call the API and to combine with other modules such as [`entities`](#entities):

```js
// The resulting action
{
  type: RESOURCE_CREATE_REQUEST,
  payload: { 
    data: {
      title: 'foo',
    },
  },
  meta: {
    resource: 'posts',
    thunk: 'postsCreate',
  },
}

// The resulting API call (inside saga)
const detail = yield call(api.post, '/posts', { title: 'foo' })
```

### [`social`](https://github.com/diegohaz/arc/tree/redux/src-example/store/social)

TODO