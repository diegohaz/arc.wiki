ARc combines [styled-components](https://github.com/styled-components/styled-components) with [styled-tools](https://github.com/diegohaz/styled-tools) and [styled-theme](https://github.com/diegohaz/styled-theme) for styling components.

Use [`src/components/themes/default.js`](https://github.com/diegohaz/arc/tree/master/src/components/themes/default.js) to define a default theme for your application.


The Styled Components library is quite powerful for serveral reasons:
1. Uses [es6 template strings](https://developers.google.com/web/updates/2015/01/ES6-Template-Strings) which allows you to use JS right in your CSS
2. Uses **familiar** CSS syntax (*no need to use camel case*)
3. Plays nicely with [Server Side Rendering](https://github.com/reactjs/redux/blob/master/docs/recipes/ServerRendering.md)
4. Handles all the **vendor prefixing** for you
5. You can **pass props** right into your styles [(example)](https://github.com/styled-components/styled-components#adapting-based-on-props)

