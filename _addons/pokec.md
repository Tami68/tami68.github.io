---
title: Pokec
slug: pokec
ref: pokec
order: 1
status: released
version: 1.25.1
tagline: Whispers as real conversations – a conversation list, full history and message previews, as a chat tab or a floating window.
logo: /assets/img/pokec-logo.png
banner: /assets/img/pokec-banner.jpg
curseforge: https://www.curseforge.com/projects/1883150
github_download: https://github.com/Tami68/Pokec-download
---
**Pokec turns your whispers into a modern messenger.**

Every person you whisper gets their own conversation with a full history that is kept between sessions. You see unread badges, online status and class colors in one list, and you can answer right away.

## Features
- A conversation list with unread badges, online status and class colors. The online dot goes out when a friend logs off.
- Full history for every conversation, kept between sessions.
- Use Pokec as a tab in your chat (next to General) or as a floating window you can move anywhere.
- Shrink the window into a small bubble with an envelope icon and drag it wherever you like.
- Message previews: a new message shows a short preview next to the bubble. The window does not pop up and interrupt you. When Pokec is closed, the preview appears next to the minimap button.
- Click the preview to open that conversation and answer.
- Pokec opens in the conversation you used last.
- Whisper from the player menu, or reply the way you always do, and the conversation opens in Pokec.
- Battle.net whispers, friends, guild members and group members.
- Link items from your bags or quests the usual way to send them as clickable links.
- Messages that the game's profanity filter hid can be shown with a click on "Show Message".
- Right-click a conversation to pin, mute, hide or delete it.
- Choose the message sound from short beeps and clicks.
- Three looks: Classic Blizzard, Simple modern or Messenger.
- Settings in Options > AddOns, with help on hover for every option.
- English and Czech interface.

## Commands
- /pokec - open or close Pokec
- /pokec name - open a conversation with a player
- /pokec config - settings
- /pokec minimap - show or hide the minimap button
- /pokec about - about, feedback and support
- /pokec help - all commands

Pokec has its own libraries built in (LibStub, CallbackHandler, LibDataBroker, LibDBIcon, LibSharedMedia). There is nothing else to install.

## Feedback
Found a bug or have an idea? Write a comment here or an e-mail to addon.maker.feedback@gmail.com.

