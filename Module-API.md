**This document is a work-in-progress proposal and has not been implemented yet.**

Place 2.0 is great because it's open, but everyone has different needs and uses for it. A lot of configuration can be done in the `config.js` file, but after that, it's hard to keep up with custom code changes and more. That's why we created the module API.

Modules are loaded when the Place 2.0 server starts up. They can do things such as adding extra HTML to the templates, adding more routes, adding middleware to every request, creating new data models, and even extending existing data models with new methods and fields.

## Module Structure

Modules are folders inside of the `modules` directory of Place 2.0. Name it something so that they can be easily identified.

### The `module.json` file

Every module must have a `module.json` file in its root directory. This instructs Place 2.0 on how to load your module. The most basic example of a `module.json` looks like this:

```json
{
    "identifier": "co.dynastic.place.module.test",
    "main": "main.js",
    "name": "Test Module"
}
```

### `module.json` API reference list

- `identifier`: This identifier is unique to your module and is how Place 2.0 refers to it internally. Make sure no other modules have this identifier. *(required)*
- `main`: The main file for your module. It should also be in the root directory of your module. We'll get into this more in the next section. *(required)*
- `name`: A user-friendly name for your module that we can show the user if ever needed. *(required)*
- `priority`: A number stating the priority in the loading order of all modules. A module with a higher priority gets loaded before a module with a lower priority. *(default: 1)*

### Your main module file

The main module file contains your module's main class. This is responsible for loading any other code you might need and initializing your module. It should be in your module's root directory and have the same name you specified in your `module.json`.

Use this boilerplate template of a main module file to get started:

```js
class Module {
    constructor(app) {
        this.app = app;
        this.meta = require('./module');
    }
}

module.exports = Module;
```

The main Place app object is passed in the constructor of your module, and it is created while Place loads (just before the server starts listening). You can do anything in there you need to initialize your module and modify the main Place app object.

**More information about the module API will be available soon.**