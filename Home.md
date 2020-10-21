# Prerequisites

* [Node.js](https://nodejs.org/en/) Version 8 or newer
* [Yarn](https://classic.yarnpkg.com/lang/en/). All commands should work with npm, but have only been tested with yarn.

Execute `yarn` once after cloning the project.

# Yarn commands

* `yarn start` starts the development server with hot reloading, opens browser with page
* `yarn test` starts the test runner and runs Jest tests
* `yarn run build` builds the website for production / deployment
* `yarn run deploy` builds the website and deploys it on [GitHub pages](https://stby4.github.io/ivis_traffic/)
* `yarn run eject` see [https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#npm-run-eject](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#npm-run-eject). _DO NOT DO IT!_

# Used libraries

This project uses [React](https://reactjs.org) and was build with [create-react-app](https://github.com/facebook/create-react-app).

All visualisations are done in [D3.js](https://d3js.org) Version 6.2. The integration with react is done through [react-faux-dom](https://github.com/Olical/react-faux-dom).