Devices:

- Telepathy (Websocket server connected to the main website infrastructure)
- Phantasm (Digital LED board display controlled via Raspberry Pi)

Currently:

- Clock is displayed
- It connects to Telepathy via websockets
- Telepathy can send relay messages from Redis to Phantasm
- Phantasm can interpret specific messages and translate them into a "LetMeIn" notification, displayed on the screen for 30 seconds.

To-Do:

- A "LetMeIn" request sent through the Discord bot should check the website database for a linked Discord account first to confirm membership.
- It should use the members short name rather than the discord display name.
- Phantasm should interpret more messages, such as settings changes, food runs, etc.
- Settings able to be changed:
  - Brightness
  - Main clock colour (maybe from choices?)
  - Whether the seconds indicators blink or not
- A switch should be added to toggle the door state to "Open" or "Closed".
- A button should be added to "acknowledge" notifications. This should remove them from the screen and/or ping the sender that it was acknowledged.
- Some sort of stand for the clock should be made.
- Power and network access should be investigated.
- Some sort of sound/chime when a notification appears.