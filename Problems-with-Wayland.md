* Composing a indicator menu with 250-300 elements takes a lot of time (up to 2-3 seconds some times). This composition is done outside remmina: after remmina sets the menu with app_indicator_set_menu() and builds it, remmina returns to the event loop. Then something external to remmina freezes the mouse cursor for 1-3 seconds when building that menu. Tested on ubuntu 18.04 with wayland.
* The Wayland clipboard handling of an owner change under GTK is totally broken, see https://github.com/giox069/ocbug. This is a GTK problem.
* The Windows/Super key cannot be captured
