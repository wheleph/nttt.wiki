# Miscellaneous Issues
As the tool continues its development we have seem some non-technical issues pop up from time to time. We have devoted this wiki entry to gather them up so that anybody trying to solve them can be concerned only with this content. Without further ado let's get into them.

## Ownership
At the moment we are only working on getting `nttt` up and running. Nonetheless, automatizing the publishing process as well as any other translation efforts might require the help of some new tools. Anyway, all this software needs to be owned by somebody. That's why we need to decide whether this work is going to belong to the Raspberry Pi Foundation or to the translation community itself. In the latter case the translators could use and provide enhancements to the tools even though they are not owned by them.

## Multi-language Support
We are proud to be working with a translation community big enough to be able to tackle translations into 30 different languages. As every language is different the tools we code need to adapt themselves to special scenarios and situations that may be present in only a small subset of languages. In other words, our tools must support all 30 languages we currently translate projects into.

We could either support all these languages from the beginning or we could decide to start with a small subset of them and incrementally add the rest. If we were to go with this second approach we could start with: Dutch, Hindi and Ukranian as they represent a varied set of languages that's somewhat representative of must of the others.

## Testing
As we began discussing above, the developed tools need to be tested against a number of representative projects. Even though teams such as the Dutch one have already tried `nttt` on a handful of projects we need a bigger "project pool" against which to validate our work.

In an effort to test things as thoroughly as possible we may select random project samples covering at least the most important software (i.e. Scratch, Python, HTML/CSS, Sonic Pi...) and hardware platforms (i.e. Raspberry Pi and micro:bit). Nina and Maja could also tells us which projects gave them the most headaches to see how our tools hold up against them.

## Multi-platform Support
The world of computer operating systems is an ever changing one. Nonetheless, we can agree that Windows, MacOS and Linux all have a non-negligible user base. That's why we need to make our tools cross-platform so that translators can use them no matter what the run on their machines.

The easiest way to achieve this is coding in a language that easily supports several platform. We mustn't forget the programming language to use must be able to handle international character sets (such as japanese katakana) as well as platform specific characteristics like end-of-line characters, which is being worked on [here](https://github.com/wheleph/nttt/issues/17).

Given the above requisites we believe `Python` will have no trouble handling this jobs with features such as its universal end of line and it being an interpreted language.