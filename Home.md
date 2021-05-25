# genshin-artifact-sim
This program simulates farming and rolling artifacts thousands of times to collect statistics on resin costs and return on investment.

## Usage
`genshin-artifact-sim` uses an interactive command-line interface. After starting the program, type `help` for a full list of commands and their usage. The sim uses relative paths to find configs, so keep the sim binary and `config/` directory in the same folder.

To compile your own copy: with `g++` installed, clone the repository, navigate to `src/`, and run `make`. The output binary name is `sim` (or `sim.exe` on Windows).

There are several ways to get a C++ compiler on Windows. I use [MSYS2](https://www.msys2.org/).