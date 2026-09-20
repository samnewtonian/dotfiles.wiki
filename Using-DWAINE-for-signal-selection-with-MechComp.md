# Notes on using the Mainframe (DWAINE) as an indirect selection mechanism for complex packets with MechComp

## glossary

- "mechnet" is shorthand for the Powernet-networking Component (shows up as `PNET_MECHNET` in pings)
- "terminal" can be any computer that is set up over a data terminal and running TermOS (or FROG on ThinkDOS, get it from the Network Tools disk either in tech storage or the SoftTech vendor)
- "mainframe" runs DWAINE, address is found by `term_ping MAINFRAME` in TermOS

## addresses

hit a thing with a multitool to get its network address if it has one. it shows up in chat as an eight digit hex number (e.g. `0202b3ef`) prefixed with `NETID#`. cancel the popup dialogue if it happens. MechComp components will sometimes also show their address in Examine text

use `term_ping` as noted above for the mainframe

find these in the steps below and replace them with current round values (do not include any `NETID#` prefix):

- mainframe: `[mainframe]`
- terminal: `[terminal]`

## component settings and DWAINE setup

most components will show their current settings in Examine text

hit a component with a multitool to change settings

### button panel

the part after the `=` is the signal that pressing the button will send. it can be anything, but I find this format distinct for use in this indirection

paste this into the `[set buttons]` option:

```
Connect=mechconnect#;
Status=mechstatus#;
Lights On=mechlightson#;
Lights Off=mechlightsoff#;
```

this gives four buttons, each with a unique identifier to look up in the selection file

### mechnet

can't be put in a component cabinet. must be wrenched over a data terminal (it will start flashing its blinkenlights)

- receive all signals
- register with mainframe

### file on DWAINE

this is the selection file. each line of the file has the button panel signal ending with `#` and the corresponding output signal

log into the terminal normally, paste this, hit enter, stay logged in:

```
echo mechconnect#command=term_connect;|nmechstatus#command=term_message;data=command=status;|nmechlightsoff#command=term_message;data=(command=setmode&light=0);|nmechlightson#command=term_message;data=(command=setmode&light=1); ^ mechcommands
```

this creates a file called `mechcommands` on the mainframe in the current directory. `|n` in DWAINE is the symbol for a newline. terminal output is in "multiline" mode, where the `|n` gets replaced by a line break, so running `cat mechcommands` in the terminal will look like this:

```
>cat mechcommands
]mechconnect#command=term_connect;
]mechstatus#command=term_message;data=command=status;
]mechlightsoff#command=term_message;data=(command=setmode&light=0);
]mechlightson#command=term_message;data=(command=setmode&light=1);
```

### signal builder

this creates the packet that gets sent by the mechnet to the mainframe. it impersonates the logged-in terminal and runs `grep` on DWAINE to scan the signal selection file created above (`mechcommands`) for the right signal line

`%20` is the URL encoding of the normal space character, the signal code will treat it as a space

- start: `sender=[terminal];address_1=[mainframe];command=term_message;data=grep%20`
- end: `%20mechcommands;`

### signal check 1

`address_1=[terminal]`

### signal check 2

`mechcommands:`

### signal splitter

`data`

### regex replace

`grep` will output the matching line of the file in the following format (`2` is the line number in the file):

```
mechcommands:2:mechstatus#command=term_message;data=command=status;
```

these settings will delete the prefix up to and including the `#`

- match: `.*#`
- replace: ` ` (one normal space, don't use `%20` here)

## wiring order

refer to the MechComp page on the wiki for how to connect components together (search for "To connect two or more mechanic components, do the following")

1. button panel to signal builder (build and send)
2. signal builder to mechnet (send packet)
3. mechnet to signal check 1 (check)
4. check 1 to check 2 (check)
5. check 2 to splitter (split)
6. splitter to regex replace (replace)

## results

pressing the buttons on the panel should make the regex replace component spit out these lines (check with sound synth):

- Connect: `command=term_connect;`
- Status: `command=term_message;data=command=status;`
- Lights Off: `command=term_message;data=(command=setmode&light=0);`
- Lights On: `command=term_message;data=(command=setmode&light=1);`

these are some of the raw signals for APC control, with the last three using compound signals. they do nothing on their own

## caveats

- anyone with superuser (`su`) access on the mainframe can mess with the selection file, and `su` access is easy to spoof, though chances of someone bothering are low and replacing the file is easy

## future improvements

- fix typos, proper formatting, and add proper in game option names
- spoofing login packet with mechnet so the terminal doesn't have to stay logged in. in that case the terminal address will be replaced by the mechnet address, everything else should stay the same
- there may be a way to clean the output of `grep` on DWAINE, removing the mechcomp regex replace
- how to use the selected output signal for fun and profit
