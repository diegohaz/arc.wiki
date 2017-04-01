Actions are plain objects dispatched by the application (usually from [`containers`](Containers)) to describe changes on the store. [`Reducers`](Reducers) and [`sagas`](Sagas) listen to it so they can perform state changes and side effects, respectively, within the store.

A simple action would look like:
```js
{ type: 'RESOURCE_UPDATE', id: 1, title: 'Hi!' }
```

ARc uses action types and action creators to create those action objects:
```js
const RESOURCE_UPDATE = 'RESOURCE_UPDATE'

const resourceUpdate = body => ({
  type: RESOURCE_UPDATE,
  ...body,
})
```
That way, other parts of the app, usually containers, can dispatch that action:
```js

```