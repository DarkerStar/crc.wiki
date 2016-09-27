This function calculates CRCs only.

CRCs are *usually* calculated with an initial value with the bits all set, then the result is XORed with that initial value.
That method is used in the [[calculate]] function.

`calculate_raw` does not assume an initial condition (one must be supplied), and does not XOR the result with a mask.
Thus it is possible to chain `calculate_raw` operations to calculate the CRC of data in chunks:

```c++
auto chunk = std::vector<unsigned char>{};

auto crc = 0xFFFFu; // Initial CRC value (could be anything)

// Calculate the CRC of each chunk using the previous CRC
// as the initial value.
while (get_next_chunk_of_data(&chunk))
    crc = calculate_raw<16>(crc, chunk, 0x1021u); // CRC-16-CCITT

// (Optional) XOR the result with a mask
crc ^= 0xFFFFu;
```

## Usage

Iterator version:

```c++
auto file = std::ifstream{"filename", std::ios_base::binary};
auto crc_of_file = indi::crc::calculate_raw<64>(
    0xFFFF'FFFF'FFFF'FFFFuLL,
    std::istream_iterator<unsigned char>{file},
    std::istream_iterator<unsigned char>{},
    indi::crc::polynomials::crc64_iso);
```

Range version:

```c++
auto data = std::vector<unsigned char>{};
data = get_data_somehow();
auto crc_of_data = indi::crc::calculate_raw<5>(0u, data, 5u); // CRC-5-USB
```

## Overloads

* `indi::crc::calculate_raw<Bits>(T, InputIterator, Sentinel, U) -> V`
* `indi::crc::calculate_raw<Bits>(T, InputIterator, Sentinel, TableIterator) -> U`
* `indi::crc::calculate_raw<Bits>(T, InputIterator, Sentinel, Table const&) -> U`
* `indi::crc::calculate_raw<16>(T, InputIterator, Sentinel) -> U16`
* `indi::crc::calculate_raw<32>(T, InputIterator, Sentinel) -> U32`
* `indi::crc::calculate_raw<Bits>(T, Range const&, U) -> V`
* `indi::crc::calculate_raw<Bits>(T, Range const&, TableIterator) -> U`
* `indi::crc::calculate_raw<Bits>(T, Range const&, Table const&) -> U`
* `indi::crc::calculate_raw<16>(T, Range const&) -> U16`
* `indi::crc::calculate_raw<32>(T, Range const&) -> U32`

In the previous overloads, these template parameters are used:

Parameter       | Description
----------------|-----------------------------------------------------------------------------------------------
`Bits`          | A `std::size_t` value in the range [0,64) (meaning 1 to 64 inclusive).
`T`             | An unsigned integer type with at least `Bits` bits.
`U`             | An unsigned integer type with at least `Bits` bits.
`V`             | An unsigned integer type with at least `Bits` bits (defaults to `U`).
`U16`           | An unsigned integer type with at least `Bits` bits (defaults to `T`).
`U32`           | An unsigned integer type with at least `Bits` bits (defaults to `T`).
`InputIterator` | An input iterator whose `value_type` should be unsigned values from 0 to 255 inclusive.
`Sentinel`      | A type that is equality-comparable with `InputIterator`.
`Range`         | An input sequence type whose `value_type` should be unsigned values from 0 to 255 inclusive.
`TableIterator` | A random-access iterator whose `value_type` is an unsigned integer with at least `Bits` bits.
`Table`         | A random-access sequence whose `value_type` is an unsigned integer with at least `Bits` bits.

Both `Range` and `Table` can be arrays, but `Table` must have at least 256 elements.