There're a bunch of [`redux modules`](https://github.com/diegohaz/arc/wiki/Redux-modules) already on the [`example app`](https://github.com/diegohaz/arc/wiki/Example-app). Here's an explanation of each of them.

### [`entities`](https://github.com/diegohaz/arc/tree/redux/src-example/store/entities)

The `entities` module handles normalization through the [normalizr](https://github.com/paularmstrong/normalizr) library. The middleware does 3 things:

- intercepts [`actions`](https://github.com/diegohaz/arc/wiki/Actions) dispatched with `meta.entities` property;
- normalizes the action `payload` property based on the value of `meta.entities`;
- dispatches an `ENTITIES_RECEIVE` action with normalized entities, which will be handled by the entities reducer.

To be able to have an entity normalized, you need to do 3 things:

- add `meta.entities` to the success action:

    ```diff
      const resourceCreateSuccess = detail => ({
        type: RESOURCE_CREATE_SUCCESS,
        payload: detail,
    +   meta: {
    +     entities: 'resource',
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
    -   list: fromResource.getList(state),
    +   list: fromEntities.getList(state, 'resource', fromResource.getList(state)),
      })
    ```

### [`gtm`](https://github.com/diegohaz/arc/tree/redux/src-example/store/gtm)

TODO

### [`modal`](https://github.com/diegohaz/arc/tree/redux/src-example/store/modal)

TODO

### [`post`](https://github.com/diegohaz/arc/tree/redux/src-example/store/post)

TODO

### [`resource`](https://github.com/diegohaz/arc/tree/redux/src-example/store/resource)

TODO

### [`social`](https://github.com/diegohaz/arc/tree/redux/src-example/store/social)

TODO