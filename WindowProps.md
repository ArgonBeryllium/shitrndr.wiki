# shitrndr::WindowProps
A static struct for managing the window's properties.

It gives the option of adjusting the *pixel scale*, which is a way of simulating a smaller window by rendering to a smaller target texture and then rescaling it to fit the window, e.g. A 960x540 window with a pixel scale of 2 is equivalent to a 480x270 window.

---
#### (static) setSize(const uint32_t& w_, const uint32_t& h_) : void, (static) setSize(const helpers::vec2<uint32_t>& s) : void
Set the window's (unscaled) dimensions.
#### (static) setWidth(const uint32_t& w_) : void
Set the window's (unscaled) width.
#### (static) setHeight(const uint32_t& h_) : void
Set the window's (unscaled) height.
#### (static) setPixScale(const uint32_t& scale) : void
Set the pixel scale.

---
#### (static) getSize() : helpers::vec2<uint32_t>
Return the (scaled) window dimensions.
#### (static) getSizeRect() : SDL_Rect
Return an SDL_Rect with the window's (scaled) dimensions.
#### (static) getRealSizeRect() : SDL_Rect
Return an SDL_Rect with the window's actual dimensions.
#### (static) getWidth() : uint32_t
Return the window's (scaled) width.
#### (static) getHeight() : uint32_t
Return the window's (scaled) height.
#### (static) getRealWidth() : uint32_t
Return the window's actual width.
#### (static) getRealHeight() : uint32_t
Return the window's actual height.
#### (static) getPixScale() : uint32_t
Return the current pixel scale.

---
## Internal functions
Functions intended for **internal header use only.**
#### init(const uint32_t& w_, const uint32_t& h_) : void