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

ARc uses action type constants and action creator methods to create those action objects:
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

### Actions are APIs

Actions are the way for [`containers`](Containers) to do things on the store. Ideally, when writing containers, the only things you will need to know is the action creator signature (`resourceUpdate(needle, data)`) and how to access the state through [`selectors`](Selectors) (`fromResource.getList(state)`). What happens in the middle ([`sagas`](Sagas), [`reducers`](Reducers), [`API calls`](API-service) etc.) doesn't matter.

Consider the following action creator using the [Flux Standard Action](https://github.com/acdlite/flux-standard-action) pattern (FSA):
```js
// bad
const resourceUpdate = payload => ({
  type: RESOURCE_UPDATE,
  payload,
})
```

The problem with that is that when dispatching `resourceUpdate` from containers you don't know what you need to pass to `payload`. You will need to read sagas and/or reducers to figure it out. There's no problem on using FSA, but it's a good practice to provide the API on the action creator signature:

```js
// good
const resourceUpdate = ({ needle, data }) => ({
  type: RESOURCE_UPDATE,
  payload: { needle, data }
})
```

As you may have seen see in previous examples (and in the [example app](https://github.com/diegohaz/arc/blob/redux/src-example/store/resource/actions.js)), ARc doesn't follow FSA by default. There's no problem in doing that on your app though. Just make sure to provide the API on your action creators as the example above.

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