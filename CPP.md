## :cloud: USAGE IN C++ (:octocat: LINUX / MAC :octocat:)

### 1. Download ZIP or clone the repository using

```bash
 git clone https://github.com/GauravWalia19/RAINBOW.git
```

### 2. Navigate to download or cloning place folder. Open terminal and follow commands

```bash
cd ~
cd Downloads
cd RAINBOW-master || cd RAINBOW
cd src/C-C++
bash cpp.sh
```

### 3. If U want to use in your code than create a file with extension of cpp (hello.cpp) there. Write the code given below

*Terminal*

```bash
touch hello.cpp
```

*Open file hello.cpp in Text Editor and write code given below:*

```c++
#include "rainbow.hpp"
#include <iostream>
using namespace std;
int main()
{
   cout << GREEN << "This is a green color"; //this will print green color text
}
```

### 4. Compile and run using commands

```bash
g++ hello.cpp -o hello.out
./hello.out
```

