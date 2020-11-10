# shitrndr::Input
A static struct for handling basic keyboard/mouse input.

---
#### (static) getKey(const SDL_Keycode& key) : bool
Returns whether the given key is currently pressed.
#### (static) getMB(const uint8_t& but) : bool
Returns whether the given mouse button is currently pressed.
#### (static) getMP() : helpers::vec2<uint32_t>
Returns the current screenspace mouse position.

---
## Internal functions
Functions intended for **internal header use only.**

#### (static) init() : void
#### (static) setKey(const SDL_Keycode& key, const bool& state) : void
#### (static) setMB(const uint8_t& key, const bool& state) : void
#### (static) setMP(const int& x, const int& y) : void
