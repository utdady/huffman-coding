# Huffman Coding

This repository contains a C implementation of Huffman coding with supporting priority queue, node, and bit-writer modules. It also includes small test programs and shell-based pipeline checks for compression and decompression workflows.

## Contents
- `huff.c`: main Huffman compressor implementation
- `pq.*`, `node.*`, `bitwriter.*`: core data structures and helpers
- `bwtest.c`, `nodetest.c`, `pqtest.c`: focused test programs
- `files/`, `pipeline_tests/`: sample inputs and test fixtures
- `runtests.sh`: end-to-end verification script

## Running The Code
There is no root Makefile in this repo. The shell test script expects compiled `huff` and `dehuff` executables to already be available, then processes files from `files/` and compares outputs.

The main compressor interface in `huff.c` uses the form:

```sh
./huff -i <input-file> -o <output-file>
```

## Notes
This project was extracted from a larger coursework repository and preserved as its own standalone git history.
