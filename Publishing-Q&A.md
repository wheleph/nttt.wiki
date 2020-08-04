# Publishing Q&A
This document gathers questions raised while preparing some translated projects for publication. These translated projects where: Chatbot, Ghostbusters and Paint Box; the translation language was Dutch (nl-NL). Version `0.1.1-SNAPSHOT` (version `0.1.0` with a minor bug fix) of 2020-07-21 of the `nttt` tool was used for tidying up the `meta.yml` and `markdown` files.

Please note that as this document is a *Q&A* we have decided to label the questions with **Q** and the answers with **A**.

## General
All projects contain one extra markdown file with respect to the English version. The final step is identical to the penultimate step, except for some differences in spaces and newlines. It looks like this is caused by the previously published version of these projects having a *Test yourself* step, right before the final *What’s next* step.

> **Q**: Should these obsolete files (containing the old final step) be deleted?

> **A**: To be given.

The `l10n` branch in GitHub contains the translated files to be corrected before being committed to the draft branch. Once publishing of the files in the draft branch was successful, the files will be committed to the master branch.

> **Q**: Are corrections committed to the draft (or master) branch in GitHub forwarded to Crowdin? This may avoid having to make the same corrections every time a project has to be re-published after some changes in the translation.

> **A**: Unfortunately, no. This is also one of the main reasons why we rarely go through the Re-publish column in Jira - the process is even more time-consuming, sometimes, than the publishing process because we have to correct everything all over again.

> **Q**: Which GitHub branch contains the English files that are used as input for CrowdIn? The master branch?

> **A**: Yes, the master branch.

> **Q**: Are these files processed in some way before being handed over to CrowdIn?

> **A**: No, they're not.

## The `meta.yml` file
The first line consists of `---` (3 dashes) only. The English version does not contain this line.

> **Q**: Is this line necessary? Should it be deleted?

> **A**: The short answer is it should not be deleted. The long one involves some discussion on the `YAML` syntax and how it works. If we take a look at a part of the documentation [here](https://yaml.org/spec/1.1/#l-yaml-stream), especially at sections 7.2, 7.3 and 7.4, we'll find out that the `---` mark is actually not compulsory. We should take this statement with a grain of salt however. If you take a look at section 7.1 in the above link you'll see how `YAML` supports a couple of directives that control how the documents are to be parsed or processed. Now, if these directives are to be used, then the beginning of document mark (`---`) MUST be used. The same goes if we are including 2 different documents in the same stream (like a file). In this case, the second document MUST be denoted by a line containing the `---` delimiter. The first one can however be *implicit*, that is, it can include the `---` mark but it's not mandatory. Anyway, we find language syntax interesting and we decided to delve a little bit deeper into the matter but the short answer still applies. As we are working with just one document in the `meta.yml` file and we are not using directives we can use *implicit* documents (without `---`) without a hitch. We can also use *explicit* documents beginning with `---` so that's why both versions seem to work. As we are only using a small subset of `YAML`'s features we can bend its syntax a little.

Some steps have a title enclosed in double quotes (`"`) or single quotes (`'`), others don't:

- In *Chatbot*, all steps with a challenge have a title enclosed in double quotes (`"`), all others don't.

- In *Ghostbusters*, all steps with a challenge have a title enclosed in single quotes (`'`), all others don't.

- In *Paint Box*, some steps (all those with a challenge and one more) have a title enclosed in single quotes (`'`), all others don't.

It looks like these quotes are copied from the English version, probably by CrowdIn.

> **Q**: Are these quotes necessary? Should they be deleted?

> **A**: Yes, they are necessary if the step title contains a colon or an apostrophe.

## Markdown (`.md`) files
Some lines contain two or three tags on a single line:

- `--- /hint --- --- hint ---`
- `--- /hint ------ /hints ---`
- `--- /hint ------ /hints --- --- /task ---`

> **Q**: Should these lines be split into two or three lines or can the tags stay on one line?

> **A**: They can stay on the same line.

Some files contain the strange character(s) *â€‹*. This looks like some special Unicode character.

> **Q**: Where do these characters come from? Should they be removed or replaced?

> **A**: They should be removed if the corresponding EN (English) file doesn’t contain them.