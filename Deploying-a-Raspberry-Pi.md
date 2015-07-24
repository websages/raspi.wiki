**DRAFT**

```bash
$ cd /path/to/raspi/sd_build
$ mkraspi

  Usage: mkraspi <ip address> <saved configuration>

$ mkraspi 10.1.1.115 break-room-television

  Connecting to 10.1.1.115 ...
  Connected!

  Verifying host architecture is Raspberry Pi ...
  Verified!

  Copying configuration from "break-room-television" to remote host.
  Setting up wifi ...
  Setting up display options ...
  Cloning to setup scripts to ~/raspi ...

  Rebooting Raspberry Pi ...

  ---------------------------------------
  Congratulations!

  Your Raspberry Pi is now configured to
  run as "break-room-television"
  ---------------------------------------

  Optional next steps (run while logged in to the Raspberry Pi)

    hacks/timezone - Sets to US-Central timezone
    hacks/fix-us-keyboard - Sets to a US keyboard

    modules/autologinpi - Configures auto-login into a Dashing Dashboard
    modules/motion - Configures motion for use with Raspberry Pi camera
    modules/lircd - Configures Raspberry Pi for use with an IR remote
```