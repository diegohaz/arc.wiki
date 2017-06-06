ARc is structured in a way that makes it easier to work on different parts of the application with distinct focuses.

When introducing a new feature or even starting the project from scratch:

1. **Create [`presentational components`](https://github.com/diegohaz/arc/wiki/Atomic-Design)**

    You'll usually start by writing dumb components, just focusing on presentational logic. [`Storybook`](https://github.com/diegohaz/arc/wiki/Storybook) can help you with that. At this point, you can use [`generact`](https://github.com/diegohaz/generact) to generate new components and improve your productivity:

    ![image](https://cloud.githubusercontent.com/assets/3068563/26834556/0beafcb4-4aac-11e7-8918-ee6ca974ccc3.png)

2. **Create [`containers`](https://github.com/diegohaz/arc/wiki/Containers)**
  
    Then, you can focus on what that feature will do with the app state ([`actions`](https://github.com/diegohaz/arc/wiki/Actions)) and which part of the state it will need ([`selectors`](https://github.com/diegohaz/arc/wiki/Selectors)). [`generact`](https://github.com/diegohaz/generact) can also help you here.

3. **Write [`redux module tests`](https://github.com/diegohaz/arc/wiki/Testing-redux-modules)** (recommended)

    After creating containers, you'll have a good sense of what [`actions`](https://github.com/diegohaz/arc/wiki/Actions) and [`selectors`](https://github.com/diegohaz/arc/wiki/Selectors) you'll need. You can write integration tests to make sure that you'll have proper state when dispatching an action.

4. **Create [`redux modules`](https://github.com/diegohaz/arc/wiki/Redux-modules)**

    The last step is to figure out how [`reducers`](https://github.com/diegohaz/arc/wiki/Reducers) and/or [`sagas`](https://github.com/diegohaz/arc/wiki/Sagas) will respond to dispatched actions so you can modify the app state and/or make side effects.
