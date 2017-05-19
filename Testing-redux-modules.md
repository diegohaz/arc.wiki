In short:
> Dispatch action `foo`, expect state to be `bar` after some time, no matter what happened in the middle.
```js
dispatch(resourceCreateRequest({ title: 'foo' }))
await delay(100)
expect(getList(getState())).toEqual([
  { title: 'foo' },
])
```
<sup>See [src-example/store/resource/test.js](https://github.com/diegohaz/arc/blob/redux/src-example/store/resource/test.js)</sup>

As you've seen on other topics, unit testing redux things is very easy, but that's often too much work, repetition and sometimes it's impossible to do [TDD](https://en.wikipedia.org/wiki/Test-driven_development). In other words, it can be hard to write tests before writing actual code because tests are very coupled to their implementations.

In addition, many teams working on quickly evolving projects will prefer to not write unit tests because requirements and implementations change very fast.

Writing integration tests for [redux modules](https://github.com/diegohaz/arc/wiki/Redux-modules) is an alternative solution for that.

