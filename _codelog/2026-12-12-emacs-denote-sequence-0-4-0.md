---
title: "Emacs: denote-sequence version 0.4.0"
excerpt: "Information about the latest version of my denote-sequence package for Emacs."
---

The `denote-sequence` package provides an optional extension to
`denote` for naming files with a sequencing scheme. The idea is to
establish hierarchical relationships between files, such that the
contents of one logically follow or complement those of another.

+ Package name (GNU ELPA): `denote-sequence`
+ Official manual: <https://protesilaos.com/emacs/denote-sequence>
+ Git repository: <https://github.com/protesilaos/denote-sequence>
+ Backronym: Denote... Sequences Efficiently Queue Unsorted Entries
  Notwithstanding Curation Efforts.

Below are the release notes

* * *

## Update to denote-sequence 0.4.0

This is a small change that introduces some bug fixes and
quality-of-life refinements.

### Abstractions for a cache or database

As with the latest version of Denote, I have added the necessary
abstractions to allow other packages to plug in their own functions
for retrieving files and relevant data. The idea is to make it
possible for users to opt in to a package that provides an in-memory
cache or database integration. Nothing changes for existing users and
these sort of abstractions are tiny in themselves. Though the
potential is to have, say, an interactive graph, some kind of a
dashboard, `completion-at-point-functions`, and more.

I am working on the `denote-data` package. It should be available on
GNU ELPA within the coming days. It provides an optional in-memory
cache. That on its own is not especially useful, though what will come
after it is something that users may want. More to follow.

### Fixed `denote-sequence-reparent-recursive`

The command was not doing the right thing at all time, as reported by
jwayston in issue 25: <https://github.com/protesilaos/denote-sequence/issues/25>.
This should now be fixed, meaning that a recursive reparent operation
will update all the affected signatures to the correct value.

### Better prompts for `denote-sequence-find-{next,previous}-sibling`

The text shown in the minibuffer was using the wrong verb of "make"
instead of "find". Thanks to nescias for sending me the patches. The
changes are small, meaning that nescias does not need to assign
copyright to the Free Software Foundation.

On this note, I also fixed an internal bug related to how a relative
of a sequence was retrieved under certain circumstances.

Also tweaked the completion annotations shown in the minibuffer in
relevant prompts.

### New "up" motion in the `denote-sequence-view-hierarchy`

The command `denote-sequence-view-hierarchy` displays the hierarchy of
sequences in a dedicated buffer. Users can interact with it by folding
sequences, moving up/down/next/previous, and opening the file at
point.

Thanks to Peter Prevos for adding the "up" command by reusing a macro
that I had there for the others. This was done in pull request 26:
<https://github.com/protesilaos/denote-sequence/pull/26>.

Check the user option `denote-sequence-hierarchy-move-and-open` for
how the motion commands can behave in this context.
