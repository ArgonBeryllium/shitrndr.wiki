# Globals
A list of global variables and functions.

---

## Variables
#### win : SDL_Window*
The window created on init.
#### ren : SDL_Renderer*
`win`'s renderer.
#### bg_col : SDL_Colour
The colour used to clear the screen before every frame is drawn.

---

#### onRender(double delta, double time) : void*
Function pointer pointing to the function called when a frame is rendered.
- `delta` - The time elapsed(in seconds) between the previous frame and the current one.
- `time` - The time elapsed(in seconds) since shitrndr::loop() has been called.
#### onEvent(SDL_Event* event) : void*
Function pointer pointing to the function called when an SDL_Event happens.

#### onKeyDown(const SDL_Keycode& key) : void*, onKeyHeld(const SDL_Keycode& key) : void*, onKeyUp(const SDL_Keycode& key) : void*
Function pointers pointing to the methods called when a given keyboard event is detected.
#### onMBDown(const uint8_t& but) : void*, onMBUp(const uint8_t& but) : void*
Function pointers pointing to the methods called when a given mouse button event is detected.
- `but` - The button index.

---

## Functions
#### init(const char* name, int w, int h, bool resizable) : void
Initiates shitrndr, creates a window(`win`) with the given parameters as well as its renderer(`ren`). Note that this **doesn't** initiate the main loop.
#### loop() : void
Starts the main loop, which calls the `onRender()` function continuously until the window is closed.
#### silentDefs() : void
Changes every event function pointer to a blank delta function (`[](...){}`). Useful if you dislike cluttered consoles/are sane in any capacity.

---
### Event function pointers
#### defOnRender(double d, double t) : void
The default function called when a frame is rendered.
#### defOnKey(const SDL_Keycode& key) : void
The default function called when a key event is detected. Prints the given key's name.
#### defOnMB(const uint8_t& but) : void
The default function called when a mouse button event is detected. Prints the given button's index.
#### defOnMM(const helpers::vec2<uint32_t>& mp) : void
The default function called when the mouse moves. Prints the mouse's coordinates.
#### defOnEvent(SDL_Event* event) : void
The default function called on SDL events. Prints the event type.

---

## Internal functions
Functions intended for **internal header use only**.
#### loopCycle() : void
Executes a single loop cycle/iteration.