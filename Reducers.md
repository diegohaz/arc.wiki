Reducers are pure functions which are called sequentially when some [`action`](https://github.com/diegohaz/arc/wiki/Actions) is `dispatch`ed. With them you can perform state changes based on the dispatched action.

A simple reducer will look like this:
```js
const reducer = (state, action) => {
  switch (action.type) {
    case 'RESOURCE_CREATE':
      return {
        ...state,
        list: [action.data, ...state.list],
      }
    default:
      return state
  }
}
```

### Unit testing reducers

As well as actions, reducers are pure functions and therefore very easy to unit test:
```js
test('RESOURCE_CREATE', () => {
  const state = {}
  const action = {
    type: 'RESOURCE_CREATE', 
    data: { title: 'Hi!' },
  }
  const expectedState = {
    list: [{ title: 'Hi!' }],
  }
  expect(reducer(state, action)).toEqual(expectedState)
})
```