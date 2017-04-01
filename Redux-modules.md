ARc uses a modular approach to better organize redux stuff. It was inspired by [ducks-modular-redux](https://github.com/erikras/ducks-modular-redux). However, this handles not only `actions` and `reducers`, but also `selectors`, `sagas`, `middlewares` etc.

In short, a redux module is:

- **A feature** with action creators, reducer, selectors, sagas, middlewares and any other thing from the redux ecosystem;
- **Complete**, which means that one feature will not be separated into multiple modules;
- **Pluggable**, which means that you can always add or remove it to have or not that feature without having to change other redux modules.