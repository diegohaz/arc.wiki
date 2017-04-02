Actions are plain objects dispatched by the application (usually from [`containers`](Containers)) that describe changes on the store. [`Reducers`](Reducers) and [`sagas`](Sagas) listen to it so they can perform state changes and side effects, respectively, within the store.

A simple action looks like:
```js
{
  type: 'RESOURCE_UPDATE', 
  needle: 1, 
  data: {
    title: 'Hi!',
  },
}
```

ARc uses action types and action creators to create those action objects:
```js
// src/store/resource/actions.js
export const RESOURCE_UPDATE = 'RESOURCE_UPDATE'

export const resourceUpdate = (needle, data) => ({
  type: RESOURCE_UPDATE,
  needle,
  data,
})
```

That way, other parts of the app, usually containers, can dispatch that action:
```js
// src/containers/ResourceList.js
import { resourceUpdate } from 'store/actions'

store.dispatch(resourceUpdate(1, { title: 'Hi!' }))
```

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
    needle: 1,
    data: { title: 'Hi!' },
  })
})
```