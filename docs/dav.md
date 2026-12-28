# Other servers

Contacts, calendars, events and files of Nextcloud, iCloud and any CalDAV, CardDAV or WebDAV server, provided to the other apps of Ismou. The bridge keeps no data of theirs. It has no page of its own: it is set up in the core's Settings, under Sources.

## Connecting

| Kind           | Asks                             | Contacts and calendars                     | Files                                    |
| -------------- | -------------------------------- | ------------------------------------------ | ---------------------------------------- |
| Nextcloud      | Address, user name, app password | `<address>/remote.php/dav/`                | `<address>/remote.php/dav/files/<user>/` |
| iCloud         | User name, app password          | `contacts.icloud.com`, `caldav.icloud.com` | None                                     |
| Another server | Address, user name, password     | `.well-known`, then the address            | The address, if it is a folder of files  |

Each connection is a source of its own (a "place"), up to ten per account. A connection can be read-only: then every write, operation and tool answers `403`, and only reading requests leave the server.

## Reaching servers

Anyone with an account can type an address, so every request goes through `createGuardedFetch` of `server-kit`: public addresses only, `https` only, no redirect followed by itself. An administrator allows a server of their own network by name (Settings, administration), which also allows `http` for it.

A password goes, in `Authorization: Basic`, only to the host it was given for (for iCloud, to hosts under `.icloud.com`); a redirect anywhere else is refused. It is sealed in the database under the bridge's key, never logged and never sent back. A server that answers `401` is left alone for ten minutes, then asked again: servers lock accounts after repeated failures.

XML, vCard and iCalendar answers are hostile input: capped at 20 MB, read by parsers that expand no entity and iterate no rule without bound.

## What is kept

The database holds the connections and `dav_refs`: the address of each thing an app has seen, under an id that lasts when a file is renamed or an event moved. Parsed contacts and events are kept in memory only (64 MB at most), and read again after a restart. A collection is asked for its token first, then for what changed (`sync-collection`), or for the etags where a server can't sync. Those looked at in the last ten minutes are asked every minute, and changes are reported to the core.

Every write carries `If-Match` with the etag read, or `If-None-Match: *` for something new.

## Contacts

One card is one contact. Properties the bridge doesn't know are written back as they were, and so are the groups they are in; a card keeps its version (2.1 becomes 3.0). Favourite is the `Starred` category, the owner's alone. Photos stay in the cards: each contact gets a drawn face. iCloud's groups aren't listed. There is no trash: the tool that deletes asks first.

## Calendars and events

Calendars that hold events show; one that can only be read, or a subscription, is read-only, and the server's default calendar can't be deleted. A list by range gives series whole with their occurrences. A rule the platform can't say (`BYSETPOS`, several rules, `RDATE`) is expanded here, up to a thousand occurrences; its occurrences change one by one, the series itself only on the server.

A server whose calendars answer `OPTIONS` with `calendar-auto-schedule` (Nextcloud, iCloud) sends invitations itself (`ORGANIZER`, `ATTENDEE`): its calendars say `invites: source`, and Artemis asks before any write that reaches guests. Other servers say `none`: their guests are written, and nobody is emailed by the bridge.

An invitation received by email (`mail.invitation`, handled) is shown with the event a server's calendar holds under its `UID`. Accept, maybe and decline write the account's `PARTSTAT` there, and a scheduling server tells the organizer; nothing is filed or copied. A sender who isn't the organizer and a replaced or cancelled invitation can't be answered, nor one no server has. A deleted event can be put back for 24 hours, or until a restart.

## Files

Folders are listed one level at a time. Recent files and search need Nextcloud (`SEARCH`): other servers answer none, and their settings say so. Nextcloud's trash is used as it is; on other servers the bridge moves what is trashed into `.ismou-trash/` at the top of the files, and deletes it after thirty days. A copy is made by the server, so no limit of items applies to it. There are no earlier versions.

## Tables

`dav_connections`, `dav_refs`, `dav_trash`, `dav_allowed_hosts`. Deleting an account deletes its connections, refs and trash rows; nothing is deleted on the servers, and what `.ismou-trash` holds stays there.
