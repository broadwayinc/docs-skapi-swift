# Version History

### Current version: 2.9.12

```swift
.package(url: "https://github.com/broadwayinc/skapi-swift.git", from: "2.9.12")
```

**2.9.12**

- **`getTables` tells when a table last changed.** `last_updated` is the time a record in the table was last added, edited, moved to another access group, or deleted. See [getTables](/database/index-tags#gettables).
- **`getTags` can list the least used tags first**, with `ascending: true` in `FetchOptions`. Without a table and a tag it was ignored and the most used tags always came first.
- `skapiVersion` reads `"2.9.12"`.

**2.9.11**

- **`getIndexes` works without a `table`.** It then lists the indexes of every table, and `index` and `order` search all of them: `getIndexes(["index": "price"])` gives the index `price` of each table that has one, `getIndexes(["index": "price."])` what is nested under it. An index of the same name in two tables is two entries, each with its own `table` and numbers. See [Tags and indexes](/database/index-tags).
- **`getTags` and `getIndexes` give the numbers of each access group.** A tag has `number_of_records_in_access_group_*`, like a table in `getTables`. An index has `access_groups` with all its numbers for each group.
- `skapiVersion` reads `"2.9.11"`.

Backend (ships with the API, not the SDK):

- **`getTags` and `getIndexes` list and count only the records the caller may read**: the access groups the caller may read and the private records that are the caller's own or shared with them. The project owner still gets every record.
- **`getTags` with a `tag` and the condition `>=` and no `table` is a 'starts with' search** in every table. It returned the exact tag only.
- **A private listing can be searched.** `getRecords` on a table's `private` group finds the user's own private records and those shared with them by `tag`, by `index` and by both. For anyone but the project owner and admins these searches returned an empty list.
- **`>` and `<` on an index leave out the value itself, and nothing else**, in `getRecords` and `deleteRecords`. With a whole number they skipped decimals next to it (`> 5` missed `5.5`), and with a decimal number or text they found the value itself.
- **Counts stay exact.** The counts of tables, tags, indexes and references no longer change when the server handles the same change twice or in another order.
- **A record can have as many tags as fit into it.** All data and tags of a record together can take 400 KB.
- **A record moved to another table no longer leaves its tags counted in the old one.**

**2.9.9**

Fix:

- **A list that is started over while a page is still loading is whole.** When the same query was read from its first page again (`fetchMore` off) before the answer to an earlier `fetchMore` call had arrived, that late answer moved the new list's place: pages were skipped, or the same page came back on every call and the list never ended. A late answer now stays with the list it was asked for.
- `skapiVersion` reads `"2.9.9"`.

**2.9.8**

Fix:

- **A long-running app no longer slows down as it saves records.** The SDK remembers which record each unique ID belongs to. It kept every one it had seen and went through all of them for each record posted or deleted, so an app that saves tens of thousands of records with a unique ID, such as one that imports files for days, became slower with every record. It now finds a record's unique IDs at once, however many it remembers.
- **The remembered unique IDs take a limited part of the memory.** The SDK estimates how much memory is free and uses at most about 1% of it for them, forgetting the oldest first. A forgotten unique ID still works: the server looks it up.
- `skapiVersion` reads `"2.9.8"`.

**2.9.7**

Fix:

- **A finished request settles its poll sooner.** When a status message said that a request was over but the read right after it still found it running, the poll went back to its once-a-minute read, so the result could be up to a minute late. It now reads at your interval until it has the result. See [Status push](/api-bridge/forward-request#status-push).
- **The last piece of a streamed answer is waited for.** A poll with `onStream` that reads right when the stream ends checks that it has every piece, and reads up to two more times when one is still missing.
- `skapiVersion` reads `"2.9.7"`.

**2.9.6**

Changed:

- **Status push is on by default.** A queued request of a signed-in user (one with a `queue`, or with `poll` or `stream`, which make one) is now sent with `"notify": true` unless you pass `notify` yourself, so its poll reads the request when its status changes, plus once a minute, instead of at every interval. While such a poll runs, the SDK opens a realtime connection if your app has none, and closes it 10 minutes after nothing uses it. `"notify": false` keeps it off. With no user signed in nothing is sent, and when the reply does not say `"notify": true` the poll runs at its interval as before. See [Status push](/api-bridge/forward-request#status-push).
- `skapiVersion` reads `"2.9.6"`.

New for tickets. These run on the server, so your app uses them through `consumeTicket()` with any version of the SDK:

- A `request` can wait up to 300 seconds for a slow API, can read a form-encoded webhook body, and `calculate` can count the items of a list. See [Actions](https://docs.skapi.com/tickets/actions.html).
- `send_email` can set the Reply-To, no longer trims its address, and marks every e-mail as sent by a program. See [send_email](https://docs.skapi.com/tickets/actions.html#mail-send-an-e-mail).
- An e-mail run reads the sender checks (`spf`, `dkim`, `dmarc`, `envelope_from`). See [An e-mail to your project](https://docs.skapi.com/tickets/conditions.html#an-e-mail-to-your-project).

**2.9.5**

The version number now follows skapi-js: 2.9.1 to 2.9.4 were not released for this SDK, and everything in them that concerns it is here.

Fix:

- **Public records are readable by everyone, as the docs say.** [getRecords](/api-reference/database#getrecords) threw `REQUIRE_LOGIN` for a caller who was not signed in unless the project had turned Require Login off, and a project that never set it counted as on. The SDK no longer looks at the setting. Records in any other access group are protected by the server as before. See [Reading while signed out](/database/introduction#reading-while-signed-out).
- `skapiVersion` reads `"2.9.5"`.

New for tickets. These run on the server, so your app uses them through `consumeTicket()` with any version of the SDK:

- A ticket can read records, send a push notification, convert a value (base64, JSON text) and calculate with numbers. See [Actions](https://docs.skapi.com/tickets/actions.html).
- A ticket can run by itself when a record is created, when a user signs up, or when an e-mail arrives at the project's email alias. Such a ticket answers a call with `EVENT_ONLY`. See [Event](https://docs.skapi.com/tickets/conditions.html#event).
- `${ticket[now]}` is the time at which an action runs.

**2.9.0**

Changes:

- **[disableMFA](/api-reference/authentication#disablemfa) needs proof.** Turning two-step login off now takes a current code from the authenticator app or the account's password: `disableMFA(code: "123456")` or `disableMFA(password: password)`, so a phone left signed in cannot switch the second step off. A wrong code throws `INVALID_CODE`, a wrong password `INCORRECT_USERNAME_OR_PASSWORD`, and two-step login stays on. The password is checked without touching the current session. In a session signed in with `openIdLogin()` the user gives a code (a password is refused). An account with two-step login off already returns `SUCCESS: MFA has been disabled.` without a check. **Breaking:** `disableMFA()` with neither throws `INVALID_PARAMETER`; add the user's code or password to the call. The same holds in skapi-js and the Python and Kotlin/Java SDKs of this version. See [Checking and turning it off](/authentication/mfa#checking-and-turning-it-off).
- **[enableMFA](/api-reference/authentication#enablemfa) can sign out other devices.** Pass the account's `password` with the code, `enableMFA(code: "123456", password: password)`, and the account is signed out on every other device while this one stays signed in, so a phone or computer signed in before two-step login was on cannot carry on without the code. A wrong password throws `INCORRECT_USERNAME_OR_PASSWORD` and nothing changes. Without `password` it works as before. The same holds in skapi-js and the Python and Kotlin/Java SDKs of this version. See [Signing out other devices](/authentication/mfa#signing-out-other-devices).
- **Docs: two-step login and OpenID accounts.** Every case of an OpenID account with an authenticator app is now on one page: when `openIdLogin()` asks for the code, when it refuses and the user signs in with the password, and what record encryption, merging and turning it off change. See [Two-step login and OpenID accounts](/authentication/mfa#two-step-login-and-openid-accounts).
- `skapiVersion` reads `"2.9.0"`.

**2.8.0**

New:

- **`senderType` on realtime messages.** [`RealtimeEvent`](/api-reference/realtime#realtimeevent) has a new field `senderType` (and `event.json` the key `"sender_type"`): `"owner"` (the project owner), `"admin"` (access group `90` to `99`) or `"user"`, on `"private"` and `"message"` events (`nil` on notices and connection events). It is set by the server from the sender's login, so an app can show an admin's message as official and know no user can imitate it. See [Trusting the Sender](/realtime/trust).
- **A changed access applies at once.** When an admin lowers a user's access group, blocks or disables them, the server refuses the user's old login at once (blocked: `INVALID_REQUEST` "The account has been blacklisted."); for a lowered access group the SDK refreshes the login and sends the request again by itself, so the user carries on with the new access group.
- **No password reaches the app in OpenID sign-in.** Before, the server sent [openIdLogin](/api-reference/authentication#openidlogin) a password made for the account, and that password never changed, so anyone who saw it once could sign in as the user without the provider. Now the server checks the provider's token and the account, then sends a sign-in proof that lives 5 minutes and works for that one account only; the SDK finishes the sign-in with it and the login tokens come straight to the app. Parameters and return value are unchanged. A refused or expired proof throws `INVALID_REQUEST` (`The OpenID sign-in could not be completed. Please try again.`). If the account changes while the sign-in is being completed (for example a password reset finishes at the same moment), it throws `INVALID_REQUEST` (`The account changed during the OpenID sign-in. Please try again.`); signing in again works. `ACCOUNT_EXISTS` (`The account already exists.`) still means: ask the user, then call again with `merge`; the server now sends it itself. Accounts with an authenticator app, and objects made with `encryption`, sign in as before. See [OpenID Login](/authentication/openid).
- **`openIdLogin()` works against a server not yet updated.** When the server does not know the 2.8.0 sign-in and refuses it, the SDK tries once more the older way, so the user still signs in.
- **A merge also signs the account out on every device.** Merging into an existing account replaces its password, as before, and now also signs it out on every device and turns off an authenticator app (the user can set one up again once signed in). If the account's e-mail is not the e-mail the OpenID provider shares, it stops counting as verified (the user can verify it again once signed in). After a merge the user can give the account a password of their own with a password reset; it works next to OpenID sign-in only when the reset code went to the e-mail the provider shares. See [Merging](/authentication/openid#merging-with-an-existing-account).
- **Existing OpenID accounts are signed out on other devices once.** Existing OpenID accounts, including ones created or merged by earlier SDK versions, are moved to the new sign-in on their first OpenID sign-in from 2.8.0, and that one time the account is signed out on its other devices. An authenticator app the user set up stays on. Only an account taken over through a merge, or one that was not proven to belong to the user, gets its authenticator app turned off. See [Existing accounts](/authentication/openid#existing-accounts).
- **A new OpenID account's e-mail is verified only when the provider says so.** An account created by `openIdLogin()` gets its e-mail marked verified only if the provider says the e-mail is verified, or does not say either way.
- **OpenID users can set a password of their own** with [forgotPassword](/api-reference/authentication#forgotpassword) and [resetPassword](/api-reference/authentication#resetpassword). The password works next to OpenID sign-in only when the reset code went to the e-mail the OpenID provider shares. Otherwise the account's existing sessions stop being renewed, so the user signs in again, and in an app without encryption the next OpenID sign-in takes the account over again (after `ACCOUNT_EXISTS` and a merge when the account's e-mail is not the provider's), which replaces that password and signs the account out on every device. With `encryption`, OpenID sign-in is refused after a reset (usually `ACCOUNT_EXISTS`, and calling again with `merge` does not help), and the user signs in with the password. See [A password of their own](/authentication/openid#a-password-of-their-own).
- **An unverified e-mail is refused when the logger identifies users by e-mail.** If the OpenID logger is set up to identify users by e-mail and the provider says the user's e-mail is not verified, `openIdLogin()` throws `INVALID_REQUEST` (`The OpenID provider has not verified this e-mail.`).
- **An account with its own password and an authenticator app signs in with the password.** `openIdLogin()` throws `INVALID_REQUEST` (`This account signs in with its password and an authenticator app code. Sign in with the password.`). Other accounts with an authenticator app still get `MFA_REQUIRED`, then [verifyMFA](/api-reference/authentication#verifymfa).
- `skapiVersion` reads `"2.8.0"`.

Fixes and changes:

- **OpenID users' encryption works out of the box.** Earlier pages of this site said OpenID accounts cannot use encryption and stay locked with `OPENID_UNSUPPORTED`. That never happened: the check read an account field that nothing sets, so an OpenID user's encryption is set up and unlocked with the password their sign-in uses, like any other user's, and the first OpenID sign-in creates their encryption recovery code. The unused check and the `OPENID_UNSUPPORTED` reason of [getEncryptionStatus](/api-reference/encryption#getencryptionstatus) are removed. Nothing changes for any sign-in. See [OpenID users](/database/encryption#openid-users).
- **[unlockEncryptionWithRecoveryCode](/api-reference/encryption#unlockencryptionwithrecoverycode) checks `password` first.** It re-seals the keyring under `password` and removes the older password wraps, so a typo used to leave the data openable only with the new encryption recovery code. Now, when `password` is not the account's current password, it throws `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`) and nothing changes. Too many tries throw `REQUEST_EXCEED`. The check leaves the session, its stored tokens and the login listeners alone. A session that `openIdLogin()` signed in is not checked, since the app never saw its password. See [Encryption recovery codes](/database/encryption#encryption-recovery-codes).
- **Keyring changes from two devices no longer erase each other.** A password change and the cleanup after it, an encryption recovery code used or made again: each reads the latest keyring right before it saves, keeps what another device added, and applies only its own changes. Before, a change from one device could remove a wrap another device had just added, for example the new password's wrap from `changePassword`. With one device, nothing is different. See [Changes from two devices at once](/database/encryption#changes-from-two-devices-at-once).
- **An OpenID user needs the encryption recovery code once, not at every sign-in.** With encryption on, after a password account that already had encryption set up was merged with OpenID (the key still locked under the old password), after the project's OpenID logger was deleted and registered again, or after Skapi changed the server key the OpenID sign-in is made with, `openIdLogin()` signed in with encryption locked, and an unlock with [unlockEncryptionWithRecoveryCode(_:password:)](/api-reference/encryption#unlockencryptionwithrecoverycode) (or, after a merge, [unlockEncryption(password:)](/api-reference/encryption#unlockencryption) with the old password) held on this device only, so the next `openIdLogin()` on another device asked for the code again. Now, in a session `openIdLogin()` signed in, that unlock also locks the key under the password the OpenID sign-in uses, so every later `openIdLogin()` on any device opens encryption without the code. The SDK keeps that password in memory for the signed-in session only, never in storage, the Keychain, logs or requests, and forgets it at sign-out or any other sign-in. The other locks on the key are kept, except that `unlockEncryptionWithRecoveryCode` replaces the recovery lock with the new code's, and a `password:` passed to it replaces the password locks with one under that password. Password sign-ins are unchanged. Pass the code only in that session: `unlockEncryptionWithRecoveryCode(code)`. See [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed), which lists every case where the code is needed.
- **`changePassword` right after launch waits for the unlock.** It now waits for the unlock from this device's Keychain to finish before it checks that encryption is unlocked, so calling it right after launch no longer throws `ENCRYPTION_LOCKED` for a session that was being unlocked. See [Changing a password](/database/encryption#changing-a-password).

**Server changes, for every SDK version**

- **OpenID sign-in on an account with its own password needs 2.8.0.** skapi-swift 2.7.0 and older keep signing in with OpenID as before, except on an account that holds a password of its own after a password reset whose code went to the e-mail the OpenID provider shares (set up through a 2.8.0 OpenID sign-in in an app without encryption): there the server answers `INVALID_REQUEST` (`This account has its own password. Update the app to the latest Skapi SDK to sign in with OpenID, or sign in with the password.`). Blocked, disabled and unconfirmed accounts are refused as before.
- **Realtime send limits.** The project owner can limit how many realtime messages and how many notifications each user sends in a minute, on the **Users** page of the dashboard. Empty means no limit (the default) and `0` stops users from sending any. Admins and the owner are never limited. A refused message reaches the sender's realtime callback as an `"error"` event. See [Send Limits](/realtime/limits).
- **A realtime message must come from a login of the same project.** The server used to accept a valid login of another project in the same region, so its user could message this project's users. Such a message is now refused with `Invalid token.`

**Server changes of 2026-11-25, for every SDK version**

- **A record above your access group needs a grant.** A record may sit in an access group above its user's own only when it references a record the user was granted with `grantPrivateRecordAccess`, and at most at that record's access group. Being able to read the referenced record, or having uploaded it, is no longer enough: a reference to a public record used to let any signed-in user post into any access group. Refused with `User has no access to this group. A record above your access group must reference a record you were granted, and stay at or below that record's access group.`, or `User has no access to this group. A private record lends no access group: a record that references it can be at most your own access group, or private.` when the referenced record is private. The same check runs on an update that keeps such a record's reference. Admins and the project owner are not checked. See [References](/database/reference).
- **Private access keys through a reference check the link.** A key asked for with a reference is given only when the private record references that record directly, and you uploaded it or were granted it (a grant on the private record itself is enough too). Before, any record of your own could be named, which gave a key to any private record. See [Private records](/database/private).
- **Listing private access grants needs access to the data.** A record's grants are listed only for its uploader, the users it was shared with, the users with private access to the record it references, the project owner and admins in access group `99`; a user's grants only for that user, the project owner and admins in access group `99`. Anyone else gets `User has no access to list the private access of this record.` (or `of this user.`). See [Listing grants](/database/private#listing-grants).
- **A record read through the record it references comes with a key for its own files.** It used to come with the referenced record's key, so its files failed to load for up to an hour.

**2.7.0**

skapi-swift 2.7.0 is aligned with skapi-js 2.7.0 (and its 2.5.0 request status push). There was no 2.5.0 or 2.6.0 release of skapi-swift: 2.7.0 is the first release after 2.4.4.

Fixes:

- **The package builds for macOS and iOS again.** 2.4.4 did not compile on Apple platforms (`invalid redeclaration of 'out'` in CryptoPrimitives.swift, and `reference to captured var 'self' in concurrently-executing code` in Lifecycle.swift with Swift 5.10), so apps could not add it. Both are fixed; checked with Swift 5.10 and 6.4.
- **A passing failure no longer says the project does not exist.** The first call of a Skapi object reads the project's endpoint list from the CDN. Any failed read of it threw `NOT_EXISTS` ("The project ID does not exist"), so a login could fail once with `NOT_EXISTS` and work when tried again. Now only a missing list (the CDN answers 403 or 404) throws `NOT_EXISTS`; a server fault throws `SERVER_ERROR`, a rate limit `RATE_LIMITED`, a cut-off answer `NETWORK_ERROR`, and no answer in time `TIMEOUT`, all safe to try again.
- **Request status frames no longer reach your realtime callback.** The server sends a `CSR_STATUS` frame to every realtime connection of a user whose forwarded request was sent with `notify`, also when another app of the same user (a web app on skapi-js) sent it. skapi-swift handed it to the [connectRealtime](/api-reference/realtime#connectrealtime) callback as a `"private"` event with no sender; it now goes to [onRequestStatus](/api-reference/api-bridge#onrequeststatus) only.
- **Polls survive a bad network.** [forwardRequestPoll](/api-reference/api-bridge#forwardrequestpoll), [forwardRequestStream](/api-reference/api-bridge#forwardrequeststream), and [forwardRequest](/api-reference/api-bridge#forwardrequest) with `poll` or `stream` ended with the first failed check. A check that fails on the way (`NETWORK_ERROR`, `TIMEOUT`, `RATE_LIMITED`, `TOO_MANY_REQUESTS`, `SERVER_ERROR`, or no sign-in token) is now tried again, waiting twice as long each time up to 30 seconds. A `401` refreshes the token once. While signed out the poll waits for a sign in. Only the server's own answer ends it.
- **Server failures and rate limits are told apart from refusals.** A status of 500 or above (except 501) throws `SERVER_ERROR`, with the server's answer in `cause`, instead of whatever code its body carried. A "too many requests" answer without a wait time throws `RATE_LIMITED` (was `ERROR`); for a file upload it is `TOO_MANY_REQUESTS`. See [Errors](/introduction/errors).
- **A token refresh that gets no answer no longer holds every call.** A call waits at most 15 seconds for it, then throws `TIMEOUT`; the user stays signed in and the next call starts a new refresh. The refresh after a profile change ([updateProfile](/api-reference/authentication#updateprofile), [verifyEmail](/api-reference/authentication#verifyemail), [lastVerifiedEmail](/api-reference/authentication#lastverifiedemail), [getProfile(refreshToken: true)](/api-reference/authentication#getprofile)) waits as long as it takes, as in skapi-js, and a slower refresh that started before the change can no longer bring back the old profile.
- **Cancelling a task takes its request off the network.** The call throws `ABORTED`, also while it waits for a token refresh or a `429` wait time. Before, the request ran on until it finished.
- **The package builds on Linux** with Swift 5.10 (WebSocket send and receive use the async forms).

New:

- **`cref` on [forwardRequest](/api-reference/api-bridge#forwardrequest)**: your own reference for a request, handed back by the reply and every read. See [Finding a request again](/api-bridge/forward-request#finding-a-request-again).
- **[forwardRequestStatus](/api-reference/api-bridge#forwardrequeststatus)**, **[forwardRequestQueueCounters](/api-reference/api-bridge#forwardrequestqueuecounters)** and **[forwardRequestRead](/api-reference/api-bridge#forwardrequestread)**: where many requests stand in one call, the counters of up to 20 queues, and one request in full whatever its state.
- **`ifAbsent` on [forwardRequestFinalize](/api-reference/api-bridge#forwardrequestfinalize)**: store only when no result is stored yet (`{"finalized": false, "reason": "exists"}` otherwise).
- **`fields: "ids"` and `after` on [forwardRequestHistory](/api-reference/api-bridge#forwardrequesthistory)**, and `cref` on its rows.
- **`deadline`** (milliseconds, then `TIMEOUT`) on [forwardRequestHistory](/api-reference/api-bridge#forwardrequesthistory), [forwardRequestStatus](/api-reference/api-bridge#forwardrequeststatus), [forwardRequestQueueCounters](/api-reference/api-bridge#forwardrequestqueuecounters) and [forwardRequestRead](/api-reference/api-bridge#forwardrequestread). `fresh` is accepted for code shared with skapi-js and changes nothing: skapi-swift never joins a read to another one. skapi-js's `signal` is the task's cancellation (`ABORTED`).
- **Request status push**: `notify` on [forwardRequest](/api-reference/api-bridge#forwardrequest), `notify:` on [forwardRequestPoll](/api-reference/api-bridge#forwardrequestpoll), and [onRequestStatus / isRequestStatusLive](/api-reference/api-bridge#onrequeststatus). See [Status push](/api-bridge/forward-request#status-push).
- `SkapiError.isTokenFailure`.
- `skapiVersion` reads `"2.7.0"`.

Changes on the server, for every SDK version:

- **`queue_exact` reads only the named queue on the server.** Requests queued before 2026-06-05 were stored under an older queue format and are not listed with `"queue_exact": true`; list the queue without it to see those. See [Exact queue matching](/api-bridge/forward-request#exact-queue-matching).

**2.5.0**

skapi-swift 2.5.0 has the record changes of skapi-js 2.6.0 and skapi-py 2.5.0. Never released: they ship in 2.7.0, so install 2.7.0 to use them.

New:

- **`source["can_modify_referencing_records"]`.** A record posted with `"source": ["can_modify_referencing_records": true]` lets its uploader change the `data`, `tags` and `index` of other users' records that reference it, or unlink them with `"reference": .null`, with [`postRecord`](/api-reference/database#postrecord) and the record's `record_id`. Nothing else of such a record can be changed this way, and private and read-only records are refused. The uploader can set it only when the record is created and can turn it off at any time; only the project owner and admins in access group `99` can turn it on for an existing record. A value other than a bool throws `INVALID_PARAMETER` (`"source.can_modify_referencing_records" should be type: <boolean>.`). Records come back with `source["can_modify_referencing_records"]` (`false` by default). See [Modifying referencing records](/database/reference#modifying-referencing-records).
- **`record["updated_by"]`**: the user ID of whoever made the record's last update when that was not its uploader (the referenced record's uploader, the project owner or an admin). Absent when the uploader made the last update. It is never listed in `source`. See [Who changed a record](/database/reference#who-changed-a-record-updated-by).
- A redacted `ip` reads as `""` (see below); `readonly`, `unique_id` and the `anonymous:` prefix of `user_id` read as before. A missing `ip` reads as `""` as well.
- `skapiVersion` reads `"2.5.0"`.

Fixes and changes on the server, for every SDK version:

- **A record's IP address is returned only to its uploader, the project owner and admins in access group `99`.** Everyone else reads `ip` as `""`, or `"0.0.0.0"` for a record a signed-out user posted from an IPv4 address, so its `user_id` still starts with `anonymous:`. See [The record](/database/fetch#the-record).
- **`"reference": .null` no longer lets a record into a higher access group.** A user can post a record in an access group above their own only when the request references a record (a reply to a record in that group). Unlinking with `"reference": .null`, or an update that keeps the record's reference but moves it to another access group, throws `User has no access to this group.` like any other post above the user's access group.
- **A record that stops referencing a record leaves its lists.** After its reference is removed or changed, it is no longer returned by [`getRecords`](/api-reference/database#getrecords) with the old `reference` (tag and private record reads included), nor by the old referenced record's uploader's [`getFeed`](/api-reference/users#getfeed).
- **Record files of type HTML, SVG, XML or JavaScript are downloaded instead of opened as pages.** Files attached to records are served with headers that keep a browser from running them. Images, video, audio and PDFs are not affected.

**2.4.4**

skapi-swift 2.4.4 matches skapi-js 2.4.4 and skapi-py 2.4.4. There was no skapi-swift 2.4.1 to 2.4.3 release.

- **A stalled file upload fails with `TIMEOUT` (`Upload timeout: ...`) instead of `NETWORK_ERROR`.** The limit was already how long a request goes with nothing moving, not its total time, so a slow upload that keeps moving is never cut off.
- **A request that stops moving fails with `TIMEOUT`.** When nothing is sent or received for `timeout` seconds, a call now throws `TIMEOUT` (`No response for 120 seconds.` with the default) instead of `NETWORK_ERROR`, so you can tell a dead connection from no connection. See [Errors](/introduction/errors).
- **Polling intervals under 1 second are refused.** The `poll` option of [`forwardRequest`](/api-reference/api-bridge#forwardrequest), the `poll` of [`forwardRequestPoll`](/api-reference/api-bridge#forwardrequestpoll) and the `poll` option of [`forwardRequestStream`](/api-reference/api-bridge#forwardrequeststream) now throw `INVALID_PARAMETER` (`"poll" should be a number of milliseconds, 1000 or more.`) for a value under `1000`; before, any number of 0 or more was accepted. `poll: 0` on [`forwardRequest`](/api-reference/api-bridge#forwardrequest) still means "do not poll", and `0` on [`forwardRequestPoll`](/api-reference/api-bridge#forwardrequestpoll) still means the default, 1000. The same rule as skapi-js 2.4.4.
- `skapiVersion` reads `"2.4.4"`.

skapi-js 2.4.3 (signed-out reads no longer sign out) and the 2.4.4 request queue change need nothing here: skapi-swift never signed out on a read, and it sends each request on its own instead of through a page-wide queue.

**2.4.0**

- First release of skapi-swift, the Swift version of skapi-js 2.4.0 and skapi-py 2.4.0.
