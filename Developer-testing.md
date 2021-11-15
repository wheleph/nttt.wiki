# Developer Testing
The purpose of developer testing is to verify that the new features that have been developed for a release function correctly, not only in the context of unit tests (which typically use synthetic test data), but also when applied to real translated projects.

For developer testing, we will use translated projects that already have been published, i.e. the process of correcting output from CrowdIn has already been performed. This means that we have both the input for correction and the output of correction. The latter can be used to check whether the NTTT version being tested produces the expected output. Obviously, there may be differences between the expected output and NTTT output, but these differences should all be related to features that have not yet been implemented, not to features that have been implemented in the version being tested or earlier versions.

Checking the NTTT output with the expected output will be a manual process when not all features have been implemented. The easiest way to do this checking is to use a visual diff tool. [Meld](https://meldmerge.org/) is typically the tool to be used on Linux, but can also be used on Windows. Another nice tool for Windows is [WinMerge](https://winmerge.org/).

A single test case consists of one project and one language (into which the project has been translated and published). To be able to execute a test case, the following test data is needed:
* From the GitHub repository for the project, from the _l10n_master_ branch, the folder for the translation language. This is the main input for the correction process.
* From the GitHub repository for the project, from the _master_ branch, the _en_ folder. This is additional input for the correction process.
* From the GitHub repository for the project, from the _master_ branch, the folder for the translation language. This is the expected output of the correction process.

It may be wise to let NTTT write its output to an additional, initially empty, folder. This way, the output of NTTT can not only be compared to the expected output, but also to the original input, which may be useful when NTTT produces unexpected results.

## Test projects
### Boat race
This is a Scratch project translated in many languages. GitHub links:
* [master branch](https://github.com/raspberrypilearning/boat-race/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/boat-race/tree/l10n_master)

### Rock, Paper, Scissors
This is a Python project translated in many languages. GitHub links:
* [master branch](https://github.com/raspberrypilearning/rock-paper-scissors/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/rock-paper-scissors/tree/l10n_master)

### Guide to my country 1.0
This is an HTML/CSS project translated in several languages. GitHub links:
* [master branch](https://github.com/raspberrypilearning/cd-beginner-html-css-sushi/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/cd-beginner-html-css-sushi/tree/l10n_master)

### Getting Started With Sonic Pi
This is a Sonic Pi project translated in several languages. GitHub links:
* [master branch](https://github.com/raspberrypilearning/getting-started-with-sonic-pi/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/getting-started-with-sonic-pi/tree/l10n_master)

### Frustration
This is a micro:bit project translated in several languages. GitHub links:
* [master branch](https://github.com/raspberrypilearning/frustration/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/frustration/tree/l10n_master)

### A-mazing robot
This is a Unity project containing fragments of C# code. GitHub links:
* [master branch](https://github.com/raspberrypilearning/cd-beginner-unity-sushi/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/cd-beginner-unity-sushi/tree/l10n_master)

### Techno-shirt
This is an Arduino project containing fragments of C code. GitHub links:
* [master branch](https://github.com/raspberrypilearning/cd-intermediate-wearables-sushi/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/cd-intermediate-wearables-sushi/tree/l10n_master)

### Where is the Space Station
This a Python project containing fragments of JSON data. GitHub links:
* [master branch](https://github.com/raspberrypilearning/where-is-the-space-station/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/where-is-the-space-station/tree/l10n_master)

### Build a LAMP Web Server with WordPress
This is a bash (Linux shell) project translated in many languages. GitHub links:
* [master branch](https://github.com/raspberrypilearning/lamp-web-server-with-wordpress/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/lamp-web-server-with-wordpress/tree/l10n_master)

### Zombie apocalypse survival map
This is a HTML/CSS with JavaScript project translated in many languages. GitHub links:
* [master branch](https://github.com/raspberrypilearning/zombie-apocalypse-map/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/zombie-apocalypse-map/tree/l10n_master)

### Catch the bus
This a Scratch project containing markdown files in a subfolder (a quiz). GitHub links:
* [master branch](https://github.com/raspberrypilearning/catch-the-bus/tree/master)
* [l10n_master branch](https://github.com/raspberrypilearning/catch-the-bus/tree/l10n_master)

## Test results
The test results can be found in the following (private) GitHub repository: [https://github.com/robertjank/nttt-test-results](https://github.com/robertjank/nttt-test-results). This repository also contains script `run-tests.py`, which can be used to regenerate the test results for an updated version of NTTT, and can simply be started with `python run-tests.py`.
