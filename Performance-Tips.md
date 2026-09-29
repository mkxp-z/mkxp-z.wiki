If your game is running slowly, here are some suggestions that may help:

* Enable framebuffer blitting.
* Disable subimage fix.
* Change smooth upscaling/downscaling. Nearest-neighbor is fastest; bilinear is still quite fast; bicubic is slower; Lanczos3 is even slower; xBRZ is slowest.
* Disable mipmap scaling.
* Decrease the texture scaling factor, framebuffer scaling factor, or atlas scaling factor.
* Set scaling factors that match the output resolution.
* Set scaling factors that match the replacement image files.
* Disable high-resolution mode completely.
* Avoid encrypted RGSS archives.
* Switch between loose files and .zip archives. Reports seem to vary on which option is faster.
* Delete unnecessary loose files (e.g. Git repos that you may have cloned to the game folder).
* Toggle the path cache. Disabling it may speed up initial boot, while enabling it may speed up in-game latency. If the game requires case-insensitivity, you can still speed up initial boot by patching the game with [CaseLinker](https://github.com/Splendide-Imaginarius/caselinker) and then disabling the path cache.
* Toggle vsync.
* Toggle frame skip.
* Switch the renderer. Vulkan, OpenGL, Direct3D, and Metal will often have different performance on different GPU drivers.
* Toggle MJIT. Theoretically MJIT is faster, but it might actually be slower for some games.
* Toggle YJIT. Theoretically YJIT is faster than MJIT, but it still might actually be slower for some games.
