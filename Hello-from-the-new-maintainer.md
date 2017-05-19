Hello from the new maintainer of `xs`. My name is David Lamkins.

I first encountered `xs` in the Fedora distro. I discovered that it wasn't ready for prime-time: the man page didn't match the implementation and crashes were frequent. After several false starts, I was curious enough about what was under the covers to fork `xs` and find out whether I could make it work as designed. Three months and several hundred commits later, the answer is a resounding "yes."

My thanks to Frederic Koehler, the former maintainer and principal author of the changes that built `xs` from its `es` ancestor, for entrusting me to "finish" `xs`. Frederic did a lot of really good work, but got pulled away by other responsibilities before he was able to finish the project.

As it now stands, `xs` is entirely usable. I use `xs` as my default shell, and have quite a bit of code written in `xs` for my daily use. I have high confidence in the accuracy of the man page, which should be your first resource for understanding the language.

I've replaced the autotools build system with `Meson` and `Ninja`. While this can be seen as an inconvenience -- the tools are not nearly as ubiquitous as GNU autotools -- the need to possibly install a new package far outweighs the headaches of dealing with autotools.

Going forward, I intend to maintain `xs` primarily for Linux and POSIX platforms. If you can make `xs` work on Darwin, BSD variants and Unix variants, so much the better.

If you'd like to contribute, please consult the `TODO` file for inspiration.

Best wishes,
```
  David Lamkins
  May 18, 2017
```