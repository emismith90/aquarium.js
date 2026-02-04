# CLAUDE.md - AI Assistant Guide for aquarium.js

## Project Overview

**aquarium.js** is a lightweight, zero-dependency JavaScript event aggregator (pub/sub) library. It is the official event aggregator for [AA.js](https://github.com/emismith90/aa.js). The library uses a fishing-themed API metaphor where events are "fish," triggering events is "petting," and data payloads are "food."

- **Author**: Hung.Le (emismith90@gmail.com)
- **Version**: 1.0.0
- **License**: MIT
- **Package manager**: Bower (`bower install aquarium.js`)

## Repository Structure

```
aquarium.js/
├── aquarium.js              # Main source file (~50 lines, the entire library)
├── dist/
│   └── aquarium.min.js      # Manually minified production build
├── .github/
│   └── workflows/
│       └── azure-static-web-apps-proud-beach-0ea63d000.yml  # Azure CI/CD
├── README.md                # Project readme with usage examples
└── CLAUDE.md                # This file
```

This is a deliberately minimal project. There is no `package.json`, no `node_modules`, no build tooling, no test suite, no `.gitignore`, and no dedicated LICENSE file (MIT is declared in the source header and README).

## Source Code Architecture

The entire library is in `aquarium.js` (single file, ~50 lines of code):

- **IIFE wrapper** `(function(window) { ... })(window)` - avoids polluting the global scope
- **Constructor** `Aquarium(name, debug)` - attached to `window.Aquarium`
  - `name` (optional): string identifier for the instance, defaults to a base-36 timestamp
  - `debug` (optional): boolean to enable console logging
  - `this.fishes`: object storing arrays of subscriber callbacks keyed by event name
- **Method `pet(...fishNames, food)`** - publishes/triggers events
  - Variadic: all arguments except the last are event names, the last argument is the data payload
  - Iterates through named events and invokes all registered callbacks with the payload
  - Returns `false` if fewer than 2 arguments are provided
  - Silently returns if a fish (event) has no subscribers
- **Method `whenPet(...fishNames, delivery)`** - subscribes to events
  - Variadic: all arguments except the last are event names, the last argument is the callback
  - Creates the subscriber array for new event names automatically
  - Returns `this` for method chaining

## Coding Conventions

- **ES5 syntax only**: Uses `var`, `function` declarations, and the `arguments` object. No ES6+ features (arrow functions, `const`/`let`, rest parameters, classes, template literals).
- **Indentation**: 4 spaces
- **Naming**: PascalCase for the constructor (`Aquarium`), camelCase for methods and variables (`whenPet`, `fishName`, `enableLog`)
- **Thematic naming**: All API names follow the aquarium/fishing metaphor (fish, pet, food, feeding, delivery)
- **Semicolons**: Used consistently
- **Brace style**: Opening brace on the same line (K&R style)
- **Error handling**: Early return with `false` for invalid arguments; no exceptions thrown; silent failures for missing subscribers
- **Comments**: Minimal; copyright header only, plus commented-out usage example at the bottom of the source file

## Build and Distribution

- `dist/aquarium.min.js` is a pre-built minified version of `aquarium.js`
- There is no automated build script, Gruntfile, or bundler configuration in the repository
- Minification was done externally (likely an online tool)
- When modifying `aquarium.js`, the minified file in `dist/` should also be regenerated to stay in sync

## CI/CD

A GitHub Actions workflow deploys to **Azure Static Web Apps**:
- **Trigger**: Push to `master` or pull requests targeting `master`
- **Action**: `Azure/static-web-apps-deploy@v1`
- **Secret required**: `AZURE_STATIC_WEB_APPS_API_TOKEN_PROUD_BEACH_0EA63D000`
- **App location**: Root directory (`/`)
- PR cleanup job auto-closes staging deployments when PRs are closed

## Git Conventions

- **Primary branch**: `master`
- **No tags**: Despite the v1.0.0 version in source, no git tags exist
- **Commit style**: Lowercase prefixed messages (e.g., `ci: add Azure Static Web Apps workflow`)

## Testing

There are no tests in this repository. No test framework, test runner, or test files exist.

## Key Considerations for AI Assistants

1. **Preserve ES5 compatibility**: Do not introduce ES6+ syntax unless explicitly requested. The library targets broad browser support.
2. **Keep it minimal**: The project is intentionally tiny. Avoid adding build tooling, dependencies, or configuration files unless asked.
3. **Maintain the fishing metaphor**: Any new API surface should follow the aquarium/fishing naming theme.
4. **Sync dist/**: If modifying `aquarium.js`, remember that `dist/aquarium.min.js` needs to be regenerated.
5. **No package.json exists**: Do not assume npm scripts or node-based tooling are available.
6. **Browser-only**: The library depends on the global `window` object and is not designed for Node.js environments.
7. **Variadic API pattern**: Both `pet` and `whenPet` use the `arguments` object for variable-length argument lists where the last argument has special meaning (payload or callback). Preserve this pattern for consistency.
