This page lists keys and channels used by various parts of the infrastructure.

`door_message:id` (KEY) - Contains the discord ID of the discord message that shows the door status. Used by Lich, to update this message whenever the door status changes.

`door:status` (KEY) - Contains either "OPEN" or "CLOSED", which is the status of the Unigames clubroom door.

`door:updates` (PUBSUB channel) - Will receive "OPEN" or "CLOSED" whenever `door:status` is updated.

`discord:{minutes|news|operations|door}:channels` (SET) - Each is set of discord channel IDs, which are used by Lich to forward various notifications.

`discord:{minutes|news|operations|door}:ping` (PUBSUB channel) - Will receive messages from other services, which Lich will forward to the various channels of the same type (stored in the set above).

`telepathy:json` (PUBSUB channel) - Telepathy is the service that forwards messages to and from phantasm. Telepathy will re-send JSON sent to this channel to Phantasm.

`lich:linked_accounts` (HASH) - A dictionary like object, updated by Phylactery. Keys are Discord UIDs, values are display names for Phantasm. If Lich receives a request to transmit something to Phantasm, it checks this for the Discord user's UID. If it gets a return value, then it's a valid link, and the return value is the display name to be shown on Phantasm. If there's no return value, then the user hasn't linked their account or doesn't qualify in some other way.