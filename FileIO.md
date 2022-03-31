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