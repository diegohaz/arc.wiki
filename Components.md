This project leverages the [Atomic Design](http://bradfrost.com/blog/post/atomic-web-design/) methodology to create a scalable and easy to maintain component folder structure.

> This is not intended to explain the concept behind Atomic Design, but how we can apply that on React. For the methodology details, you can find more information on the [Atomic Design Blog Post](http://bradfrost.com/blog/post/atomic-web-design) or even by reading the [Atomic Design Book](http://bradfrost.com/blog/post/atomic-design-book).

In short, Atomic Design is a methodology proposed by [**@bradfrost**](https://github.com/bradfrost) by which you can better organize your UI components. It can be done by separating components in `atoms`, `molecules`, `organisms`, `pages` and `templates`. 

However, these are not rules you must follow to the letter. Just take them as a basis for your project and adapt it for what better fits your use case (see [this discussion](https://github.com/diegohaz/arc/issues/50))

## Atoms

An atom is a native html tag, a React Component that renders an html tag or any third party component:

<sub>**atoms/Input.js**</sub>
```jsx
const Input = props => <input {...props />
```
<sup>See [src/components/atoms/Input/index.js](https://github.com/diegohaz/arc/blob/master/src/components/atoms/Input/index.js)</sup>

<sub>**atoms/Label.js**</sub>
```jsx
const Label = props => <label {...props} />
```
<sup>See [src/components/atoms/Label/index.js](https://github.com/diegohaz/arc/blob/master/src/components/atoms/Label/index.js)</sup>

## Molecules

A molecule is a group of atoms:

<sub>**molecules/Field.js**</sub>
```jsx
const Field = ({ label, ...inputProps }) => (
  <Label>
    {label}
    <Input {...inputProps} />
  <Label>
)
```
<sup>See [src/components/molecules/Field/index.js](https://github.com/diegohaz/arc/blob/master/src/components/molecules/Field/index.js)</sup>

## Organisms

A organism is a group of atoms, molecules and/or other organisms:

<sub>**organisms/Form.js**</sub>
```jsx
const Form = (props) => (
  <form {...props}>
    <Field label="Name" type="text" />
    <Field label="Email" type="email" />
  <form>
)
```
<sup>See [src/components/organisms/PostForm/index.js](https://github.com/diegohaz/arc/blob/redux/src/components/organisms/PostForm/index.js)</sup>

However, Atomic Design should be a solution, **not another problem**. If you want to create a component and don't know where to put it (`atoms`, `molecules`, `organisms` etc.), **do not worry, do not think too much, just put it anywhere**. After you realize what it is, just move the component folder to the right place. Everything else should work.

<p align="center"><img src="https://cloud.githubusercontent.com/assets/3068563/21237760/6b941f76-c2e7-11e6-92e3-bbb7c82b3622.gif"></p>

This is possible because all components are dynamically exported on [`src/components/index.js`](src/components/index.js) and imported in a way that Atomic Design structure doesn't matter:

```js
import { Button, Hero, HomePage, PageTemplate } from 'components'
```

To understand better the Atomic Design methodology, you can refer to the [`src/components`](src/components) folder here and the [Pattern Lab Demo](http://demo.patternlab.io/), which this project is based on. Basically, you can think this way:

- An **atom** is a native html tag or a React Component that renders an html tag (e.g [`Input`](src/components/atoms/Input/index.js));
- A **molecule** is a group of atoms (e.g. [`Field`](src/components/molecules/Field/index.js));
- An **organism** is a group of atoms, molecules and/or other organisms (e.g. [`Form`](https://github.com/diegohaz/arc/blob/redux/src/components/organisms/PostForm/index.js));
- A **page** is... a page, where you will put mostly organisms (e.g. [`HomePage`](src/components/pages/HomePage/index.js));
- A **template** is a layout to be used on pages, see [why templates are good practice](https://github.com/diegohaz/arc/issues/20#issuecomment-265934388).