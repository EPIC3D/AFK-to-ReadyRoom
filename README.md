# Natural Selection AMXMODX Ready Room Plugin

```mermaid
flowchart LR
    A[Combat Map] 
    A -- Idle 150 sec  --> B
    B[Ready Room]

```

This **AMXMODX** plugin moves idle players to the readyroom in HLNS.
Does not apply to bots, admins and spectators.

Needs compiling from SMA to .amxx with AMXX studio.

Place the compiled amxx in to amxmodx/plugins

Add the following line in amxmodx/config/plugins.ini

AFKRR.amxx

Can be combined with idlekicker.amxx

By default the idle time is 150 sec.
#define IDLE_TIME 150.0 // idle time in seconds

## Support

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E6Z42AUOBQ)
