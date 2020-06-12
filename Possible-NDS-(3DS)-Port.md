Homebrew seems like an interesting option beyond Android. There are good tools available, and having some framework to port might be an interesting challenge. As the SurfaceView might include some entertainment, it might be good to port it as a first project on the platform as homebrew when ready.

To this goal a `720 by 240` surface landscape with the left being upper and the right lower is in design as part of the app. This should make an easy port for homebrew. Completed generic key handling along with some common joystick event processing.

* A - Space
* B - Alt Gr
* X - Shift Right
* Y - Slash (Question Mark)
* L1 - ,
* L2 - .
* Esc - Select
* Enter - Start

For under specified sticks YY does Start/Pause, and when paused A does Select/Menu. Also when paused X does a META exit possibility for out of app context return to the OS, actually a map of Alt Gr. Select is really just there to minimize the Pause menu.