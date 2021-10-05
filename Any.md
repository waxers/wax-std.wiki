[wax::Any](https://github.com/waxers/wax-std/blob/nightly/src/night/any.hpp) é Uma forma de "tipagem dinâmica". Sua base consiste em "brincar" com ponteiros.

```cpp
#include <night/string.hpp>
#include <night/any.hpp>
#include <night/io.hpp>

int main() {

    //declaração simples
    wax::Any address = 10;
    wax::println(address.get<int>()); //output: 10

    //declaração com struct/classes
    address = wax::String("text");
    wax::println(address.get<wax::String>()); //output: "text"

    //acessar raw pointer
    printf("%p\n", address.raw_ptr);
}
```