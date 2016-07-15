Welcome to the Tiny VFS wiki!

# Getting started

First, you need to clone the Tiny VFS repository:

```
git clone https://github.com/anthony-y/tiny-vfs
```

Next, you need to include the Tiny VFS header file in your project, which is located under the tinyvfs/include/ directory.

```cpp
#include "tinyvfs/include/tinyvfs.hpp"
```

To mount a directory:

```cpp
TinyVFS::FS()->MountDir("VIRTUAL DIRECTORY/", "PHYSICAL DIRECTORY");
```

Resolving a physical directory is as simple as:

```cpp
std::string physicalDir = TinyVFS::FS()->ResolvePhysicalDir("VIRTUAL DIRECTORY/FILE.extension");
```

Tiny VFS also has a simple method for reading text files from a virtual directory:

```cpp
std::string fileContents;
TinyVFS::FS()->ReadTextFile("VIRTUAL DIRECTORY/TEXTFILE.txt", fileContents);
```

This method returns a boolean value as to whether the read failed or not.

```cpp
if (!TinyVFS::FS()->ReadTextFile("VIRTUAL DIRECTORY/TEXTFILE.txt", fileContents))
{
    std::cout << "Read failed!" << std::endl;
    return  1;
}
```

Make sure that when you no longer need to use the VFS, you must call:

```cpp
TinyVFS::FS()->Close();
```