---
title: WhisperPal
slug: pokec
ref: pokec
order: 1
status: released
version: 1.26.0
tagline: Whisper messenger – private and Battle.net whispers as real conversations with full history and message previews.
logo: /assets/img/pokec-logo.png
banner: /assets/img/pokec-banner.jpg
curseforge: https://www.curseforge.com/projects/1883150
github_download: https://github.com/Tami68/Pokec-download
---
**WhisperPal turns your whispers into a modern messenger.** In Czech it is called Pokec.

Every person you whisper gets their own conversation with a full history that is kept between sessions. You see unread badges, online status and class colors in one list, and you can answer right away.

## Features
- A conversation list with unread badges, online status and class colors. The online dot goes out when a friend logs off.
- Full history for every conversation, kept between sessions: for 30 days, 90 days or forever.
- Emoji and smileys show as pictures, with a small smiley picker in the input line.
- Use WhisperPal as a tab in your chat (next to General) or as a floating window you can move anywhere.
- Shrink the window into a small bubble with an envelope icon and drag it wherever you like.
- Message previews: a new message shows a short preview next to the bubble. The window does not pop up and interrupt you. When WhisperPal is closed, the preview appears next to the minimap button.
- Click the preview to open that conversation and answer. Drag the previews anywhere and resize them with the mouse wheel.
- Loot bubbles: see your loot while the WhisperPal tab is open, as small bubbles with the item tooltip and link. You choose the place, size, item quality and number.
- Unread conversations are at the top of the list, and a conversation opens at its first unread message.
- WhisperPal opens in the conversation you used last.
- Whisper from the player menu, or reply the way you always do, and the conversation opens in WhisperPal.
- Battle.net whispers, friends, guild members and group members.
- **Group chats (beta):** private chats for up to 10 players. Everybody in the group needs WhisperPal 1.26.0 or newer. Still being tested, so it may change and have mistakes: feedback is welcome.
- Link items from your bags or quests the usual way to send them as clickable links.
- Messages that the game's profanity filter hid can be shown with a click on "Show Message".
- Right-click a conversation to invite the player to your party, add them as a friend, or pin, mute, hide or delete the chat.
- The header shows level, class and zone when known, and whether the other player uses WhisperPal too.
- Choose the message sound from short beeps and clicks.
- Three looks: Classic Blizzard, Simple modern or Messenger.
- Copy a message or a player's name with a right-click.
- A short guide for new players, also with `/wp guide`.
- Settings in Options > AddOns, with help on hover for every option.
- English and Czech interface.

## Commands
Use `/wp`, `/whisperpal` or `/pokec`, all work the same.

- `/wp` - open or close WhisperPal
- `/wp name` - open a conversation with a player
- `/wp config` - settings
- `/wp guide` - short guide
- `/wp minimap` - show or hide the minimap button
- `/wp about` - about, feedback and support
- `/wp help` - all commands

WhisperPal has its own libraries built in (LibStub, CallbackHandler, LibDataBroker, LibDBIcon, LibSharedMedia, LibDeflate). There is nothing else to install.

## Feedback
Found a bug or have an idea? Write a comment here or an e-mail to addon.maker.feedback@gmail.com.

