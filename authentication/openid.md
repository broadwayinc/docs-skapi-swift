# OpenID Login

Users can sign in with an account they already have at an OpenID provider, such as Google, instead of a password for your project.

## How it works

1. The project owner registers an **OpenID logger** in the project settings on skapi.com. It tells Skapi which URL returns the user's profile for a token, and which profile attribute is the user's unique username. Each logger has an ID, for example `google`.
2. Your app gets an access token from the provider, the way the provider documents it (for example with the provider's iOS sign-in library, or `ASWebAuthenticationSession`).
3. [`openIdLogin(token:id:merge:template:)`](/api-reference/authentication#openidlogin) sends the token and the logger ID. Skapi asks the provider for the profile and checks the account, then signs the user in, creating the account on first use.

```swift
import Skapi

let skapi = try Skapi(projectId: "<Project ID>")

let res = try await skapi.openIdLogin(token: accessToken, id: "google")
print(res["userProfile"]?["user_id"]?.string ?? "")
print(res["openid"] ?? .null)  // the profile attributes the provider returned
```

It returns an object with `userProfile` (the user's [profile](/authentication/profile#profile-fields)) and `openid` (the attributes from the provider).

No password reaches your app. Skapi answers with a short-lived sign-in proof, valid for 5 minutes and tied to that one account, and `openIdLogin()` uses it at once to finish the sign-in, so the login tokens come straight to your app. The proof is never stored. The two exceptions, accounts with [two-step login](#two-step-login) and apps with [record encryption](#record-encryption), are below.

If the proof is refused or has expired, `openIdLogin()` throws `INVALID_REQUEST` (`The OpenID sign-in could not be completed. Please try again.`). Call it again.

If the account changes while the sign-in is being completed, for example a password reset finishes at the same moment, `openIdLogin()` throws `INVALID_REQUEST` (`The account changed during the OpenID sign-in. Please try again.`). Signing in again works.

Blocked, disabled and unconfirmed accounts are refused as with [`login()`](/authentication/login#handling-login-errors).

When `openIdLogin()` creates a new account, its e-mail counts as verified only if the provider says the e-mail is verified, or does not say either way.

If the OpenID logger is set up to identify users by e-mail and the provider says the user's e-mail is not verified, `openIdLogin()` throws `INVALID_REQUEST` (`The OpenID provider has not verified this e-mail.`).

To send one of your project's uploaded templates as the welcome e-mail for a new account, pass `template: ["welcome": "<message_id>"]`.

## Existing accounts

Existing OpenID accounts, including ones created by earlier SDK versions, are moved to the new sign-in on their first OpenID sign-in from skapi-swift 2.8.0. That one time, the account is signed out on its other devices. An authenticator app the user set up stays on. Only an account taken over through a [merge](#merging-with-an-existing-account), or one that was not proven to belong to the user, gets its authenticator app turned off.

## Two-step login

If the account has [two-step login](/authentication/mfa) on, `openIdLogin()` throws `MFA_REQUIRED` and [`verifyMFA(code:)`](/api-reference/authentication#verifymfa) finishes the login. The sign-in proof would skip the authenticator code, so for these accounts Skapi keeps the sign-in from before 2.8.0, which asks for it.

An account that has both a password of its own and an authenticator app cannot sign in with OpenID. `openIdLogin()` throws `INVALID_REQUEST` (`This account signs in with its password and an authenticator app code. Sign in with the password.`): the user signs in with `login()` and the code.

## Merging with an existing account

If the user already signed up with a password using the same login ID, `openIdLogin()` throws `ACCOUNT_EXISTS` (`The account already exists.`). Ask the user, then merge the OpenID login into that account with `merge`:

- `merge: true` merges the accounts and copies no attributes.
- `merge: ["name"]` merges and also copies the listed OpenID attributes into the profile.

```swift
do {
    let res = try await skapi.openIdLogin(token: accessToken, id: "google")
} catch let err as SkapiError where err.code == "ACCOUNT_EXISTS" {
    if await askUser("An account already exists. Merge?") {
        let res = try await skapi.openIdLogin(token: accessToken, id: "google", merge: true)
    }
}
```

What a merge does to the account:

- **The password is replaced.** The account's old password stops working at once, and the account is signed out on every device.
- **An authenticator app is turned off.** If the account had [two-step login](#two-step-login) on, it is turned off. The user can set it up again once signed in.
- **The e-mail may need verifying again.** If the account's e-mail is not the e-mail the OpenID provider shares, it stops counting as verified. The user can verify it again once signed in.
- **Encrypted records may need the recovery code once.** With [record encryption](#record-encryption) on, when the account already had encryption set up (it signed in with its password while encryption was on), the key to the user's encrypted records is still locked with the old password, so the first OpenID sign-in after the merge leaves encryption locked. In that session the user unlocks it once with the encryption recovery code, or with the old password if they still remember it; from then on OpenID sign-in on any device opens the records. Otherwise that first OpenID sign-in sets encryption up and no code is needed. See [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed).
- **The user signs in with OpenID from then on.** They can give the account a password of their own with a [password reset](#a-password-of-their-own), but it works next to OpenID sign-in only when the reset code went to the e-mail the OpenID provider shares.

An account that was merged through skapi-swift 2.7.0 or older is treated like any other [existing account](#existing-accounts): its first OpenID sign-in from 2.8.0 signs it out on its other devices once, and an authenticator app the user set up stays on.

::: danger
After a merge, the account's old password no longer works. This cannot be undone.
:::

An existing account that has not confirmed its signup yet cannot be merged: `openIdLogin()` throws `INVALID_REQUEST` (`The account needs to be confirmed.`).

## A password of their own

A user who signs in with OpenID can also set a password with the normal [password reset](/authentication/password#forgot-password): [`forgotPassword(email:template:)`](/api-reference/authentication#forgotpassword), then [`resetPassword(email:code:newPassword:)`](/api-reference/authentication#resetpassword). The reset code goes to the account's verified e-mail.

The new password works next to OpenID sign-in only when the reset code went to the e-mail the OpenID provider shares. Then OpenID sign-in keeps working, and `login()` with the e-mail and the new password works as well.

Otherwise, the account's existing sessions stop being renewed, so the user signs in again. The next OpenID sign-in from skapi-swift 2.8.0 takes the account over again: it replaces that password and signs the account out on every device. If the account's e-mail is not the e-mail the provider shares, that sign-in first throws `ACCOUNT_EXISTS`, and the takeover happens with [merge](#merging-with-an-existing-account).

If the account also has [two-step login](#two-step-login) on, it then signs in with the password and the code only.

All of the above is for apps without encryption. In an app with [record encryption](#record-encryption) on, an account that reset its password signs in with that password only: `openIdLogin()` is refused, usually with `ACCOUNT_EXISTS` (`The account already exists.`), and calling it again with `merge` does not help. It throws `INVALID_REQUEST` (`This account has its own password. Update the app to the latest Skapi SDK to sign in with OpenID, or sign in with the password.`) only when that password was set while the app had encryption off, through a 2.8.0 OpenID sign-in and a reset code sent to the e-mail the provider shares. Either way the user signs in with `login()` and the new password. Their encrypted records then need the encryption recovery code once, like any account after a reset; see [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed).

## Record encryption

With [record encryption](/database/encryption) on (`Skapi(projectId: "<Project ID>", encryption: EncryptionOptions())`), `openIdLogin()` signs in the way it did before 2.8.0, with the password Skapi makes for the account, and nothing changes for these apps. Encryption works for OpenID users with nothing extra to set up: the SDK sets up and unlocks the user's keyring with that password, exactly as for a password login, and the first OpenID sign-in creates the [encryption recovery code](/database/encryption#encryption-recovery-codes), so show it to OpenID users too. See [OpenID users](/database/encryption#openid-users). In such an app an account that reset its password cannot sign in with OpenID: `openIdLogin()` is refused, usually with `ACCOUNT_EXISTS` (calling again with `merge` does not help), and the user signs in with `login()`. See [A password of their own](#a-password-of-their-own).

An OpenID user needs the encryption recovery code once, in the same cases as a password user:

- **After a password reset:** sign in with `login()` and the new password, then unlock with the code and the new password.
- **After a [merge](#merging-with-an-existing-account)** of a password account that already had encryption set up (it signed in with its password while encryption was on): sign in with `openIdLogin()`, then unlock with the code (or the old password). Otherwise the first OpenID sign-in sets encryption up and no code is needed.
- **Rarely, after the project's OpenID logger is deleted and registered again:** sign in with `openIdLogin()`, then unlock with the code.
- **Rarely, after each change of the server key Skapi uses for OpenID sign-in:** sign in with `openIdLogin()`, then unlock with the code.

After a merge, a logger registered again or a server key change, that one unlock, made in the `openIdLogin()` session, lets every later `openIdLogin()` on any device open the records by itself. After a password reset, `openIdLogin()` stays refused for the account, and every later `login()` with the new password opens the records by itself. A normal OpenID sign-in never needs the code. See [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed).

## Older SDK versions

Apps on skapi-swift 2.7.0 or older keep signing in with OpenID as before, except on an account that holds a password of its own after a password reset whose code went to the e-mail the OpenID provider shares (set up through a 2.8.0 OpenID sign-in in an app without encryption). There `openIdLogin()` throws `INVALID_REQUEST` (`This account has its own password. Update the app to the latest Skapi SDK to sign in with OpenID, or sign in with the password.`). Update the package to 2.8.0 or later (`from: "2.8.0"`).
