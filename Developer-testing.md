# Developer Testing
The purpose of developer testing is to verify that the new features that have been developed for a release function correctly, not only in the context of unit tests (which typically use synthetic test data), but also when applied to real translated projects.

For developer testing, we will use translated projects that already have been published, i.e. the process of correcting output from CrowdIn has already been performed. This means that we have both the input for correction and the output of correction. The latter can be used to check whether the NTTT version being tested produces the expected output. Obviously, there may be differences between the expected output and NTTT output, but these differences should all be related to features that have not yet been implemented, not to features that have been implemented in the version being tested or earlier versions.

Checking the NTTT output with the expected output will be a manual process when not all features have been implemented. The easiest way to do this checking is to use a visual diff tool. [Meld](https://meldmerge.org/) is typically the tool to be used on Linux, but can also be used on Windows. Another nice tool for Windows is [WinMerge](https://winmerge.org/).

A single test case consists of one project and one language (into which the project has been translated and published). To be able to execute a test case, the following test data is needed:
* From the GitHub repository for the project, from the _l10n_master_ branch, the folder for the translation language. This is the main input for the correction process.
* From the GitHub repository for the project, from the _master_ branch, the _en_ folder. This is additional input for the correction process.
* From the GitHub repository for the project, from the _master_ branch, the folder for the translation language. This is the expected output of the correction process.

It may be wise to let NTTT write its output to an additional, initially empty, folder. This way, the output of NTTT can not only be compared to the expected output, but also to the original input, which may be useful when NTTT produces unexpected results.








