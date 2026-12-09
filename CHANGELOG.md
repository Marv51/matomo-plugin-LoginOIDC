## Changelog

### 5.2.0
* Compatible with Matomo 6. The same release keeps working with Matomo 5.
* Fix PHP 8.4 deprecation warnings about implicitly nullable parameters.
* Fix PHP warnings during sign-up and on the security settings of users that are not linked.
* The OpenID Connect section in *Personal → Security* is shown as a card again, like the other sections.
* The local test environment (`dev/`) uses Matomo 6 by default, set `MATOMO_VERSION=5` to test with Matomo 5.

### 5.1.0
* First release of this fork of [dominik-th/matomo-plugin-LoginOIDC](https://github.com/dominik-th/matomo-plugin-LoginOIDC). Homepage and support links now point to the fork.
* Security: Skipping password confirmations now requires a successful sign-in as the same user via LoginOIDC within the last 30 minutes. Previously any completed OAuth round trip disabled them for the rest of the session.
* Security: Linking a remote account requires a recent password confirmation.
* Security: Use PKCE (S256) for the authorization code flow.
* Security: New users are only created if the provider confirms the email address as verified (`email_verified`). The new option "Only allow sign-up with verified email addresses" is on by default, turn it off for providers without this claim, e.g. GitHub.
* Requests to the token and userinfo endpoints time out (10 seconds to connect, 30 seconds in total). Failures are logged with the HTTP status and the provider's error.
* Add option to disable password login, app token creation with the password and password resets for linked users.
* Show the login button above the login form and add an option for its color.
* Logout via the provider's end session endpoint now sends `client_id` and returns to Matomo, unless `login_logout_url` is configured.
* Add OpenID Connect discovery: enter the provider's domain or issuer URL instead of the individual endpoints.

### 4.1.2
* Fix disabling OIDC for superusers not having any effect (#68).

### 4.1.1
* Hotfix warning about session variable not being set when signing in with username/password.

### 4.1.0
* Add option to skip password confirmation requests when user has signed in via LoginOIDC (requires Matomo >4.12.0) (#72).
* Add option to automatically link existing users when IdP user id matches Matomos user id (#44).
* Fix logout redirect (#64).
* Improve db table creation (#31).

### 4.0.0
* Prepare plugin for Matomo 4.
* Linking accounts has been moved to the users security settings.

### 3.0.1
* Hotfix saving plugin system settings with empty domain whitelist (#34).

### 3.0.0
* Align version number with Matomo major release version.
* Support embedding login button on third-party sites.
* Restrict account creation to specified domains.
* Support [OIDC Logout URLs](https://openid.net/specs/openid-connect-session-1_0-17.html#RPLogout).
* Support Matomos regular password verification (currently requires modification of plugins/Login/templates/confirmPassword.twig)

### 0.1.5
* Add option to bypass second factor when sign in with OIDC.

### 0.1.4
* Add option to automatically create unknown users.

### 0.1.3
* Add an option to override the redirect URI.

### 0.1.2
* Fix oauth flow for [Keycloak](https://github.com/keycloak/keycloak).
* Improve FAQ.

### 0.1.1
* Lowered the required Matomo version for this plugin.

### 0.1.0
* Initial version.