**Do you like my work?** [Buy me a Ko-fi](https://ko-fi.com/X8U72CHIDE). Thank you very much!

## Changelog

### 1.25.1 <small>23 Dec 2026</small>
**Improved**

- **One conversation per player:** the same conversation on all your characters, your messages from another character show its name. Conversations split per character are merged.

**Fixed**

- Account-wide WoW friends are no longer shown as Battle.net friends: replies reach them and they have the friend mark (F).

### 1.25.0 <small>23 Dec 2026</small>
**Improved**

- **Three looks:** Classic Blizzard, Simple modern or Messenger (rounded window, its own font). Choose in the settings.
- **Battle.net friends:** whispers from the character a Battle.net friend plays go into their one Battle.net conversation, with the character's name.
- **Message preview:** a click opens the conversation of the one who wrote.

### 1.24.4 <small>21 Dec 2026</small>
**Improved**

- **Conversations per character:** whispers stay with the character that had them, Battle.net conversations are on all your characters. Your existing conversations show on all characters until you choose, in the window at login, which character they belong to.

### 1.24.3 <small>20 Dec 2026</small>
**Improved**

- **Text size:** new slider in the settings for the messages and the input line (10-24, default 14), in the chat tab and the floating window.

**Fixed**

- Switching to the Pokec chat tab (minimap button, your Pokec key) no longer leaves another tab showing underneath, so their texts no longer mix.

### 1.24.2 <small>20 Dec 2026</small>
**Improved**

- **Leave the line after sending:** new setting. On: Enter sends and the keys go back to the game at once. Off (default): you stay in the line.
- **Leave the input line in combat:** new setting. On (default): a fight takes the keyboard back for your skills. Off: you keep typing until Esc or Enter.
- **Conversation list:** fills the whole height (the last row is cut at the edge, scroll to see it); the fold arrow sits in a thin footer.

**Fixed**

- Targeting a player of your faction while the input line is empty lets the keyboard go, so your Pokec key opens their conversation instead of typing a letter.
- The right-click menu of a conversation low on the screen opens upwards and always stays on the screen.
- Typographic apostrophes, quotes, dashes and "..." from phones and Macs show as plain characters instead of boxes.

### 1.24.1 <small>19 Dec 2026</small>
**Improved**

- **Pokec key:** set your own in the settings (none by default). It opens and closes Pokec (in a chat tab it switches there and back). With a player of your faction targeted it opens your conversation with them.
- **Combat:** if you are in combat, Pokec lets go of the keyboard so your skills work. The floating window shrinks to the bubble or fades out until the fight is over.
- **Folding:** small arrows fold the conversation list (arrow at the bottom of the list) and the top bar of a conversation (only the name stays, remembered).
- **Text colours:** theirs pink (#FF80FF), yours white, both changeable in the settings. Right-click a conversation to give one person their own colour.
- **Esc in the input line:** in the floating window it shrinks Pokec to the bubble (your unfinished message stays), in a chat tab it only leaves the line.

**Fixed**

- Messages to offline Battle.net friends wait and are sent when they come online.
- Links keep the colour the game gives them (item quality, quest yellow ...).
- Esc closes the settings window.

### 1.24.0 <small>18 Dec 2026</small>
**Added**

- The floating window also fades out in combat (same "While moving" setting and the same slider). It turns solid again while the mouse is over it or while you type.
- Message previews next to the bubble now stack downwards from the bubble (upwards only when the bubble sits near the bottom of the screen).
- Whisper to a Battle.net friend from the friends list opens in Pokec even if you have no conversation with them yet.
- The key you set for Pokec opens the conversation straight away when you have a friendly player targeted. Without a target it works as before.

### 1.23.1 <small>18 Dec 2026</small>
**Fixed**

- The close button (X) of the Clean modern look sat half outside the window and jumped inside it when you moved the mouse over it. It now stays in place.

### 1.23.0 <small>18 Dec 2026</small>
**Added**

- Esc in the input line no longer deletes an unfinished message.
- Copying: web addresses in messages are clickable and the time in front of a message copies that message. A small box opens with the text selected, press Ctrl+C (Cmd+C on a Mac).
- Enter sends and stays in the input line; Enter on an empty line leaves it (so you can keep writing without pressing Enter again).
- Classic Blizzard look: the game's own red close button and a matching "make smaller" button. Tidy footer with a thin line and an "About" link in both looks.
- Offline players: a whisper that cannot be delivered waits in the conversation and is sent when the player comes online (checked once a minute and when they log in). Dropped after 3 days. Works for Battle.net friends too.
- Floating window: after shrinking to the bubble while you move, it comes back when you stop (not if you minimized or closed it yourself).
- Floating window: while your character moves it can fade out instead of shrinking to the bubble (setting "While moving"), with a slider for how much it shows through.
- Thin outline icons for the settings, delete, add friend and party buttons in the Clean modern look (the game's own icons in Classic Blizzard). More room for the class and zone of the person you write to.

**Fixed**

- A message the game refuses to send comes back into the input line (or into the notice) instead of being lost.
- Long messages are split into several whispers (the game refuses over 255 bytes: "Chat message limits exceeded").
- Classic Blizzard look: the floating window is no longer see-through, so the chat is easy to read.
- Settings: the quick replies box no longer runs over the rows below it when you have more lines.
- Chat tab mode: a new message no longer switches your chat tab to Pokec. The preview and the pulsing tab are enough.
- Chat tab mode: unread messages are counted while another tab is in front and cleared when you open the Pokec tab.

### 1.22.0 <small>17 Dec 2026</small>
- First public release.
- Whispers as real conversations: conversation list, full history kept between sessions, unread badges, online status and class colors.
- Use Pokec as a tab in your chat or as a floating window. The window can shrink into a small bubble.
- Message previews: a new message shows a short preview next to the bubble (or next to the minimap button when Pokec is closed). The window never pops up on its own.
- When you open Pokec, it opens in the conversation you used last.
- Battle.net whispers, friends, guild members and group members.
- Shift+click items or quests to send them as clickable links.
- Messages hidden by the game's profanity filter can be shown with a click on "Show Message".
- Choose the message sound from short beeps and clicks.
- Two looks (Clean modern or Classic Blizzard), English and Czech interface.
