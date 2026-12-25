# A virtual controller presses the buttons

This is for phase 2. In phase 1 the owner presses the buttons ([ADR 0005](0005-owner-presses-first.md)).

On Hyprland, a fake mouse or keyboard shares the owner's pointer and types into whatever window has focus. A virtual Xbox controller doesn't. The game ships a controller layout, and the owner's session can already create one without extra permissions. Hyprland's own command for sending a key to one window is the backup, because it fails for different reasons. Neither is proven with the game yet; the live test in the stack file's D1 settles it.
