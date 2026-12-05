# Two-Step Login (MFA)

Users can protect their account with an authenticator app. Once it is on, logging in takes the password and then a 6 digit code from the app. Someone who learns the password still cannot log in without the phone.

Each user turns it on for their own account. Any app that shows 6 digit codes changing every 30 seconds works. Codes are never sent by SMS.

`setupMFA()`, `enableMFA(code:password:)`, `getMFAStatus()` and `disableMFA(code:password:)` need a signed-in user (`INVALID_REQUEST`: `User login is required.`) and refuse [anonymous accounts](/authentication/anonymous).

## Turning it on

### Step 1: show the key

[`setupMFA(issuer:accountName:)`](/api-reference/authentication#setupmfa) returns an object with:

- `uri`: an `otpauth://` link. Show it as a QR code for the user to scan (Core Image's `CIFilter.qrCodeGenerator()` draws one), or open it with `UIApplication.shared.open` so an authenticator app on the same phone adds the account.
- `secret`: the same key as text, for users who type it into the app.

```swift
import Skapi

let skapi = try Skapi(projectId: "<Project ID>")
try await skapi.login(email: "user@example.com", password: "password")

let mfa = try await skapi.setupMFA()
print(mfa["secret"]?.string ?? "")  // type this into the authenticator app
let uri = mfa["uri"]?.string ?? ""  // or show this as a QR code
```

The app lists the account under your project name and the user's e-mail. Pass `issuer` and `accountName` to show other names: `skapi.setupMFA(issuer: "My App", accountName: "ana")`.

### Step 2: confirm a code

The user enters the code the app now shows. [`enableMFA(code:)`](/api-reference/authentication#enablemfa) checks it and turns two-step login on.

```swift
print(try await skapi.enableMFA(code: "123456"))  // SUCCESS: MFA has been enabled.
```

A wrong code throws `INVALID_CODE` and changes nothing, so the user can try the next code. Calling `enableMFA(code:)` before `setupMFA()` throws `INVALID_REQUEST` (`Call setupMFA() first.`).

### Signing out other devices

Turning two-step login on is a good moment to make sure nobody else is still signed in: a phone or computer that was signed in before can still be. Pass the account's `password` with the code, and [`enableMFA(code:password:)`](/api-reference/authentication#enablemfa) signs the account out on every other device while this one stays signed in:

```swift
try await skapi.enableMFA(code: "123456", password: passwordField.text ?? "")
```

- The password is checked first. A wrong password throws `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`) and nothing changes.
- Other devices can no longer renew their login: they are signed out the next time the app is opened there, or when their current login runs out.
- This device stays signed in with new tokens, saved to `storage` as a login does.
- Without `password`, other devices stay signed in.
- A session signed in with `openIdLogin()` has no password of the account to give: turn two-step login on without `password` (with one, it is refused, with `INVALID_REQUEST` or `INCORRECT_USERNAME_OR_PASSWORD`).
- An account that already has two-step login on (setting up a new phone, for example) keeps its other devices signed in.
- In the rare case that this device cannot sign in again after the others were signed out, it is signed out too and `enableMFA` throws `INVALID_REQUEST` (`Every session was signed out, but this one could not sign in again. MFA is still off: sign in and turn it on again.`).

## Logging in with a code

When two-step login is on, [`login()`](/api-reference/authentication#login) checks the password and throws `MFA_REQUIRED`. The user is not signed in yet. Pass the code to [`verifyMFA(code:)`](/api-reference/authentication#verifymfa), which finishes the login and returns the profile like `login()` does.

```swift
// first screen: e-mail and password
do {
    try await skapi.login(email: email, password: password)
} catch let err as SkapiError where err.code == "MFA_REQUIRED" {
    showCodeField()
}

// second screen: the code from the authenticator app
let user = try await skapi.verifyMFA(code: codeField.text ?? "")
```

- **3 minutes.** Call `verifyMFA(code:)` within 3 minutes of `login()`. After that it throws `INVALID_REQUEST` (`The sign-in has expired. Call login() again.`).
- **Same object.** The waiting login is kept in memory on this `Skapi` object only, never in `storage`. A new object or a new launch must call `login()` again.
- **Wrong code.** `INVALID_CODE` (`Incorrect authenticator code.`) can be retried with the next code. A code that was already used throws `INVALID_CODE` too: wait for the app to show a new one.
- [`openIdLogin()`](/authentication/openid#two-step-login) works the same way. `verifyMFA(code:)` then returns the profile alone, without the `openid` values. An account that has both a password of its own and two-step login cannot sign in with OpenID: `openIdLogin()` throws `INVALID_REQUEST` (`This account signs in with its password and an authenticator app code. Sign in with the password.`). [Merging](/authentication/openid#merging-with-an-existing-account) an account with an OpenID login, or an OpenID sign-in on an account that was not proven to belong to the user, turns two-step login off; the user can set it up again once signed in. An existing OpenID account's first OpenID sign-in from 2.8.0 keeps it on: it only signs the account out on its other devices once (see [Existing accounts](/authentication/openid#existing-accounts)). Every OpenID case is in [Two-step login and OpenID accounts](#two-step-login-and-openid-accounts).

## Checking and turning it off

[`getMFAStatus()`](/api-reference/authentication#getmfastatus) tells whether the signed-in user has it on, for example to show the right button on a settings page.

```swift
print(try await skapi.getMFAStatus())  // {"enabled":true}
```

[`disableMFA(code:password:)`](/api-reference/authentication#disablemfa) turns it off. The next login takes the password alone.

Turning it off needs proof, so that a phone left signed in cannot switch the second step off: give a current code from the authenticator app (`code`) or the account's password (`password`).

```swift
// with a code from the app
print(try await skapi.disableMFA(code: "123456"))  // SUCCESS: MFA has been disabled.

// or with the password
try await skapi.disableMFA(password: passwordField.text ?? "")
```

- A wrong code throws `INVALID_CODE` (`Incorrect authenticator code.`) and a wrong password `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`). Two-step login stays on, and the user can try again. A code that was already used throws `INVALID_CODE` too: wait for the app to show a new one.
- Neither given: `INVALID_PARAMETER` (`A current code from the authenticator app ("code") or the account password ("password") is required to turn off MFA.`). When both are given, the code is used.
- The password is checked without touching the current login: the user stays signed in, and the session and its stored tokens are kept.
- In a session signed in with `openIdLogin()` the app has no password of the account to give, so the user gives a code. A password there is refused, with `INVALID_REQUEST` (`This session was signed in with an OpenID provider and has no password to check. Give a current code from the authenticator app instead.`) or `INCORRECT_USERNAME_OR_PASSWORD`.
- An account that has two-step login off already returns `SUCCESS: MFA has been disabled.` without a check.

## Two-step login and OpenID accounts

An OpenID account (one that signs in with [`openIdLogin()`](/authentication/openid), for example with Google) can use two-step login too. The OpenID provider already checks that sign-in, so if your app signs users in only through a provider, offering it to those accounts is optional. When it is on, this is what happens:

| The account | What `openIdLogin()` does |
|---|---|
| No authenticator app | Signs the user in. No code is asked for. |
| Authenticator app on, no password of its own | Throws `MFA_REQUIRED`. Ask for the code and call [`verifyMFA(code:)`](/api-reference/authentication#verifymfa), which finishes the sign-in and returns the profile alone, without the `openid` values. |
| Authenticator app on and a password of its own | Throws `INVALID_REQUEST` (`This account signs in with its password and an authenticator app code. Sign in with the password.`). The user signs in with [`login()`](/api-reference/authentication#login), the password and the code. |

Why the code is asked for: from skapi-swift 2.8.0, `openIdLogin()` signs in without a password (see [How it works](/authentication/openid#how-it-works)), and that sign-in never asks for a code. For an account with an authenticator app, Skapi keeps the previous sign-in, where the code is asked for.

More cases:

- **A password of its own.** An OpenID account gets one with a password reset (see [A password of their own](/authentication/openid#a-password-of-their-own)). From then on, while its authenticator app is on, it signs in with the password and the code, not with `openIdLogin()` (the last row above).
- **Record encryption.** In an app whose `Skapi` object is made with `encryption`, `openIdLogin()` always uses the previous sign-in, so an account with an authenticator app is asked for the code as in the second row.
- **Merging.** A [merge](/authentication/openid#merging-with-an-existing-account) from skapi-swift 2.8.0 into an account that has an authenticator app signs that account out everywhere and turns its authenticator app off, unless the account was already proven to belong to this OpenID user. The user can set one up again once signed in. With record encryption on, or with skapi-swift 2.7.0 or older, the app stays on and `openIdLogin()` asks for the code.
- **Moving to the 2.8.0 sign-in.** An existing OpenID account's first sign-in from skapi-swift 2.8.0 keeps its authenticator app on. It only signs the account out on its other devices once (see [Existing accounts](/authentication/openid#existing-accounts)).
- **Turning it off.** In a session `openIdLogin()` signed in, [`disableMFA(code:password:)`](/api-reference/authentication#disablemfa) takes a code from the app, not a password.
- **Staying signed in.** Renewing a login (the SDK does it by itself) never asks for a code, for any account.
- **Lost phone.** The same as for any account: see below.

## Lost phone

[Resetting the password](/authentication/password#forgot-password) does not turn two-step login off, so a user who lost their phone cannot log in on their own. An admin of your project can turn it off for them. The user then logs in with their password (or with `openIdLogin()`) and can set it up again.
