# sdl

[SDL3](https://www.libsdl.org/), imported directly into D via [ImportC](https://dlang.org/spec/importc.html). No hand-written bindings, the real public headers are parsed and used as-is.

```d
import sdl;

void main()
{
    SDL_Init(SDL_INIT_VIDEO);
    scope(exit) SDL_Quit();

    SDL_Window* window = SDL_CreateWindow("hello", 320, 240, 0);
    scope(exit) SDL_DestroyWindow(window);

    // use SDL3's normal C API, called from D
}
```

Needs a display, or `SDL_VIDEODRIVER=dummy` in a headless environment (otherwise `SDL_Init` fails with "No available video device"). The shipped example avoids this requirement, see below.

## Requirements

Needs `libSDL3` built or installed separately; this package links against it but does not build it. On Linux, place `libSDL3.so` (and its usual symlinks) under `lib/linux-x64/` before building, or install SDL3's dev package system-wide and adjust `dub.json`'s library search path to match. On Windows, link against SDL3's official development libraries.

## Why this works as a zero-wrapper package

`sdl_src/sdl.c` is a one-line shim that `#include`s SDL3's real public header (`include/SDL3/SDL.h`, vendored here so the package has no external header dependency). ImportC parses it directly, so this package is always as current and complete as SDL3's own C API for any function covered by these headers. There is nothing to keep in sync by hand: if SDL3 adds a function, importing it from D needs no new binding, just the function name.

## Source

Vendors SDL3's public headers (`include/`) at SDL 3.5.0. License is SDL3's own zlib license, see LICENSE.

## Example

See `examples/version_check` for a smoke test that needs no display: version query, memory, string and timer utilities, exercising the zero-wrapper import without the headless-environment caveat above.

Part of [SAOC 2026](https://gist.github.com/niy-ati/9d2c587a818711f3fc2f59e962d50ebc), ImportC: Zero-Wrapper Integration for Real-World C Libraries.
