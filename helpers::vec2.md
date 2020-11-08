# shitrndr::helpers::vec2
A helper struct, used for convenience. A `vec2<T>` contains two instances of its template type `T`: `x` and `y`.

## Constructors
```cpp
    vec2() : x(0), y(0)
    vec2(const T x_, const T y_)
```
## Functions
#### getLength() : T
Returns the vector's length.
#### getLengthSquare() : T
Returns the vector's length's square. Exists because it's more efficient than calling `getLength()` and then squaring it.
#### normalised() : vec2<T>
Returns a vector of length with the same direction.
### (static) dot(const vec2& a, const vec2& b) : T
Returns the dot product of the given vectors.

## Overloaded operators
- `+=(const vec2& v)` : void
- `-=(const vec2& v)` : void
- `*=(const vec2& v)` : void
- `/=(const vec2& v)` : void
- `*=(const float s)` : void
- `/=(const float s)` : void
- (static) `+(const vec2<T>& a, const vec2<T>& b)` : vec2<T>                   
- (static) `-(const vec2<T>& a, const vec2<T>& b)` : vec2<T>
- (static) `*(const vec2<T>& a, const vec2<T>& b)` : vec2<T>
- (static) `/(const vec2<T>& a, const vec2<T>& b)` : vec2<T>
- (static) `*(const vec2<T>& v, float s)` : vec2<T>
- (static) `/(const vec2<T>& v, float s)` : vec2<T>

I won't describe them one-by-one, since it's fairly obvious -- they all apply the given operation on both of the coordinates, e.g.  
`v += v2` is equivalent to `v.x += v2.x; v.y += v2.y` etc.
