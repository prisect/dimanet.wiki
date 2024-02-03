# DimaNet - Neural Network Library --- IN CONTRUCTION

DimaNet is a simple neural network library written in C. It provides a framework for building, training, and using neural networks for various applications.

## Features

- Supports different activation functions: Sigmoid, Threshold, Linear.
- Easy-to-use interface for building and training neural networks.
- Examples demonstrating how to use the library for various tasks.

## Project Structure

The project is organized as follows:

- `dimanet.c` and `dimanet.h`: The main source and header files for the DimaNet library.
- `main.c`: Example usage and testing of the DimaNet library.
- `examples/`: Directory containing example applications.
- `models/`: Directory containing model applications.
- `build/`: Directory where build artifacts are stored.

## Usage

To make the project, use the provided Makefile. Main available targets are:

| Main Targets | Description                       |
| -------      | --------------------------------- |
| examples| Build all example applications.   |
| debug   | Content Cell                      |
| map     | Build the 'map' model             |
| wheel   | Build the 'wheel' model           |
| book    | Build the 'book' model            |
| help    | Display the main help message     |

As well as the cleaning targets:

- `clean` remove all compiled and generated files from the entire directory
- `bclean` remove only build generated files
- `xclean` remove only examples generated files
- `mclean` remove only model generated files

For more details, run `make help` to see a list of available targets and their descriptions.

# Adding DimaNet

To use DimaNet, you have to include: dimanet.c and dimanet.h as DimaNet is locally contained. Include the following files with:

```c
#include <dimanet.c> // Main DimaNet
#include <dimanet.h> // Header
```
