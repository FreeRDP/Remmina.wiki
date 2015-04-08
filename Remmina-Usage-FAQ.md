# Remmina Usage FAQ

**Where are all my connections and preferences stored ?**  
**A:** Everything is placed in a hidden directory `.remmina` under your home directory.
It will be created automatically with `0700` permissions.

**Can I start a connection using a shell command ?**  
**A:** Yes, use `remmina -c filename`.

**When I'm in fullscreen mode, I cannot see the "floating toolbar" (the bar at the top of the screen), or I can see part of it but it does not scroll down or receive my input.**  
**A:** You are using Gnome Shell. Currently we are totally unable to correctly show/hide and receive events from a popup window (the floating toolbar) under Gnome Shell. The only thing you can do, is press Host+F to exit fullscreen mode. This will be fixed in a future version of remmina 1.2, and will be compatible only with GTK+ 3.10 or newer. Update: fixed in remmina 1.2.0-rcgit.3 compiled with GTK+ 3.10 or newer.

**The "Quality settings" in Remmina preferences -> RDP is not saving the default quality setting.**  
**A:** This is a quality profile editor, not a quality chooser. See issue #521

**I'm unable to escape from VMware vSphere client console pressing Ctrl+Alt.**  
**A:** You are probably pushing the Ctrl key on the right side of the keyboard. That key is reserved as Remmina Host key. Use the left Ctrl key or change the host key in the Remmina global settings.

