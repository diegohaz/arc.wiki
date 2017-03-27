ARc uses [Jest](http://facebook.github.io/jest/) and [Enzyme](http://airbnb.io/enzyme/) for testing components.

Each test file lives inside the component folder with a standard name (`index.test.js`). That's a basic and common test:
```jsx
import React from 'react'
import { shallow } from 'enzyme'
import Component from '.'

it('renders children when passed in', () => {
  const wrapper = shallow(<Component>test</Component>)
  expect(wrapper.contains('test')).toBe(true)
})
```

All components except the one being tested are mocked in [`test/componentsMock.js`](https://github.com/diegohaz/arc/blob/1e94fd0f817f866bc99f31dd8cadb653064b5d12/test/componentsMock.js). That makes it easier to write real unit tests.