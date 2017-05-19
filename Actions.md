Actions are plain objects dispatched by the application (usually from [`containers`](https://github.com/diegohaz/arc/wiki/Containers)) that describe changes on the store. [`Reducers`](https://github.com/diegohaz/arc/wiki/Reducers) and [`sagas`](https://github.com/diegohaz/arc/wiki/Sagas) listen to it so they can perform state changes and side effects, respectively, within the store.

A simple action looks like:
```js
{
  type: 'RESOURCE_UPDATE',
  payload: {
    needle: 1, 
    data: {
      title: 'Hi!',
    },
  },
}
```

ARc uses action type constants and action creator methods to create those action objects following the [Flux Standard Action](https://github.com/acdlite/flux-standard-action) pattern (FSA):
```js
// src/store/resource/actions.js
export const RESOURCE_UPDATE = 'RESOURCE_UPDATE'

export const resourceUpdate = (needle, data) => ({
  type: RESOURCE_UPDATE,
  payload: {
    needle,
    data,
  },
})
```

That way, other parts of the app, usually containers, can dispatch that action:
```js
// src/containers/ResourceList.js
import { resourceUpdate } from 'store/actions'

store.dispatch(resourceUpdate(1, { title: 'Hi!' }))
```

### Actions are APIs

Actions are the way for [`containers`](https://github.com/diegohaz/arc/wiki/Containers) to do things on the store. Ideally, when writing containers, the only things you will need to know is the action creator signature (`resourceUpdate(needle, data)`) and how to access the state through [`selectors`](https://github.com/diegohaz/arc/wiki/Selectors) (`fromResource.getList(state)`). What happens in the middle ([`sagas`](https://github.com/diegohaz/arc/wiki/Sagas), [`reducers`](https://github.com/diegohaz/arc/wiki/Reducers), [`API calls`](https://github.com/diegohaz/arc/wiki/API-service) etc.) doesn't matter.

Consider the following action creator:
```js
// bad
const resourceUpdate = payload => ({
  type: RESOURCE_UPDATE,
  payload,
})
```

The problem with that is that when dispatching `resourceUpdate` from containers you don't know what you need to pass to `payload`. You will need to read sagas and/or reducers to figure it out. It's a good practice to provide the API on the action creator signature:

```js
// good
const resourceUpdate = (needle, data) => ({
  type: RESOURCE_UPDATE,
  payload: { 
    needle, 
    data, 
  },
})
```

### Async actions

ARc uses [redux-saga-thunk](https://github.com/diegohaz/redux-saga-thunk) so we can get promises when dispatching "pseudo-asynchronous" actions handled by sagas. It's necessary for cases when we need to wait for an action to complete its side effects before doing something:

```js
store.dispatch(resourceUpdateRequest(1, { title: 'Hi!' })).then(...).catch(...)
```

For instance, we are using this on the `PostForm` container (see the [code](https://github.com/diegohaz/arc/blob/3f88742bef52ed96b5ec743f7f7c2c6fb8482f31/src-example/containers/PostForm.js#L10)).

See instructions on [redux-saga-thunk](https://github.com/diegohaz/redux-saga-thunk) to know how to do that.

### Naming conventions

Actions and action creators don't perform any change by themselves. Therefore, it doesn't make sense to name them imperatively like `updateResource`. If it was the case, it would be more descriptive to name it like `createResourceUpdateAction`.

That said, to make things simpler, but stay descriptive, ARc follows these naming conventions:
 - Action types should be named as `MODULE_ACTION`. e.g. `RESOURCE_UPDATE`, `RESOURCE_UPDATE_REQUEST`;
 - Action creators should have the same name as their action type, but camelCased. e.g. `resourceUpdate`, `resourceUpdateRequest`.

This way, we can read it like *"store dispatches a resource update request on resource 1 changing its title to 'Hi'"!*
```js
store.dispatch(resourceUpdateRequest(1, { title: 'Hi!' }))
```

### Unit testing actions

As pure functions, action creators are very easy to unit test:
```js
test('resourceUpdateRequest', () => {
  expect(resourceUpdateRequest(1, { title: 'Hi!' })).toEqual({
    type: 'RESOURCE_UPDATE_REQUEST',
    payload: {
      needle: 1,
      data: { 
        title: 'Hi!',
      },
    },
  })
})
```