# Landing

RPG Maker XP was released in 2003 -- almost 20 years ago (or later than that, depending on when you're reading this). It's old. It's slow. It's kinda sucky. _Very_ sucky. In spite of all of this, people continue to use it to this day, and it's not impossible to understand why; RGSS is a pretty simple and accessible system for making 2D games. As time passes, the limitations imposed by RMXP's age grow in number. It performs poorly, it's not easily extensible due to being closed source, and 32-bit programs are becoming ancient history. Thankfully, [Ancurio](https://github.com/Ancurio) came along and introduced [MKXP](https://github.com/Ancurio/mkxp), which reimplements nearly all of RPG Maker in its XP, VX, and VX Ace forms.

MKXP like all things came with a caveat, though: it is a pretty barebones reimplementation of RGSS, primarily meant for running on Linux platforms. There's no Win32API or anything similar, and many of the functions that complex games would implement through it are difficult to port. It was a personal project, and very difficult for most other people to use.

So I did my best to fix that, and I did pretty well, I think.

On top of the benefits already presented by mkxp compared to regular RPG Maker (better performance, support for require and backticks, multiplatform support...) mkxp-z provides:

* Lots of bugfixes
* Supports Ruby 1.8.7, 1.9.3, 2.7-3.1. I only actively test >=3.0, though.
* Full support for macOS, including Metal and Apple Silicon
* Win32API as an FFI, regardless of operating system or Ruby version used
* Many extensions on top of the RGSS API, including support for animated bitmaps, videos, and sprite pattern overlays
* Optional support for Steam achievements
* code written by an insane person

Working with mkxp-z is not an easily explained task, and the git repo's README was getting far too long, so that's what this wiki is for.