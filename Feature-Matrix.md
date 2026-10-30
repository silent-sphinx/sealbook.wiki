# Feature matrix

Every feature, on every client, with the reason when a client does not have it.
[Clients](Clients) is the short version for choosing one; this page is the
complete one. A gap is either a decision (the reason says why) or work not yet
done (the last column says what closes it).

"Yes" means the client has it and writes the same data as the others. A client
that lacks a kind of item leaves those items alone rather than hiding or
rewriting them.

## Items

| Feature | Web | Android | CLI | Firefox | Reason or what closes the gap |
| --- | --- | --- | --- | --- | --- |
| Contacts and address books | Yes | Yes | Name and email only | No | CLI is a scripting tool, and editing a richer card with it drops the parts it cannot see. Firefox is a one-button bookmark saver |
| Contact search | Yes | Yes | No | No | One index in core, used by both |
| Calendars and events | Yes | Yes | Basic | No | CLI has no repeating events |
| Repeating events | Yes | Yes | No | No | CLI: not built |
| Notes and notebooks | Yes | Yes | Yes | No | |
| Bookmarks and collections | Yes | Yes | Yes | Save the current page | |
| Tasks and task lists | Yes | No | No | No | Android: no tasks screen yet. It must call the same core roll-forward and subtask-reset rule the web does. The CLI has no reason to |

## Account and devices

| Feature | Web | Android | CLI | Firefox | Reason or what closes the gap |
| --- | --- | --- | --- | --- | --- |
| Sign in and create an account | Yes | Yes | Yes | No | Firefox only pairs |
| Pair a new device | Yes | Yes | Yes | Yes | |
| Approve a pairing | Yes | Yes | Yes | No | Web retypes the other device's code. Android shows the code and the user compares it and taps Approve. Both end in the same core check |
| Recover with the phrase | Yes | Yes | Yes | No | |
| Rotate the vault key and revoke a device | Yes | Yes | Yes | No | |
| Change the account name | Yes | No | No | No | Android's client has the call (`changeUsername`) but no screen uses it. Needs a settings row |
| Delete the account | Yes | No | No | No | Android's client has the call (`deleteAccount`) but no screen uses it. Needs a settings row with a password prompt |

## Import and export

| Feature | Web | Android | CLI | Firefox | Reason or what closes the gap |
| --- | --- | --- | --- | --- | --- |
| Contacts (vCard, CSV) | Yes | Yes | No | No | |
| Calendars (`.ics`) | Yes | Yes | No | No | |
| Notes | Yes | Yes | No | No | |
| Tasks | Yes | No | No | No | Follows tasks on Android |
| Whole-account export | Yes | Yes | No | No | |

## What is shared

The rules in the table are written once, in core, and every client that has the
feature calls them: ordering of lists, contact search, the sentences shown for a
refusal, fallback names for an unnamed item, which days a repeating event lands
on, and the import and export formats. What differs between clients is the
screen, not the rule. [Client architecture](Client-Architecture) lists the few
things still written separately in each client, and why.
