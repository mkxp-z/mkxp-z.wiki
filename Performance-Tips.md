If your game is running slowly, here are some suggestions that may help:

* Enable framebuffer blitting. Might cause glitches on buggy GPU drivers.
* Disable subimage fix. Might cause glitches on buggy GPU drivers.
* Change smooth scaling. Nearest-neighbor is fastest; bilinear is still quite fast; bicubic is slower; Lanczos3 is even slower; xBRZ is slowest.
* Decrease the texture scaling factor, framebuffer scaling factor, or atlas scaling factor.
* Disable high-resolution mode completely.
* Switch between loose files and .zip archives. Reports seem to vary on which option is faster.
* Delete unnecessary loose files (e.g. Git repos that you may have cloned to the game folder).
* Toggle the path cache. Disabling it may speed up initial boot, while enabling it may speed up in-game latency.
* Toggle vsync.
* Toggle frame skip.
* Toggle MJIT. Theoretically MJIT is faster, but it might actually be slower for some games.
* Toggle YJIT. Theoretically YJIT is faster than MJIT, but it still might actually be slower for some games.
