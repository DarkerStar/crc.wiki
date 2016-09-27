# Indi’s C++ CRC header

[Indi’s C++ CRC header](https://github.com/DarkerStar/crc) is a C++ header file that can be dropped in to any C++ project to add CRC calculation capability.

The header file, [`indi/crc.hpp`](https://github.com/DarkerStar/crc/blob/release-0.1.0/indi/crc.hpp), is written in modern C++ – currently C++14.
It has no dependencies, other than C++ standard library headers.
The interface is intended to be minimal and easy to use.

```cpp
auto file = std::ifstream{"filename", std::ios_base::binary};

auto crc32 = indi::crc::calculate<32>(
    std::istream_iterator<char>{file},
    std::istream_iterator<char>{});
```

## What’s on this wiki
* [[Documentation]]
* [[About the project|About]]