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