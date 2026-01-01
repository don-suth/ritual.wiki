This page lists keys and channels used by various parts of the infrastructure.

~~`door_message:id` (KEY) - Contains the discord ID of the discord message that shows the door status. Used by Lich, to update this message whenever the door status changes.~~ Now unused.

`door:status` (KEY) - Contains either "OPEN" or "CLOSED", which is the status of the Unigames clubroom door.

`door:timestamp` (KEY) - Contains the unix timestamp (UTC) of the last time the door was opened or closed.

`door:display_name` (KEY) - Contains the display name of the member that last opened or closed the door.

`door:updates` (PUBSUB channel) - Will receive "OPEN" or "CLOSED" whenever `door:status` is updated.

`door:stream` (STREAM) - Logs Door events; anything that changes the status of the door will add an entry to this stream, with the following key-value pairs:

- `timestamp`: A unix timestamp of the event (UTC timezone).
- `new_status`: Either `OPEN` or `CLOSED`.
- `id_type`: Either `member` or `discord`.
- `member_id`: Only present if `id_type` is `member`. The Unigames ID of the member that triggered this event.
- `discord_id`: Only present if `id_type` is `discord`. The Discord ID of the member that triggered this event.
- `display_name`: The display name of the member that triggered this event.
- `source`: The source of the event. Currently either `phylactery` or `lich`.

Periodically, a phylactery task will run that will consume these stream entries and add them to the phylactery database.

`discord:{minutes|news|operations|door}:channels` (SET) - Each is set of discord channel IDs, which are used by Lich to forward various notifications.

`discord:{minutes|news|operations|door}:ping` (PUBSUB channel) - Will receive messages from other services, which Lich will forward to the various channels of the same type (stored in the set above).

`telepathy:json` (PUBSUB channel) - Telepathy is the service that forwards messages to and from phantasm. Telepathy will re-send JSON sent to this channel to Phantasm.

`lich:linked_accounts` (HASH) - A dictionary like object, updated by Phylactery. Keys are Discord UIDs, values are display names for Phantasm. If Lich receives a request to transmit something to Phantasm, it checks this for the Discord user's UID. If it gets a return value, then it's a valid link, and the return value is the display name to be shown on Phantasm. If there's no return value, then the user hasn't linked their account or doesn't qualify in some other way.

`lich:linked_accounts:gatekeepers` (HASH) - Same as above (`lich:linked_accounts`) but only Gatekeepers and Superusers get added. Used by Lich to check if a particular user has Gatekeeper permissions.

