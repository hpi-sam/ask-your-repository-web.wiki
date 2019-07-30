
The login screen of jona displays an email and password input as well as a Google login button, which is powered by the [`react-google-login`](TODO).

## Standard Login

If the user logs in via the email-password-form, a request is send to the API with the given credentials. If the credentials are correct, the API responds with an authentication token in the `Set-Cookie` header which leads to the fact that this cookie is stored in the user's browser. With every following request to the API, the saved cookie is sent automatically. Additionally, the API responds with an CSRF-Token which is saved in the redux store. The CSRF-Token is send in the headers of every following request to the server. Reserch [CSRF](TODO) for more information about this topic.

## Google Login

The Google login is initiated by pressing the Google login button that is powered by `react-google-login`. This library returns the Google ID token which is then passed to the API. Like in the standard login, the API returns an authentication cookie and a CSRF token which is saved in the redux store.