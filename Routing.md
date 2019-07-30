
The routing is implemented with [[`react-router-dom`](TODO). Please refer to their docs for comprehensive explanations. The router is connected to the redux store via [`connected-react-router`](TODO) to allow routing via redux actions.

The application's routing distinguishes between the `UnauthenticatedApp` and the `AuthenticatedApp` components. Like the name suggest, the `UnauthenticatedApp` displays all the UI when the website visitor *is not logged in* (like the home page and about pages) and the `AuthenticatedApp` displays the UI when the user is logged in (the actual app).