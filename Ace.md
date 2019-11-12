[Ace Editor](https://ace.c9.io/) is very power full and used in many situation.

This page will not describe fully the editor itself, but highlight some of the challenges related to the use of ace in a web page that itself can do / undo / redo things.

Ace comes with an undo manager. the challenge is that if your page has itself an undo manager, you have to synchronize both for a good user experience:

- select an idem to be edited
- type some text in the Ace Editor
- select another item
- delete some text in the ace editor 
- .... 

all this has to be undone / redo in the same consistent manner

### Ace Undo Manager
Ace editor can have multiple session 