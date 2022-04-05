### Raw String Literals(C++11)
  * to avoid special characters \t, \n ...
  * useful for HTML and XML
  * `R"(raw string)"` 
  * user-defined delimiter :
    * length less than 16 
    * no white space can be embedded

## File I/O
  * C++ classes for file I/O
    > `#include <fstream>`
    * `ofstream` : write to an output stream
    * `ifstream` : read from an input stream
    * `fstream` : write/read stream
  * all classes can be used for both text and binary I/O
  * additionally they support modes that decide how the file is opened and operated
  * `is_open()` : returns a boolean indicating if a stream is open
  * opened stream should be closed : `close()`
    * it will be closed anyway at the end of thescope when the ofstream obj is destroyed

  ```C++
  std::ofstream out;
  out.open("data.txt");
  ...
  std::ifstream in;
  in.open("data.txt");
  ```

#### File Open Modes
  * the modes can be used while opening a file
  * the modes are constants defined in `std::ios_base`
  * some modes can be combined e.g. `std::ios::in | std::ios::out` ...
  
  | Mode | Meaning |
  |--|--|
  | *app* | seek to the end before each write operation |
  | *binary* | open in binary mode |
  | *in* | open for reading(default for `ifstream`) |
  | *out* | open for writing(default for `ofstream`) |
  | *trunc* | (truncate) discard file contents before opening |
  | *ate* | seek to the end after open |

#### Error Handling for File I/O
  * stream state flags 
 
  | Flag | Meaning | Finction |
  |--|--|--|
  | *goodbit* | no error | `bool good()` |
  | *badbit* | irrecoverable stream error | `bool bad()` |
  | *failbit* | I/O operation failed | `bool fail()[operator!]` |
  | *eofbit* | end of file reached during input | `bool of()` |

#### Character I/O and Seeking
  * input and output streams internally have a pointer representing the position the operation will be performed
   * can designate the starting location of file reading
   * put pointer : for output stream  
     * `tellp()` : the current position of the put pointer
     * `seekp(offset, base position)` :
   * get pointer : for input stream  
     * `tellg()` : the current position of the get pointer
     * `seekg(offset, base position)` : read the stream
  * base position : `std::ios::beg`, `std::ios::cur`, `std::ios::end`
  * if the file does not exist, `fstream` will not be created


#### binary file format
  * input → ASCII → binary(hexadecimal form) 
   `12345678` → `31 32 33 34 35 36 37 38` → `00000000 4E 61 BC 00`(little endian) or `00000000 00 BC 61 AE`
    * little endian : most significant byte is stored in the smallest memory address
