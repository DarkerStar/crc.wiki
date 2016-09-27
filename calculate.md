This function calculates CRCs the “normal” way.

It is exactly equivalent to using [[calculate_raw]] with a mask where the least significant `N` bits (for an `N`-bit CRC) are set as the initial value, and XORing the result with that same mask.
For example, using CRC-32:

```c++
constexpr auto mask = std::uint_fast32_t{0xFFFFFFFFuL};
return calculate_raw<32>(mask, first, last) ^ mask;
```

## Usage

Iterator version:

```c++
auto file = std::ifstream{"filename", std::ios_base::binary};
auto crc_of_file = indi::crc::calculate<64>(
    std::istream_iterator<unsigned char>{file},
    std::istream_iterator<unsigned char>{},
    indi::crc::polynomials::crc64_iso);
```

Range version:

```c++
auto data = std::vector<unsigned char>{};
data = get_data_somehow();
auto crc_of_data = indi::crc::calculate<5>(data, 5u); // CRC-5-USB
```

## Overloads

* `indi::crc::calculate<Bits>(InputIterator, Sentinel, T) -> U`
* `indi::crc::calculate<Bits>(InputIterator, Sentinel, TableIterator) -> T`
* `indi::crc::calculate<Bits>(InputIterator, Sentinel, Table const&) -> T`
* `indi::crc::calculate<16>(InputIterator, Sentinel) -> T16`
* `indi::crc::calculate<32>(InputIterator, Sentinel) -> T32`
* `indi::crc::calculate<Bits>(Range const&, T) -> U`
* `indi::crc::calculate<Bits>(Range const&, TableIterator) -> T`
* `indi::crc::calculate<Bits>(Range const&, Table const&) -> T`
* `indi::crc::calculate<16>(Range const&) -> T16`
* `indi::crc::calculate<32>(Range const&) -> T32`

In the previous overloads, these template parameters are used:

Parameter       | Description
----------------|-----------------------------------------------------------------------------------------------
`Bits`          | A `std::size_t` value in the range [0,64) (meaning 1 to 64 inclusive).
`T`             | An unsigned integer type with at least `Bits` bits.
`U`             | An unsigned integer type with at least `Bits` bits (defaults to `T`).
`T16`           | An unsigned integer type with at least `Bits` bits (defaults to `std::uint_fast16_t`).
`T32`           | An unsigned integer type with at least `Bits` bits (defaults to `std::uint_fast32_t`).
`InputIterator` | An input iterator whose `value_type` should be unsigned values from 0 to 255 inclusive.
`Sentinel`      | A type that is equality-comparable with `InputIterator`.
`Range`         | An input sequence type whose `value_type` should be unsigned values from 0 to 255 inclusive.
`TableIterator` | A random-access iterator whose `value_type` is an unsigned integer with at least `Bits` bits.
`Table`         | A random-access sequence whose `value_type` is an unsigned integer with at least `Bits` bits.

Both `Range` and `Table` can be arrays, but `Table` must have at least 256 elements.