# Gesture_Led

The example is used by the command `idf.py create-project`
that copies the project to a user-specified path and sets its name. For more information, follow the [docs page](https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/build-system.html#start-a-new-project)

## Folder contents
The project **Gesture_Led** contains one source file in C language [main.c](main/main.c). The file is located in the folder [main](main).

ESP-IDF projects are built using CMake. The project build configuration is contained in `CMakeLists.txt`
files that provide a set of directives and instructions describing the project's source files and targets
(executable, library, or both). 

Below is a short explanation of the remaining files in the project folder.

```
├── CMakeLists.txt
├── main
│   ├── CMakeLists.txt
│   └── main.c
└── README.md                  This is the file you are currently reading
```
Additionally, the sample project contains Makefile and component.mk files, used for the legacy Make based build system. 
They are not used or needed when building with CMake and idf.py.
