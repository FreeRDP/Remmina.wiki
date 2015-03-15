# Remmina FAQs

**Q:** When I'm in fullscreen mode, I cannot see the "floating toolbar" (the bar at the top of the screen), or I can see part of it but it does not scroll down or receive my input.  
**A:** You are using Gnome Shell. Currently we are totally unable to correctly show/hide and receive events from a popup window (the floating toolbar) under Gnome Shell. The only thing you can do, is press Host+F to exit fullscreen mode. This will be fixed in a future version of remmina 1.2, and will be compatible only with GTK+ 3.10 or newer.

**Q:** The "Quality settings" in Remmina preferences -> RDP is not saving the default quality setting.  
**A:** This is a quality profile editor, not a quality chooser. See issue #521
