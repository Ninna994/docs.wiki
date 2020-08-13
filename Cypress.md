## Installation

1. npm installation
   ```js
   npm install cypress --save-dev
   ```
1. Opening Cypress
   ```js
   ./node_modules/.bin/cypress open
   ```

## Adding npm open command to scripts in package.json
   ```js
   "scripts": {
     "cypress:open": "cypress open"
   }
   In terminal: npm run cypress:open
   ```

## Adding first script

* In cypress folder under *integration* folder add file with *.js* extension