**Do you like my work?** [Buy me a Ko-fi](https://ko-fi.com/X8U72CHIDE). Thank you very much!

## Changelog

### 1.26.0 <small>2 Jan 2027</small>
**After the update, quit the game completely and start it again** (`/reload` is not enough, there are new files).

Your conversations are kept and converted to the new way of saving at the first logout. Older versions of the addon cannot read the converted history.

**New**

- **Group chats (beta):** private chats for up to 10 players, each with their own text colour. Everybody in the group needs version 1.26.0 or newer. Still being tested, feedback is welcome.
- **Short guide** for new players, also with `/wp guide`, and **settings sorted into tabs**.
- **Loot bubbles:** see your loot while the WhisperPal tab is open. You choose the place, size, item quality and number.
- **Emoji and smileys** show as pictures, with a smiley picker in the input line.
- **Copy** a message or a player's name with a right-click. The copy box closes by itself after Ctrl+C (Cmd+C on a Mac).

**Improved**

- **Longer history:** more than 300 messages per conversation, kept for 30 days, 90 days or forever. The saved file is compressed.
- **Battle.net friends:** when you both play, messages go as whispers to their character, otherwise through Battle.net. It is all one conversation.
- **Unread messages** are at the top of the list, and a conversation opens at the first unread one.
- **Text colours** as in the game: whispers pink, Battle.net turquoise. You can change them.
- **Chat commands** (`/w`, `/r`, `/g`, `/p`, `/1`...) work in WhisperPal's line. Whispers typed in the game's chat can stay there if you prefer.
- **When the game locks addon chat** (e.g. in battlegrounds), your messages wait and are sent afterwards.
- **Message previews** can be resized with the mouse wheel.
- **A click outside the window** gives the keyboard back to the game.
- **Smaller chat header**, with icons for WoW and Battle.net friends.
- **Name:** in English the addon is now called just WhisperPal.

**Fixed**

- Battle.net messages are no longer lost when the game does not say at once who sent them.
- Nothing opens any more when you target a player of the other faction or click their name.

### 1.25.7 <small>30 Dec 2026</small>
**Improved**

- **New English name: WhisperPal.** In Czech it stays Pokec. `/wp` and `/whisperpal` work next to `/pokec`; your conversations and settings are kept.

**Fixed**

- **Names of two words:** a player written with a hyphen ("Anna-Bell") no longer gets a second, empty conversation with a false "not confirmed" notice; existing pairs are joined.

### 1.25.6 <small>29 Dec 2026</small>
**Improved**

- **Who has Pokec:** the conversation header shows whether the other player uses Pokec (switch in the settings).
- **Header:** level, class, last known zone and offline; Battle.net friends by their character, with AFK, busy or "in the Battle.net app".
- **Right-click on a conversation:** Invite to party and Add as WoW friend.
- **Settings:** the fade while moving is now set as window transparency (your value is kept).
- **Texts:** "Delete history" is now "Delete chat", clearer English.

**Fixed**

- **Unconfirmed messages:** a message the game never confirmed no longer vanishes without a word. Several Battle.net messages sent to a friend who just went offline all wait for them.
- **Names:** other capitals or accents no longer start a second conversation; names of two words can be found and written to.
- **Name menu and /who:** the menu on a name in the chat no longer blocks anything in combat after it is closed; your own /who is left alone.
- **Lighter:** the friends and guild lists are read once instead of several times.

### 1.25.5 <small>29 Dec 2026</small>
**Fixed**

- **Notification sound:** if another addon (e.g. ElvUI) plays the whisper sound, Pokec does not, and the other way round. If the picked sound cannot play, Pokec tries the built-in whisper sound.
- **Bubble:** a click opens the conversation with the oldest unread message, as the minimap button does. The conversation list scrolls to the opened conversation.

### 1.25.4 <small>29 Dec 2026</small>
**Improved**

- **Names in the chat:** a left click on a player's name opens a small menu: Whisper, Target (out of combat), Invite to group.
- **Minimap button:** with unread messages it opens the conversation with the oldest unread one.
- **AFK:** orange status dot for friends and guild members who are away. Their AFK reply shows once and short.
- **Chat tab:** the envelope and the full name always fit, the envelope shows the number of unread messages.
- **Long names** in the conversation list stay whole in a narrow window (the time moves down, a smaller font or two lines).
- **Message previews:** with Pokec as a chat tab, move them anywhere (settings → Move, right-click = back above the chat).
- **Settings:** version in the footer. "Leave the line after sending" is on by default. The unused chat input line is always hidden (setting removed).
- **Messenger look:** thinner footer under the conversation list.

**Fixed**

- A deleted conversation no longer opens again on the next Enter.
- No more "1 Player Total" line in the chat.
- No white spot on the unread number.

### 1.25.3 <small>26 Dec 2026</small>
**Fixed**

- **Links:** several item links put in one after another are sent again, a long message is split only between them.
- **Hidden chat:** no more errors when the game hides chat from addons (some boss fights). A whisper Pokec cannot read stays in the main chat.

### 1.25.2 <small>26 Dec 2026</small>
**Fixed**

- **Conversations per character:** whispers with players who are not your friends show only on the character that had them again. Conversations with WoW and Battle.net friends stay shared by all your characters. Existing ones are split by the character that answered.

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
