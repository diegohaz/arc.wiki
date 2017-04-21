ARc is structured in a way that makes it easier to work on different parts of the application with distinct focuses.

When introducing a new feature or even starting the project from scratch:

1. **Create presentational components with the help of [`storybook`](Storybook)**

    You'll usually start by writing dumb components, just focusing on presentational logic. [`Storybook`](Storybook) can help you with that.

2. **Create [`containers`](Containers)**
  
    Then, you can focus on what that feature will do with the app state ([`actions`](Actions)) and which part of the state it will need ([`selectors`](Selectors)).

3. **Write [`redux module tests`](Testing-redux-modules) (recommended)**

    After creating containers, you'll have a good sense of what [`actions`](Actions) and [`selectors`](Selectors) you'll need. You can write integration tests to make sure that you'll have proper state when dispatching an action.

4. **Create [`redux module(s)`](Redux-modules)**

    The last step is to figure out how [`reducers`](Reducers) and/or [`sagas`](Sagas) will respond to dispatched actions so you can modify the app state and/or make side effects.
