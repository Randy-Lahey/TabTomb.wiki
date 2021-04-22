--------------- ROAD MAP---------------------

Information surrounding firefox extension dev:
    Languages/frameworks that extensions can be written in (JS?)

List of project's features:
    keeping track of amount of time tab has been open
    changing favicons to number of days with option to display that number in title of tab instead (maybe make this 2nd option the default)
    Hold onto time variable assigned to tab for 5 minutes after it is closed so you can reopen the tab and not have the timer be reset

--------------- ROAD MAP---------------------

Information surrounding firefox extension dev:
    Languages/frameworks that extensions can be written in (JS?)

List of project's features:
    keeping track of amount of time tab has been open
    changing favicons to number of days with option to display that number in title of tab instead (maybe make this 2nd option the default)
    Hold onto time variable assigned to tab for 5 minutes after it is closed so you can reopen the tab and not have the timer be reset

--------------- Features ---------------

(1) Calculate Tab Age - Get how long the tab has been open
- When reopened in 5 minutes
- After an unintended shutdown

(2) Put tab age at start of title

(3) Options Menu for users: Favicon v Title

Description of (1): On opening of tab, a timestamp is saved (where?). Every 24 hours, the tab is incremented by 1.