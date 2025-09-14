# OAuth2 SSO Example with Spring Boot and Google

This project demonstrates how to implement Single Sign-On (SSO) using OAuth 2.0 and OpenID Connect with two simple web applications (app1 and app2) and Google as the Identity Provider (IdP).

## Project Structure
- **app1**: First web application (runs on port 8081)
- **app2**: Second web application (runs on port 8082)

Both apps are Spring Boot applications configured as OAuth2 clients.

---

## How the SSO Flow Works
1. **User visits `/secured` in app1**: Redirected to Google for authentication.
2. **User logs in at Google**: If not already logged in, Google prompts for credentials and consent.
3. **Google redirects back to app1**: App1 receives an authorization code, exchanges it for tokens, and authenticates the user.
4. **User is logged in to app1**.
5. **User visits `/secured` in app2**: Redirected to Google, but since the user is already logged in (browser session/cookie), Google immediately redirects back to app2 with an authentication token.
6. **User is logged in to app2 without re-entering credentials**.

---

## Google IdP Setup Instructions
1. Go to [Google Cloud Console](https://console.cloud.google.com/apis/credentials).
2. Create a new OAuth 2.0 Client ID (choose Web Application).
3. Set the following Authorized redirect URIs:
   - `http://localhost:8081/login/oauth2/code/google`
   - `http://localhost:8082/login/oauth2/code/google`
4. Download or copy the Client ID and Client Secret.

---

## Configuring Credentials

You can provide your Google OAuth2 credentials Using Environment Variables:

- Set the following environment variables before running the app:
  ```sh
  export GOOGLE_CLIENT_ID=your-google-client-id
  export GOOGLE_CLIENT_SECRET=your-google-client-secret
  ```
- These will override any values in the `.env` file or `application.properties`.

---

## How to Build and Run
1. **Build the project:**
   ```sh
   mvn clean install
   ```
2. **Run app1:**
   ```sh
   cd app1
   mvn spring-boot:run
   ```
3. **Run app2 (in a new terminal):**
   ```sh
   cd app2
   mvn spring-boot:run
   ```

---

## Usage
- Visit [http://localhost:8081/](http://localhost:8081/) for app1 and [http://localhost:8082/](http://localhost:8082/) for app2.
- Click the "Login with Google (SSO)" link in either app to start the SSO flow.
- After logging in to one app, you can access the secured page in the other app without logging in again (SSO in action).

---

## Notes
- Both apps use the same Google OAuth2 credentials and redirect URIs.
- The session is managed by Google (IdP) using browser cookies.
- You can add more apps by repeating the same pattern and adding their redirect URIs to Google.

---

## Troubleshooting
- Ensure your Google Cloud project has OAuth consent screen configured and is in testing or production mode.
- Make sure the redirect URIs match exactly.
- If you change ports, update the redirect URIs in Google Cloud and the `application.properties` files.
- If using a `.env` file, ensure it is in the correct directory and named exactly `.env`.

---

## References
- [Spring Security OAuth2 Client Docs](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/index.html)
- [Google Identity Platform Docs](https://developers.google.com/identity/protocols/oauth2)
- [dotenv-java](https://github.com/cdimascio/dotenv-java)
