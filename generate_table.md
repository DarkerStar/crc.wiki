This function generates a 256-element lookup table for CRC calculations.

The lookup table generated has the calculated CRCs for all values between 0 and 255 exclusive.
It can be passed – wholly or in iterator form (using `std::begin` on the table) – to [[calculate]] and [[calculate_raw]]:

```c++
auto const table = generate_table<8>(0xD5u); // CRC-8
auto crc = calculate<8>(first, last, table);
// Equivalent to:
// auto crc = calculate<8>(first, last, 0xD5u);
// except the table can be reused in multiple CRC calculations.
```

## Usage

```c++
auto const table = indi::crc::generate_table<32>(
    indi::crc::polynomials::crc32c);
```

## Overloads

* `indi::crc::generate_table<Bits>(T) -> std::array<T, 256>`
* `indi::crc::generate_table<16>() -> std::array<std::uint_fast16_t, 256>`
* `indi::crc::generate_table<32>() -> std::array<std::uint_fast32_t, 256>`

In the previous overloads, these template parameters are used:

Parameter       | Description
----------------|-----------------------------------------------------------------------------------------------
`Bits`          | A `std::size_t` value in the range [0,64) (meaning 1 to 64 inclusive).
`T`             | An unsigned integer type with at least `Bits` bits.