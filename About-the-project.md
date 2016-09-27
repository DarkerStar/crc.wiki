Okay, the real reason for this project was not to add yet another C++ CRC calculator to the thousands already out there.
The *real* reason was because I wanted an excuse to set up a Github project with SSH, GPG commit signing, Travis-CI integration using modern C++ and Boost.Test, and so on.

Recently I was working on a project that required a CRC calculation.
I’d written one *years* ago that I’d used in *many* projects, which was still perfectly serviceable, but was looking a little creaky, being all C++98-ish.
I decided to write it in modern C++14, particularly taking advantage of `constexpr` to do as much computation at compile-time as possible.

While I was at it, I figured I’d *finally* get around to setting up an SSH key on Github, so that I could push/pull via SSH rather than HTTPS.
No more passwords!
(I hate typing passwords.)
At the same time, I figured I’d set up automatic commit signing with GPG2, and Travis-CI.
I use SSH and GPG religiously, but I’d never bothered to set them up with Github.

I also wanted to work with Travis-CI a bit.
I’ve used it on several projects, but I’ve never had to *admin* a project with Travis.
I particularly wanted to explore using Boost.Test.
I also wanted to use C++14, which requires setting up modern compilers because Travis only comes out of the box with really old compilers.
I’m aware of many hacks to get these things done, but I wanted to try and do it using the built-in facilities as much as possible.

Bottom line:
If you really just need CRC calculation for a modern C++ project, go ahead and use `crc.hpp`.
I hope it works for you!
But this project is more about me getting practice and familiarity with project management than anything else.