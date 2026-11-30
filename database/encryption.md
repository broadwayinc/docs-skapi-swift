# Encrypting Private Data

skapi-swift can encrypt the `data` of private records, and the files attached to them, on the device before they are uploaded. The keys come from the user's password and are never sent to the server. Records and files encrypted by skapi-swift open in skapi-js and skapi-py, and the other way around.

::: danger A lost password means lost data
**If a user loses their password, their encrypted private data is lost.** Resetting the password gets them back into their account, but it cannot open their encrypted records. Nobody can recover them: not you, and not Skapi.

The **only** way back is the user's [encryption recovery code](#encryption-recovery-codes), and only if they saved it **while they still had access to their account**: the code shown once at their first login with encryption on (in `getConnectionInfo()["encryption_recovery"]`), or a new one from `regenerateEncryptionRecoveryCode()`. Once the password is lost, a code can be made only on a device still signed in and unlocked (see [If the code is lost](#when-the-recovery-code-is-needed)).

Before you turn encryption on, make sure your app shows the code to your users and tells them to keep it, and warn them in your password reset flow. See [When the recovery code is needed](#when-the-recovery-code-is-needed).
:::

It is off by default, and it covers less than "everything is encrypted". In particular:

- Only `data` and the **contents** of attached files are covered. Index values, tags, file names and the record's other fields stay readable to the server, because queries run on them.
- The strength is capped by the user's password.
- A forgotten password with no saved [encryption recovery code](#encryption-recovery-codes) means the data is gone.

Encryption uses only Apple's CryptoKit and CommonCrypto: there is nothing extra to install.

## What the server sees

| Readable by the server | Encrypted |
|---|---|
| `record_id`, `unique_id`, `table`, `access_group` | `data` of private records |
| `index`, `tags`, `reference` | contents of files on private records |
| file names, sizes, upload times | |
| timestamps, record sizes | |
| the users a record is shared with | |

Records outside the `"private"` group are never encrypted.

## The security claim, exactly

**For a user's own private records, not shared:**

> A service provider who dumps the database, the storage bucket, and every request log cannot recover the record's `data` without a successful offline guess against the user's password.

**For records shared with other users:**

> The provider cannot recover the record's `data` by reading its own database. It *can* obtain that record's data key by serving a forged public key at the moment the user shares, which the user can detect by comparing key fingerprints, and which `trustPolicy: .strict` prevents outright.

Both are bounded by the password. For an OpenID user, that is the password Skapi makes for the account and hands to the SDK at each OpenID sign-in; the user never types it. The key is derived with PBKDF2 (600,000 rounds), so a short password falls to an offline attack. Encryption works with any valid account password, so it is exactly as strong as the password the user chose. **When you use client-side encryption, encourage your users to use longer passwords**, for example with a hint in your signup and password-change screens.

## Turning it on

::: tip Users who log in with OpenID
Encryption works for OpenID users ([openIdLogin](/api-reference/authentication#openidlogin)) with nothing extra to set up. See [OpenID users](#openid-users).
:::

```swift
import Skapi

let skapi = try Skapi(projectId: "<Project ID>", encryption: EncryptionOptions())
```

With options:

```swift
let skapi = try Skapi(projectId: "<Project ID>", encryption: EncryptionOptions(
    iterations: 600000,     // PBKDF2 rounds. Default 600000, minimum 100000.
    trustPolicy: .tofu,     // .tofu (default) or .strict. See Sharing.
    withheld: .null,        // .null (default) or .sentinel. See below.
    recovery: .code,        // issue an encryption recovery code. .code (default) or .none.
    persistDevice: true     // remember this device. Default true. See below.
))
```

The option only applies to the object it is given to. An object made without it saves every record in the clear, and turning it on later does not encrypt what was already saved.

Then use records as usual:

```swift
try await skapi.login(email: "user@example.com", password: "password")

try await skapi.postRecord(["diagnosis": "confidential"], config: ["table": ["name": "notes", "access_group": "private"]])

let rec = try await skapi.getRecords(["table": ["name": "notes", "access_group": "private"]])["list"]?[0]
rec?["data"]        // {"diagnosis": "confidential"}
rec?["encrypted"]   // {"status": "encrypted", "recipients": ["<your user id>"]}
```

## Unlocking

Signing in with a password ([login](/authentication/login), [signup](/authentication/signup) with `login`, or [verifyMFA](/authentication/mfa)) unlocks encryption, and so does [openIdLogin](#openid-users). The first time, it also sets up the user's keyring: a random master key wrapped under the password, and a key pair for sharing. If two devices set it up for the same user at the same moment, the first keyring kept wins: the other device uses it and removes its own keyring and public key. An account left with a stray public key on top (by an older SDK, or a removal that failed) is repaired when it unlocks: the user's real public key is published again and the stray one is removed. A user who pinned the stray fingerprint gets `ENCRYPTION_PEER_KEY_CHANGED` and must pin the new one.

A session restored at launch is unlocked from this device's Keychain, see [Remembering this device](#remembering-this-device). A session that has no remembered key stays locked: one restored with `persistDevice: false`, or one from [loginWithToken](/api-reference/authentication#loginwithtoken). Unlock it with the password (an OpenID user signs in again instead, see [OpenID users](#openid-users)):

```swift
await skapi.getEncryptionStatus()
// {"status": "locked", "reason": "NO_SESSION_KEY", ...}

try await skapi.unlockEncryption(password: "password")
// {"status": "unlocked"}
```

`unlockEncryption(password:)` only opens encryption that is already set up. It is set up at the first login with the password, so an account that has never logged in with its password gets `NOT_EXISTS`.

While locked, private records read as `data: null` with `encrypted: {"status": "failed", "reason": "NO_SESSION_KEY"}`, and writing one throws `ENCRYPTION_LOCKED`. [lockEncryption](/api-reference/encryption#lockencryption) and [logout](/api-reference/authentication#logout) forget the keys. A lock keeps an encryption recovery code that was not collected yet, so the next `getConnectionInfo()` still returns it, once; a logout drops it.

### OpenID users

Encryption works for OpenID users with nothing extra to do. With encryption on, [openIdLogin](/api-reference/authentication#openidlogin) signs in with the password Skapi makes for the account, as it did before 2.8.0, and the SDK sets up and unlocks the keyring with that password, the same way as a password login. The first OpenID sign-in creates the keyring and the [encryption recovery code](#encryption-recovery-codes), so show the code to OpenID users too. See [Record encryption](/authentication/openid#record-encryption).

When the keyring is locked under something else, `openIdLogin()` signs in and encryption stays locked (`getEncryptionStatus()` reads `"locked"`): after a password account that already had encryption set up (it signed in with its password while encryption was on) was [merged](/authentication/openid#merging-with-an-existing-account) with OpenID, or, rarely, after the project's OpenID logger was registered again or Skapi changed the server key the OpenID sign-in is made with. One unlock with the encryption recovery code in that session (after a merge, `unlockEncryption(password:)` with the old password also works) fixes it for every later OpenID sign-in on any device. A merged account that never had encryption set up needs no code: that first OpenID sign-in sets encryption up. See [When the recovery code is needed](#when-the-recovery-code-is-needed).

The app never sees the password Skapi makes, so it cannot pass it to `unlockEncryption(password:)`. A session restored at launch opens from this device's Keychain, see [Remembering this device](#remembering-this-device). When there is no remembered key (for example with `persistDevice: false`), call `openIdLogin()` again to unlock a restored session of an OpenID user.

## Remembering this device

skapi-js keeps the user's master key in the browser (IndexedDB) after a password unlock, so a returning visitor does not type the password again. skapi-swift does the same with the Keychain:

- After a password unlock (login, `verifyMFA`, `openIdLogin`, `unlockEncryption` or `unlockEncryptionWithRecoveryCode`), the master key is saved in the Keychain under a service of its own, **on this device only** (`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`): it is not backed up and does not sync to the user's other devices.
- When the app launches and restores the session, encryption is unlocked from that key, without the password. Calls that need it wait for the unlock to finish.
- [logout](/api-reference/authentication#logout) removes it. So does `lockEncryption(forgetDevice: true)`; a plain `lockEncryption()` forgets the keys in memory only, and the next launch unlocks again.
- If the key no longer opens the keyring (for example after the password changed on another device and the old wrap was removed), the session stays locked: unlock it with the password (an OpenID user calls `openIdLogin()` again).

`persistDevice: false` turns this off: a restored session then stays locked until `unlockEncryption(password:)`, or, for an OpenID user, until `openIdLogin()` is called again. `deviceKeyStorage:` keeps the key in your own [`SkapiStorage`](/introduction/getting-started#keeping-users-signed-in) instead of the Keychain.

Anyone who can read this app's Keychain items on an unlocked device can open the user's encrypted data, the same as anyone who can use their browser profile with skapi-js. For data that must need the password every time, set `persistDevice: false`.

## Reading what you cannot decrypt

A private record that cannot be decrypted comes back with `data: null` and a reason:

| reason | |
|---|---|
| `NO_SESSION_KEY` | encryption is locked |
| `NOT_A_RECIPIENT` | the record was not shared with you; `encrypted["recipients"]` lists who it was |
| `ENCRYPTION_DISABLED` | this `Skapi` object was made without `encryption` |
| `BAD_KEY` / `CORRUPT` / `BINDING_MISMATCH` | the stored key or data does not open |
| `DATA_UNAVAILABLE` | the stored data could not be downloaded |
| `UNSUPPORTED_VERSION` | made by a newer SDK |

With `withheld: .sentinel`, `data` is `{"__skapi_no_access__": true, "reason": ...}` instead of `null`; [isWithheld(_:)](/api-reference/encryption#iswithheld) tells it apart. Writing such a value back throws `ENCRYPTION_CANNOT_REWRITE_WITHHELD`.

## Changing a password

[changePassword](/authentication/password) adds a wrap under the new password **before** the password changes. Encryption must be unlocked, or it throws `ENCRYPTION_LOCKED` and the password stays as it was. Right after launch, `changePassword` first waits for the unlock from this device's Keychain to finish, so a session that is being unlocked is not taken for a locked one.

A **reset** ([forgotPassword](/api-reference/authentication#forgotpassword) and [resetPassword](/api-reference/authentication#resetpassword)) proves the e-mail address, not the old password, so it cannot open the keyring. After a reset, the user's encrypted data opens with their encryption recovery code (or on a device still signed in and unlocked, which can also make a new code), see [When the recovery code is needed](#when-the-recovery-code-is-needed).

### Changes from two devices at once

A password change (and the cleanup of the old password's wrap after it), an encryption recovery code used with `unlockEncryptionWithRecoveryCode`, and a new one from `regenerateEncryptionRecoveryCode()` each change the user's keyring. Each reads the latest keyring again right before it saves, keeps what another device added in the meantime, and applies only its own changes: the wraps it adds and the wraps it removes. A wrap another device just added, for example the new password's wrap from a `changePassword` there, stays, and a wrap this device removed is not written back. With one device, nothing is different.

## When the recovery code is needed

**Why it exists.** The key to a user's encrypted records is locked with their password, on their device. Skapi never sees a password user's password, so Skapi cannot open that user's encrypted data. [OpenID users](#openid-users) in an app with encryption on are different: their key is locked with the password Skapi makes for the account. A password reset proves the user controls their e-mail, not that they know the old password, so after a reset nothing can open the key except the [encryption recovery code](#encryption-recovery-codes), or a device still signed in and unlocked (or one that unlocks from its Keychain at launch), which can also make a new code. That is on purpose.

Skapi never stores the code. Your app gets it once, from [getConnectionInfo()](#encryption-recovery-codes) in `"encryption_recovery"` after the user's first sign-in with encryption on, and each recovery unlock returns the next one in `"encryptionRecoveryCode"`. Your app must show it to the user and tell them to keep it. Every use issues a new code, and the old one stops working.

The rule is the same for password accounts and for [OpenID](/authentication/openid) accounts.

**The code is needed once, in these cases:**

| Case | What the user does |
|---|---|
| **After a forgotten-password reset** ([forgotPassword](/api-reference/authentication#forgotpassword), then [resetPassword](/api-reference/authentication#resetpassword)) | Sign in with `login(email:password:)` and the new password, then `unlockEncryptionWithRecoveryCode(code, password: newPassword)`. |
| **After a password account is merged with OpenID** ([openIdLogin](/api-reference/authentication#openidlogin) with [`merge`](/authentication/openid#merging-with-an-existing-account)), only when the account already had encryption set up (it signed in with its password while encryption was on). Otherwise that first OpenID sign-in sets encryption up and no code is needed. | Sign in with `openIdLogin()`, then `unlockEncryptionWithRecoveryCode(code)`. A user who still knows the old password can call [unlockEncryption(password:)](/api-reference/encryption#unlockencryption) with it instead. |
| **OpenID accounts, rare:** the project's OpenID logger was deleted and registered again | Sign in with `openIdLogin()`, then `unlockEncryptionWithRecoveryCode(code)`. Only the code works here. |
| **OpenID accounts, rare:** each change of the server key Skapi uses for OpenID sign-in | Sign in with `openIdLogin()`, then `unlockEncryptionWithRecoveryCode(code)`. Only the code works here. |

After that one unlock, every later sign-in opens encryption by itself: after a reset, `login(email:password:)` with the new password; after a merge, a logger registered again or a server key change, `openIdLogin()` on any device (when the unlock was made in an `openIdLogin()` session, see below).

**The code is not needed:**

- A normal sign-in, with a password or with OpenID, on any device.
- [changePassword](/authentication/password#changing-the-password) while signed in. The SDK moves the key to the new password by itself (see [Changing a password](#changing-a-password)).
- Turning encryption off and on again in your app.

**After a reset**, the user signs in with the new password and passes it with the code:

```swift
try await skapi.login(email: "user@example.com", password: "new password")   // encryption stays locked
let res = try await skapi.unlockEncryptionWithRecoveryCode("XXXX-XXXX-XXXX-XXXX-XXXX-XXXX-XXXX", password: "new password")
// res["repaired"]: true, the key is now locked under the new password
if let newCode = res["encryptionRecoveryCode"]?.string {
    showRecoveryCode(newCode)   // a NEW code: the one just used no longer works
}
```

`password` is checked first, see [Encryption recovery codes](#encryption-recovery-codes).

**After a merge, a logger registered again or a server key change**, the user signs in with `openIdLogin()` and the app passes the code only:

```swift
_ = try await skapi.openIdLogin(token: token, id: "google")
_ = await skapi.getEncryptionStatus()["status"]   // "locked"
let res = try await skapi.unlockEncryptionWithRecoveryCode("XXXX-XXXX-XXXX-XXXX-XXXX-XXXX-XXXX")
if let newCode = res["encryptionRecoveryCode"]?.string {
    showRecoveryCode(newCode)   // a NEW code: show it
}
```

The records open, and the SDK also locks the key with the OpenID sign-in, so every later `openIdLogin()`, after a sign-out or on another device, opens encryption without the code. `unlockEncryption(password:)` with the old password does the same after a merge. `repaired` is `false` here: it only reports a key locked under a `password` you passed. Leave `password:` out in this session: it is not checked there, and passing one replaces the old password locks with that string, so the old password stops opening the records (OpenID sign-in still does).

This works only in the session that `openIdLogin()` signed in (also when it finished with [verifyMFA](/api-reference/authentication#verifymfa)). A session restored at launch cannot do it. There the unlock opens the records, and the key is kept in this device's Keychain until [logout](/api-reference/authentication#logout) removes it (with `persistDevice: false`, for this session only; see [Remembering this device](#remembering-this-device)). No lock is added for the OpenID sign-in, so the next `openIdLogin()`, on another device or on this one after a sign-out, leaves encryption locked and needs the code again (the new one the unlock returned). Call `openIdLogin()` first, then unlock.

**OpenID accounts after a forgotten-password reset.** A reset gives the account a password of its own (see [A password of their own](/authentication/openid#a-password-of-their-own)). In an app with encryption on, `openIdLogin()` is then refused. The usual error is `ACCOUNT_EXISTS` (`The account already exists.`), and calling again with `merge` does not help. `INVALID_REQUEST` (`This account has its own password. Update the app to the latest Skapi SDK to sign in with OpenID, or sign in with the password.`) appears only when that password was set while the app had encryption off, through a 2.8.0 OpenID sign-in and a reset code sent to the e-mail the provider shares. Updating the SDK does not change this in an encryption app: the user signs in with `login(email:password:)` and the new password, and follows the reset case above. In an app without encryption, from skapi-swift 2.8.0, both sign-ins work only when the reset code went to the e-mail the OpenID provider shares; see [A password of their own](/authentication/openid#a-password-of-their-own).

**If the code is lost.** While the user is still signed in and unlocked on some device (one that unlocks from its Keychain at launch counts), call [regenerateEncryptionRecoveryCode()](/api-reference/encryption#regenerateencryptionrecoverycode) there for a new code. Do it before any password reset: a reset signs every other device out within a day. After a reset with no code and no device still unlocked, the encrypted records cannot be opened again. With `recovery: .none` there is no code at all.

## Encryption recovery codes

**When a user forgets their password and resets it, they lose access to their encrypted private records, unless they saved their encryption recovery code.** The code is the only way back, apart from a device still signed in and unlocked, which can make a new code (see [If the code is lost](#when-the-recovery-code-is-needed)). It is not the code `forgotPassword()` e-mails: that one resets the account password, this one unlocks the encrypted data.

There are two ways to get one, and both work only while the user still has access:

1. **Shown once, at setup.** The first login with encryption on, with a password or with [openIdLogin](#openid-users), creates the code. The next [getConnectionInfo](/api-reference/connection#getconnectioninfo) returns it in `"encryption_recovery"`, one time only:

```swift
try await skapi.login(email: "user@example.com", password: "password")
let recovery = try await skapi.getConnectionInfo()["encryption_recovery"]
if let code = recovery?["code"]?.string {
    showRecoveryCode(code)   // "XXXX-XXXX-XXXX-XXXX-XXXX-XXXX-XXXX": ask the user to save it now
}
// first time: {"code": "XXXX-...", "message": "This is your encryption recovery code. Save it now: it is shown only this once. ..."}
// after that: {"code": null, "message": "Your encryption recovery code was shown once and cannot be shown again. Call regenerateEncryptionRecoveryCode() to get a new one."}
```

2. **A new one, any time, with [regenerateEncryptionRecoveryCode()](/api-reference/encryption#regenerateencryptionrecoverycode).** It needs the user signed in and unlocked, and the old code stops working.

How and when to use the code, with [unlockEncryptionWithRecoveryCode(_:password:)](/api-reference/encryption#unlockencryptionwithrecoverycode), is in [When the recovery code is needed](#when-the-recovery-code-is-needed). It returns:

```swift
// {"status": "unlocked", "repaired": true, "encryptionRecoveryCode": "<a new code>"}
```

In `unlockEncryptionWithRecoveryCode(_:password:)`, `password` is checked first. Before anything is changed, the SDK asks the sign-in service whether it is the account's current password. When it is not, the call throws `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`) and nothing changes: the keyring, the saved encryption recovery code and the session stay as they were, so a typo cannot leave the data sealed under a password nobody knows. Too many tries in a row throw `REQUEST_EXCEED`. The check does not sign the user in again: the session, its stored tokens and your login listeners are left alone. A session that [openIdLogin](#openid-users) signed in is not checked this way, because the app never saw the account's password: leave `password:` out there (see [When the recovery code is needed](#when-the-recovery-code-is-needed)).

Using a code replaces it: save the new one. With `recovery: .none` no code is ever made.

## Sharing a record

The owner shares an encrypted record with the usual [grant](/database/private#granting-access):

```swift
try await skapi.grantPrivateRecordAccess(["record_id": .string(recordId), "user_id": "<user id>"])
```

skapi-swift fetches the other user's public key, wraps the record's key to it and writes that onto the record, then grants access. The other user reads the record with their own session; the owner does not need to be online.

Removing access also replaces the record's key and re-encrypts its data and its encrypted files, so the removed user cannot read later versions. It cannot take back what they already read. The files are encrypted under the new key and uploaded first, then one write puts the new key on the record and deletes the old copies, and only then is the access removed. If any step fails, the new copies are deleted and the record, its files and its access stay as they were.

- Only the owner can share or remove access on an encrypted record.
- The owner can do this from any device. Before sharing, removing access, updating or attaching files, skapi-swift checks that the record's key it holds is still the one on the record, and reads the record again when another session changed it.
- An update that does not state the `table` reads the record's access group before it writes `data`, so a record another device made non-private is not encrypted again.
- The other user must have signed in once with encryption on, so that they have a key. Otherwise the grant throws `ENCRYPTION_RECIPIENT_HAS_NO_KEY` and changes nothing.
- The first key seen for a user is remembered (pinned). If it later changes, sharing with them throws `ENCRYPTION_PEER_KEY_CHANGED`: confirm the new fingerprint with that user, then [pinPeerKey(userId:fingerprint:)](/api-reference/encryption#pinpeerkey).
- With `trustPolicy: .strict`, no key is trusted until you pin it, which closes the forged-key risk in [the claim](#the-security-claim-exactly). Users compare fingerprints out of band: `await skapi.getEncryptionStatus()["fingerprint"]`.

## Changing the access group

Moving a record out of `"private"` writes its data back in the clear, and its encrypted files are uploaded again in the clear. Moving it into `"private"` encrypts the data, and the files already on it are encrypted as well. Either way, every grant on the record is removed, as for any private record.

## Files

Files uploaded to an encrypted private record are encrypted too. [getFile](/database/files#downloading-files) and `downloadFile` decrypt them; read the record first in the session, so its key is known. In the record's `bin` they are marked `"encrypted": true`, with the plaintext `size` and the stored size in `stored_size`. A link from `getFileEndpoint` downloads the encrypted bytes.

## Limits

- **Size.** Encryption adds about a third, so a single record holds about 1.5 MB of data instead of 2 MB; more throws `ENCRYPTED_DATA_TOO_LARGE`. An update over 256 KB once encrypted is stored as a file next to the record; [postRecords](/api-reference/database#postrecords) refuses such updates, save them with `postRecord`. A record holding more than one such file (left by older SDKs) is read from the newest, and the extra files are removed on its next update.
- **Whole updates only.** `data` is one sealed value, so changing one field means read, change, write. Updating a record without `data` (only its index, tags, and so on) is fine.
- **Reserved names.** `__skapi_enc__` in record data, `__skenc__` in a file field name, and the table `__skapi__keyring` (where each user's keyring lives).
- **One project.** Encrypted records cannot be written to another project through `service`/`owner`; use a separate `Skapi` object.
- **Server-side reads.** Nothing on the server can read encrypted data: no search on it, and the project owner sees `data` withheld.
