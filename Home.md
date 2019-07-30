# Jona - Ask Your Repository Web

Jona is the frontend service of ask your repository which relies on [React](reactjs.org).

## Technologies

- Static typing with [Flow](flowtype.org)
- Linting with [ESlint](eslint.org) using the [AirBnB configuration](TODO)
- Styling with [SCSS](TODO) (flavor of SASS)
- State handling with [redux](TODO), integrated into React via [react-redux](TODO)
- Frontend routing with [react-router-dom](TODO)
- async API requests are performed via [axios](TODO)
- testing with [Jest](TODO)
- End to end testing with [Cypress](TODO)
- google login and access to resources with the [Google Client API](TODO)

## Folder Structure

# Top-Level Folder structure

`.circleci` - Configuration files for continuous integration via [Circle CI](TODO)

`cypress` - Files for end to end testing of the testing framework cypress. The test files are in the `cypress/integration` folder. The folder structure of the `cypress` folder is according to [their documenation](TODO).

`flow` - Additional configurations for flow apart from the `.flowconfig` file on root level. The directory is not used often, mostly for creating stubs for flow.

`public` - Containing files that should be served **statically**. This folder is always part of react projects. Check out the [react documentation about the public folder](TODO) for more information.

`src` - Contains **all** application code.

### `src` directory structure

`src/assets` - Containing images, icons (that don't have a suitable icon in the `react-icons` package) and other assets.

`src/components` - Containing all react components ([What is a react component?](TODO)) and their stylesheets (`.scss` files).

`src/style` - Containing all stylesheets (`.scss` files) that do not belong to a single react component. Like basic configurations, animation definitions or systems for example for shadows, text sizes, colors.

`src/state` - Containing all code that is related to the *redux state*, namely empty state definitions, reducers, actions, action creators, action types and according flow types.

`src/models` - Containing the important flow types for the resources like image, team or user. It should contain the types that are heavily used throughout the project.

`src/services` - Containing the service classes that are wrapping the API calls.

`src/config` - Containing bootstrap code for various dependecies like axios and redux.
