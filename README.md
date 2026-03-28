# matrix_multiplication (HPX)

C++20 project showing parallel matrix multiplication using HPX.

Requirements
- macOS
- clang++
- CMake 3.18+
- HPX installed locally (you must supply `HPX_DIR` to CMake pointing to the directory containing `HPXConfig.cmake`).

Build
```bash
cd /Users/jatinsharma/Desktop/MCP
cmake -B build -S . \
  -DCMAKE_CXX_COMPILER=clang++ \
  -DHPX_DIR=<path-to-your-hpx-install>/lib/cmake/HPX \
  -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build
```

Run
```bash
# default sizes (2x3 * 3x2)
./build/matrix_multiplication
# custom sizes and seed
./build/matrix_multiplication --n 4 --m 5 --k 3 --seed 42 --l -10 --u 10
```

Notes
- Replace `<path-to-your-hpx-install>` with the path that contains `HPXConfig.cmake` (for example `~/hpx-install/lib/cmake/HPX`).
- To make VS Code IntelliSense aware of HPX include paths, enable `compile_commands.json` (`-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`) and point `.vscode/c_cpp_properties.json` to `build/compile_commands.json`.

Files
- `CMakeLists.txt` — builds the `matrix_multiplication` executable and links HPX.
- `matrix_multiplication.cpp` — implementation using `std::vector<int>` (flat row-major), HPX parallel loops, and options `--n`, `--m`, `--k`, `--seed`, `--l`, `--u`.
