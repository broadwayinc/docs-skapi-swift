# Passwords

Passwords are 6 to 60 characters.

## Changing the password

A signed-in user changes their password with [`changePassword(currentPassword:newPassword:)`](/api-reference/authentication#changepassword), giving the current one and the new one.

```swift
import Skapi

let skapi = try Skapi(projectId: "<Project ID>")
try await skapi.login(email: "user@example.com", password: "password")

do {
    print(try await skapi.changePassword(currentPassword: "password", newPassword: "new password"))
    // SUCCESS: Password has been changed.
} catch let err as SkapiError where err.code == "INVALID_REQUEST" {
    print(err.message)  // Incorrect password.
}
```

With [record encryption](/database/encryption) on, `changePassword` moves the user's data key to the new password by itself, so no encryption recovery code is needed. Encryption must be unlocked, see [Changing a password](/database/encryption#changing-a-password).

## Forgot password

A user who cannot log in resets the password in two steps. The reset code is always sent by e-mail, so a user whose e-mail is not [verified](/authentication/email-verification) may not receive it. Encourage users to verify their e-mail.

### Step 1: send the code

[`forgotPassword(email:template:)`](/api-reference/authentication#forgotpassword) e-mails a reset code to the account.

```swift
print(try await skapi.forgotPassword(email: "user@example.com"))  // SUCCESS: Verification code has been sent.
```

To use one of your project's uploaded templates for this e-mail, pass its message ID: `forgotPassword(email: "user@example.com", template: ["forgot_password": "<message_id>"])`.

### Step 2: set the new password

[`resetPassword(email:code:newPassword:)`](/api-reference/authentication#resetpassword) takes the e-mail, the code from the e-mail, and the new password.

```swift
print(try await skapi.resetPassword(email: "user@example.com", code: "123456", newPassword: "new password"))
// SUCCESS: New password has been set.
```

::: warning Record encryption
With [record encryption](/database/encryption) on, a reset proves the user controls their e-mail, not that they know the old password, so it cannot open their encrypted records. They open again with the user's encryption recovery code, once (a device still signed in and unlocked can also make a new code first): sign in with the new password, then call `unlockEncryptionWithRecoveryCode(code, password: newPassword)`, and show the user the new code it returns. Without the code, and with no device still unlocked, they cannot be opened again. An OpenID account that resets its password signs in with that password in an app with encryption on, and follows the same steps. See [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed).
:::

A user who signs in with OpenID can set a password of their own the same way. In an app without encryption, the password works next to OpenID sign-in only when the reset code went to the e-mail the OpenID provider shares. Otherwise the account's existing sessions stop being renewed, so the user signs in again, and the next OpenID sign-in from skapi-swift 2.8.0 takes the account over again (after `ACCOUNT_EXISTS` and a merge when the account's e-mail is not the provider's), which replaces that password and signs the account out on every device. In an app with encryption on, OpenID sign-in is refused after the reset (usually `ACCOUNT_EXISTS`, and calling again with `merge` does not help), and the user signs in with the password. See [OpenID Login](/authentication/openid#a-password-of-their-own).

Resetting the password does not turn off [two-step login](/authentication/mfa#lost-phone). It does sign the account out on every other device: each one is signed out the next time it refreshes its login (within a day at most).
