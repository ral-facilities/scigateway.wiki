## Required Tools
To develop the DAaaS frontend you will need the following tools:
- Node.js (https://nodejs.org/en/) - (LTS version at the time of writing is 10.15.3)
- NPM (comes with the node.js installation - 6.4.1 bundled with node 10.15.3)
- An IDE for developing with JavaScript (VS Code is a good cross-platform suggestion)

Installation instructions are available on the sites for each tool and depend on your operating system, e.g. node can be installed as an msi on a windows machine

## Starting development
First of all you will need to clone the code in this repository either using a Git client (e.g. GitKraken) or on the command line
```
git clone https://github.com/ral-facilities/daaas-frontend.git
```
You then need to install the dependencies with 
```
npm install
```
The site can then be started in development mode using
```
npm start
```

## Common commands
- `npm start` - start the development server that does hot reloading
- `npm run build` - build the final bundled javascript
- `npm test` - run the tests and calculate the coverage
- `npm run test:watch` - run the tests and watch for changes in order to run the tests again
- `npm run lint:js` - lint (and fix as much as possible) the typescript/javascript code
- `npm run e2e` - run the end-to-end tests in a headless mode (useful for CI systems)
- `npm run e2e:interactive` - run the end-to-end tests interactively (useful for debugging e2e tests)
