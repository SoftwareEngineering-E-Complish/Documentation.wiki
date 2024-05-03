The following endpoints are available in the User Service:

### Get Login URL
- URL: `/loginURL`
- Method: `GET`
- Description: Retrieves the login URL for the Hosted UI.
- Response: Returns the login URL as a string.
- Throws: `URISyntaxException` if there is an issue with the URI syntax.

### Get Signup URL
- URL: `/signupURL`
- Method: `GET`
- Description: Retrieves the signup URL for the Hosted UI.
- Response: Returns the signup URL as a string.
- Throws: `URISyntaxException` if there is an issue with the URI syntax.

### Get Logout URL
- URL: `/logoutURL`
- Method: `GET`
- Description: Retrieves the logout URL.
- Response: Returns the logout URL as a string.
- Throws: `URISyntaxException` if there is an issue with the URI syntax.

### Get Session
- URL: `/session`
- Method: `GET`
- Description: Retrieves the user's session.
- Request Parameter: `authorizationCode` (String)
- Response: Returns user session in the form of `UserSessionResponseDTO` (Fields: accessToken, tokenType, idToken, refreshToken, expiresIn).
- Throws: `URISyntaxException`, `IOException`, `InterruptedException`.

### Update User
- URL: `/updateUser`
- Method: `POST`
- Description: Updates user information.
- Request Body: `UpdateUserDTO` (Fields: username, email, name, phoneNumber)
- Response: Returns `true` if the user is successfully updated; otherwise, `false`.

### Change Password
- URL: `/changePassword`
- Method: `POST`
- Description: Changes user password.
- Request Body: `ChangePasswordDTO` (Fields: accessToken, oldPassword, newPassword)
- Response: Returns `true` if the password is successfully changed; otherwise, `false`.

### Delete User
- URL: `/deleteUser`
- Method: `GET`
- Description: Deletes a user.
- Request Parameter: `accessToken` (String)
- Response: Returns `true` if the user is successfully deleted; otherwise, `false`.

### Verify Access Token
- URL: `/verifyAccessToken`
- Method: `GET`
- Description: Verifies the validity of an access token.
- Request Parameter: `accessToken` (String)
- Response: Returns `true` if the access token is valid; otherwise, `false`.

### Refresh Access Token
- URL: `/refreshAccessToken`
- Method: `GET`
- Description: Refreshes the access token and retrieves new user session.
- Request Parameter: `refreshToken` (String)
- Response: Returns user session in the form of `UserSessionResponseDTO` (Fields: accessToken, tokenType, idToken, refreshToken, expiresIn).

### Get User Details
- URL: `/user`
- Method: `GET`
- Description: Retrieves user details.
- Request Parameter: `accessToken` (String)
- Response: Returns user details in the form of `UserResponseDTO` (Fields: username, email, name, phoneNumber).

### Get User ID
- URL: `/userId`
- Method: `GET`
- Description: Retrieves the user ID.
- Request Parameter: `accessToken` (String)
- Response: Returns the user ID as a string.
