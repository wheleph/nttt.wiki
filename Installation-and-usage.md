# Installation and Usage

## Note
At the moment, the tool is only guaranteed to work on Windows. Nonetheless, once [this](https://github.com/wheleph/nttt/issues/17) issue is merged into the `improvements` branch the tool should become totally cross platform.

## Installation
To install `nttt`, clone the repository and use `pip3` to install:

```bash
git clone https://github.com/wheleph/nttt.git
cd nttt
pip3 install -r requirements.txt
pip3 install . --upgrade
```

<p align="center">
    <img src="https://github.com/wheleph/nttt/blob/improvements/images/install_nttt.png">
</p>

You can uninstall `nttt` using:

```bash
pip3 uninstall nttt
```

If you are running a Linux based distribution such as Ubuntu and you get an error saying `pip3` is not installed try to run `sudo apt update && sudo apt -y install python3-pip` to install it. Then, repeat the above.

## Usage
This is a command line tool, called using `nttt`.

Navigate to the directory you want to tidy up and run `nttt`:

```bash
# Note the directory separators is '/' on Unix based systems (i.e. Linux and MacOS)
cd path\to\project\de-DE
nttt
```

NTTT will search for all relevant files and ask you to confirm before updating.

<p align="center">
    <img src="https://github.com/wheleph/nttt/blob/improvements/images/run_nttt.png">
</p>


### Input and output directories

You can specify different directories for the input and output folder using the `-i | --input` and `-o | --output` options:

```bash
nttt --input c:\path\to\project\de-DE --output c:\path\to\project\de-DE-tidy
```

### Help
To bring up full usage information use the `-h | --help` option.

```
nttt -h

usage: nttt [-h] [-i INPUT] [-o OUTPUT]

Nina's Translation Tidyup Tool

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        The input directory which contains the content to tidy
                        up, defaults to the current folder.
  -o OUTPUT, --output OUTPUT
                        The output directory where the upgraded content should
                        be written, defaults to the same as input.
```
