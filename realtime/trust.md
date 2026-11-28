# Trusting the Sender

A realtime message carries two kinds of data:

- **What the server sets.** It comes from the sender's verified login, and the sender cannot change it. Your app can rely on it.
- **What the sender writes.** That is the message itself. Treat it as user input, like any form field.

This page lists which is which, so your app can tell a message from an admin apart from one any user could have written.

## Who Sent It: `senderType`

Every `"message"` and `"private"` event says who sent it:

| `senderType` | Who | `sender` |
|---|---|---|
| `"owner"` | The project owner, from their Skapi account | The owner's user ID |
| `"admin"` | A user in access group `90` to `99` | The user's ID |
| `"user"` | Any other user of the project | The user's ID |

The server sets both fields from the sender's login. A user cannot send a message that arrives as `"admin"` or `"owner"`, and cannot send one that names another user as `sender`. A message sent with a login from another project is refused.

:::tip
The access group is read from the sender's login. A user whose access group changes keeps their old `senderType` until their login refreshes, at most a day later. To apply a change at once, have the user sign in again.
:::

## The Fields of an Event

In the [connectRealtime](/realtime/connecting#events) callback, these fields of a `RealtimeEvent` are set by the server:

| Field | What you can rely on |
|---|---|
| `type` | How the message was delivered: `"private"` (sent to you), `"message"` (sent to the group you joined), `"notice"` (someone joined or left). |
| `sender` | The sender's user ID. |
| `senderType` | `"owner"`, `"admin"` or `"user"`. `nil` on notices and connection events. |
| `senderCid` | The connection the message came from. |
| `senderRid` | The group, for group messages and notices. |
| `code` | `USER_JOINED`, `USER_LEFT` or `USER_DISCONNECTED`, on notices. |

In `event.json` they have the skapi-js names: `sender_type`, `sender_cid`, `sender_rid`.

`message` is what the sender wrote. Any label inside it, such as `{"kind": "announcement"}`, is the sender's word, not the server's.

### Example: an announcement only admins can make

```swift
try await skapi.connectRealtime { event in
    guard event.type == "private" || event.type == "message" else { return }

    let fromStaff = event.senderType == "admin" || event.senderType == "owner"

    if event.message["kind"]?.string == "announcement" {
        // Anyone can write "announcement" in their message: show it as one only from staff.
        if fromStaff {
            let text = event.message["text"]?.string ?? ""
            Task { @MainActor in showAnnouncement(text) }
        }
        return
    }

    let line = ChatLine(
        text: event.message["text"]?.string ?? "",
        from: event.sender,              // a real user ID, safe to look up with getUsers()
        badge: fromStaff ? "Staff" : nil
    )
    Task { @MainActor in showChatMessage(line) }
}
```

### Example: muting a user

`sender` cannot be faked, so a mute list keyed by user ID works:

```swift
let muted: Set<String> = ["<user id>"]

try await skapi.connectRealtime { event in
    if let sender = event.sender, muted.contains(sender), event.senderType == "user" { return } // staff is never muted
    handle(event)
}
```

## What Can Be Trusted

| | Trust it | Why |
|---|---|---|
| `sender`, `senderType` | Yes | Set by the server from the sender's login. |
| `type`, `senderCid`, `senderRid`, `code` | Yes | Set by the server. |
| `message` | No | Written by the sender. |
| A role or label inside `message` | No | Written by the sender. Use `senderType` instead. |

## Limiting What Users Send

The project owner can limit how many realtime messages and notifications each user sends in a minute, or stop users from sending any. Admins and the owner are never limited. See [Send Limits](/realtime/limits).
