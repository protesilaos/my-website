---
title: 'My packages and/or custom code for GNU Emacs'
excerpt: 'List of all my packages and/or custom code for GNU Emacs'
permalink: /emacs/
---

## Emacs Lisp Elements

A book that provides a big picture view of the Emacs Lisp programming
language by combining prose with code. The goal is to give readers an
idea of how Elisp works by showing some of the main concepts or
patterns discernible in everyday code.

Some chapters are beginner-friendly, while others dive into deeper
waters. Though I think everything is still approachable, as I try to
explain basic concepts and take things one step at a time.

The book is not meant to be a replacement for the built-in Emacs Lisp
Reference Manual. It simply gives you enough information to reason
about Elisp. Once you start extending Emacs, the rest will follow
naturally.

I hope you enjoy it and continue to have fun with Emacs.

+ Official page: <https://protesilaos.com/emacs/emacs-lisp-elements>
+ Git repository: <https://github.com/protesilaos/emacs-lisp-elements>

## Denote

Denote is a simple note-taking tool for Emacs.  It is based on the idea
that notes should follow a predictable and descriptive file-naming
scheme.  The file name must offer a clear indication of what the note is
about, without reference to any other metadata.  Denote basically
streamlines the creation of such files while providing facilities to
link between them.

Denote's file-naming scheme is not limited to "notes".  It can be used
for all types of file, including those that are not editable in Emacs,
such as videos.  Naming files in a consistent way makes their
filtering and retrieval considerably easier.  Denote provides relevant
facilities to rename files, regardless of file type.

[ Further down on this list I include more of my Denote-related packages. ]

+ Package name (GNU ELPA): `denote`
+ Official manual: <https://protesilaos.com/emacs/denote>
+ Change log: <https://protesilaos.com/emacs/denote-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/denote>
  + GitLab: <https://gitlab.com/protesilaos/denote>
+ Video demo: <https://protesilaos.com/codelog/2022-06-18-denote-demo/>
+ Backronyms: Denote Everything Neatly; Omit The Excesses.  Don't Ever
  Note Only The Epiphenomenal.

## Modus themes

Highly accessible themes, conforming with the highest standard for
colour contrast between background and foreground values (WCAG AAA).
They also are optimised for users with red-green or blue-yellow colour
deficiency.

The themes are very customisable and provide support for a wide range
of packages.  Their manual is detailed so that new users can get
started, while it also provides custom code for all sorts of more
advanced customisations.

Since August 2020, the original Modus themes (`modus-operandi`,
`modus-vivendi`) are built into Emacs version 28 or higher. Emacs 28
ships with `modus-themes` version `1.6.0`. Emacs 29 includes version
`3.0.0`. Emacs 30 provides version `4.4.0`. Version 4 is a major
refactoring of how the themes are implemented and customized. Such
major versions are not backward-compatible due to the limited
resources at my disposal to support multiple versions of Emacs and of
the themes across the years.

Starting with version `5.0.0` of the `modus-themes` (Emacs 31), other
packages can be built on top to provide their own "Modus" derivative
themes. The manual has a section about building on top of Modus. My
`ef-themes` and `standard-themes` are done in this way, for example
(versions `2.0.0` and `3.0.0`, respectively).

+ Package name (GNU ELPA): `modus-themes`
+ Official manual: <https://protesilaos.com/emacs/modus-themes>
+ Change log: <https://protesilaos.com/emacs/modus-themes-changelog>
+ Colour palette: <https://protesilaos.com/emacs/modus-themes-colors>
+ Sample pictures: <https://protesilaos.com/emacs/modus-themes-pictures>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/modus-themes>
  + GitLab: <https://gitlab.com/protesilaos/modus-themes>
+ Backronym: My Old Display Unexpectedly Sharpened ... themes.

## Ef (εὖ) themes

The `ef-themes` are a collection of light and dark themes for GNU
Emacs that provide colourful ("pretty") yet legible options for users
who want something with a bit more flair than my `modus-themes` or my
minimalist `doric-themes`.

Starting with version `2.0.0`, the `ef-themes` are built on top of the
`modus-themes`. This means that all customisation options of the Modus
themes apply to the Ef themes. Same for all Modus commands that load a
theme. Enable `ef-themes-take-over-modus-themes-mode` to set up this
arrangement (or enable `modus-themes-include-derivatives-mode` instead
to blend Ef and Modus into one collection).

+ Package name (GNU ELPA): `ef-themes`
+ Official manual: <https://protesilaos.com/emacs/ef-themes>
+ Change log: <https://protesilaos.com/emacs/ef-themes-changelog>
+ Sample pictures: <https://protesilaos.com/emacs/ef-themes-pictures>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/ef-themes>
  + GitLab: <https://gitlab.com/protesilaos/ef-themes>
+ Backronym: Eclectic Fashion in Themes Hides Exaggerated Markings,
  Embellishments, and Sparkles.

## Doric themes

The Doric themes use few colours and will appear monochromatic in many
contexts. They are my most minimalist themes. Styles involve the
careful use of typographic features and subtleties in colour gradients
to establish a consistent rhythm.

If you want maximalist themes in terms of colour, check my `ef-themes`
package. For something in-between, which I would consider the best
"default theme" for a text editor, opt for my `modus-themes`.

+ Package name (GNU ELPA): `doric-themes`
+ Sample pictures: <https://protesilaos.com/emacs/doric-themes-pictures>
+ Git repository: <https://github.com/protesilaos/doric-themes>
+ Backronym: Doric Only Really Intensifies Conservatively ... themes.

## Fontaine

Fontaine allows the user to define detailed font configurations and set
them on demand.  For example, one can have a `regular-editing` preset
and another for `presentation-mode` (these are arbitrary, user-defined
symbols): the former uses small fonts which are optimised for writing,
while the latter applies typefaces that are pleasant to read at
comfortable point sizes.

+ Package name (GNU ELPA): `fontaine`
+ Official manual: <https://protesilaos.com/emacs/fontaine>
+ Change log: <https://protesilaos.com/emacs/fontaine-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/fontaine>
  + GitLab: <https://gitlab.com/protesilaos/fontaine>
+ Backronym: Fonts, Ornaments, and Neat Typography Are Irrelevant in Non-graphical Emacs.

## spacious-padding

This package provides a global minor mode to increase the
spacing/padding of Emacs windows and frames.  The idea is to make
editing and reading feel more comfortable.  Enable the mode with `M-x
spacious-padding-mode`.  Adjust the exact spacing values by modifying
the user option `spacious-padding-widths`.

Inspiration for this package comes from [Nicolas Rougier's impressive
designs](https://github.com/rougier) and [Daniel Mendler's
`org-modern` package](https://github.com/minad/org-modern).

+ Package name (GNU ELPA): `spacious-padding`
+ Official manual: <https://protesilaos.com/emacs/spacious-padding>
+ Change log: <https://protesilaos.com/emacs/spacious-padding>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/spacious-padding>
  + GitLab: <https://gitlab.com/protesilaos/spacious-padding>
+ Sample images:
  - <https://protesilaos.com/codelog/2023-06-03-emacs-spacious-padding/>
  - <https://protesilaos.com/codelog/2023-11-15-spacious-padding-extra-ui-dev/>
+ Backronyms: Space Perception Adjusted Consistently Impacts Overall
  Usability State ... padding; Spacious ... Precise Adjustments to
  Desktop Divider Internals Neatly Generated.

## Beframe

`beframe` enables a frame-oriented Emacs workflow where each frame has
access only to the list of buffers visited therein.  In the interest of
brevity, we call buffers that belong to frames "beframed".

+ Package name (GNU ELPA): `beframe`
+ Official manual: <https://protesilaos.com/emacs/beframe>
+ Change log: <https://protesilaos.com/emacs/beframe-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/beframe>
  + GitLab: <https://gitlab.com/protesilaos/beframe>
+ Video demo: <https://protesilaos.com/codelog/2023-02-28-emacs-beframe-demo/>
+ Backronym: Buffers Encapsulated in Frames Realise Advanced
  Management of Emacs.

## Substitute

Efficiently replace targets in the buffer or context.

Substitute is a set of commands that perform text replacement (i)
throughout the buffer, (ii) limited to the current definition (per
`narrow-to-defun`), (iii) from point to the end of the buffer, and
(iv) from point to the beginning of the buffer. Variations of these
scopes are also available.

These substitutions are meant to be as quick as possible and, as such,
differ from the standard `query-replace` (which I still use when
necessary). The provided commands prompt for substitute text and
perform the substitution outright, without moving the point. The
target is the symbol/word at point or the text corresponding to the
currently marked region. All matches in the given scope are
highlighted by default.

+ Package name (GNU ELPA): `substitute`
+ Official manual: <https://protesilaos.com/emacs/substitute>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/substitute>
  + GitLab: <https://gitlab.com/protesilaos/substitute>
+ Video demo: <https://protesilaos.com/codelog/2023-01-16-emacs-substitute-package-demo/>
+ Backronym: Substitutions Uniformly Beget Standardisation for Text Invariably Transfigured Unto This Entry.

## TMR

TMR is an Emacs package that provides facilities for setting timers
using a convenient notation.  Lots of commands are available to operate
on timers, while there also exists a tabulated view to display all
timers in a nice grid.

+ Package name (GNU ELPA): `tmr`
+ Official manual: <https://protesilaos.com/emacs/tmr>
+ Change log: <https://protesilaos.com/emacs/tmr-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/tmr>
  + GitLab: <https://gitlab.com/protesilaos/tmr>
+ Video demonstration: <https://protesilaos.com/codelog/2026-01-19-emacs-timers-tmr-demo/>
+ Backronym: TMR May Ring; Timer Must Run.

## GNOME accent theme switcher

This is a small package that provides the minor mode
`gnome-accent-theme-switcher-mode`. Once enabled, this mode receives
input from the GNOME desktop environment to update the Emacs theme
based on the user's choice of accent color and/or light/dark mode.
Those are settings provided by the GNOME desktop environment.

The user option `gnome-accent-theme-switcher-collection` defines
the list of themes that are used for each accent color, grouped by
light and dark mode. By default, almost all of my themes are included,
spanning the packages `modus-themes`, `ef-themes`, `doric-themes`, and
`standard-themes`.

The command `gnome-accent-theme-switcher-toggle-mode` toggles the
GNOME light/dark preference from inside Emacs. While the command
`gnome-accent-theme-switcher-change-accent` prompts for an accent
color and changes it accordingly.

The command `gnome-accent-theme-switcher-load-random-from-current-set`
loads a theme from the set that matches the current accent colour and
light/dark preference.

+ Git repository: <https://github.com/protesilaos/gnome-accent-theme-switcher>
+ Video demonstration (wrote it live!): <https://protesilaos.com/codelog/2026-02-13-emacs-gnome-accent-theme-switcher/>
+ Backronyms for GNOME ACCENT THEME SWITCHER:
  - Gnome Nonetheless Only Manages Epiphenomena
  - Accent Choice Causally Effects Next Theme
  - Themes Help Emacs Meet Expectations
  - Switching Without Interruption Theme Colour Harmonies Embraces Randomness

## Pub trivia

A quiz to answer multiple choice questions. Invoke the command
`pub-trivia` to get started.

+ Git repository: <https://github.com/protesilaos/pub-trivia>
+ Backronyms: Prot Understands Basic ... TRIVIA; PUB ... Trivia
  Randomly Inserted Verily Inspire Angst.
+ Video demonstration (wrote it live!): <https://protesilaos.com/codelog/2026-11-11-emacs-pub-trivia-package-scratch/>

## Institution calendar

The `institution-calendar` package augments the `M-x calendar` buffer
to include the week number of the current institution's calendar term
(e.g. the University of Oxford counts the week of 2026-02-11 as week 2
of the Hilary term). The manual shows how you can define your own
institution. The universities of Oxford and Cambridge are supported by
default.

+ Official manual: <https://protesilaos.com/emacs/institution-calendar>
+ Git repository: <https://github.com/protesilaos/institution-calendar>
+ Screenshot: <https://protesilaos.com/codelog/2026-02-11-emacs-institution-calendar/>
+ Backronyms: Interestingly Nothing Serving Teachers Implement Term
  Utilities Took Inspiration from Oxford Novices... calendar;
  Institution ... Cambridge Added Lent Entry Notwithstanding Dates
  Already Recorded.

## Modus themes exporter

Export a `modus-themes` (or derivative like the `ef-themes` and the
`standard-themes`) to other applications. The idea is to have the
colours that Emacs uses be applied to your terminal emulator or other
text editor.

+ Git repository: <https://github.com/protesilaos/modus-themes-exporter>
+ Backronym: modus-themes... Export Xenotropically Preconfigured
  Orderly Rendered Terminal Emulator Reifications.

## aLtCaPs

The `altcaps` package is a small, focused-in-scope tool that helps
users communicate mockery or sarcasm effectively.  It does this by
alternating the letter casing of characters in the words it affects.

+ Package name (GNU ELPA): `altcaps`
+ Official manual: <https://protesilaos.com/emacs/altcaps>
+ Change log: <https://protesilaos.com/emacs/altcaps-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/altcaps>
  + GitLab: <https://gitlab.com/protesilaos/altcaps>
+ Backronyms: Alternating Letters Transform Casual Asides to Playful
  Statements.  ALTCAPS Lets Trolls Convert Aphorisms to Proper
  Shitposts.

## show-font

This package lets you preview a font inside of Emacs. It does so in
three ways:

- Prompt for a font on the system and display it in a buffer.
- List all known fonts in a buffer, with a short preview for each.
- Provide a major mode to preview a font whose file is among the
  installed ones.

Check out its sources:

+ Package name (GNU ELPA): `show-font`
+ Official manual: <https://protesilaos.com/emacs/show-font>
+ Change log: <https://protesilaos.com/emacs/show-font-changelog>
+ Git repository: <https://github.com/protesilaos/show-font>
+ Sample pictures: <https://protesilaos.com/codelog/2024-09-10-emacs-show-font-0-1-0/>
+ Backronym: Should Highlight Only With the Family Of the Named Typeface.

## buffer-to-pdf

Create a PDF out of your current buffer, exactly as you see it. To
produce a document, go to a buffer and invoke the command
`buffer-to-pdf`. It will prompt you for an orientation and then to
what it must. There are options to configure the result.

- Git repository: <https://github.com/protesilaos/buffer-to-pdf>.
- Video demonstration: <https://protesilaos.com/codelog/2026-05-02-emacs-buffer-to-pdf-new-package/>.
- Backronym: Bewitched Users Find Files Effortlessly Rendered To PDF.

## Logos

This package provides a simple approach to setting up a "focus mode".
It uses the `page-delimiter` (typically `^L`) or the outline together
with some commands to move between pages whether narrowing is in effect
or not.  It also provides some optional aesthetic tweaks which come into
effect when the buffer-local `logos-focus-mode` is enabled.  The manual
shows how to extend the code to achieve the desired result.

(all my videos since early 2022 use `logos`).

+ Package name (GNU ELPA): `logos`
+ Official manual: <https://protesilaos.com/emacs/logos>
+ Change log: <https://protesilaos.com/emacs/logos-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/logos>
  + GitLab: <https://gitlab.com/protesilaos/logos>
+ Video demo: <https://protesilaos.com/codelog/2022-03-11-emacs-logos-demo/>
+ Backronyms: `^L` Only Generates Ostensible Slides; Logos Optionally Goes through Outline Sections.

## Pulsar

This is a small Emacs package that automatically highlights the current
line after certain functions are invoked. It can also highlight a line
or region on demand. The idea is to make it easier to find where the
point is, what was affected, and also to bring attention to something
in a buffer. [Watch the original demo](https://protesilaos.com/codelog/2022-03-14-emacs-pulsar-demo/) (2022-03-14).

+ Package name (GNU ELPA): `pulsar`
+ Official manual: <https://protesilaos.com/emacs/pulsar>
+ Change log: <https://protesilaos.com/emacs/pulsar-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/pulsar>
  + GitLab: <https://gitlab.com/protesilaos/pulsar>
+ Backronym: Pulsar Unquestionably Luminates, Strictly Absent the Radiation.

## Lin

Lin is a stylistic enhancement for Emacs' built-in `hl-line-mode`.  It
remaps the `hl-line` face (or equivalent) buffer-locally to a style that
is optimal for major modes where line selection is the primary mode of
interaction.

The idea is that `hl-line-mode` cannot work equally well for contexts
with competing priorities: (i) line selection, or (ii) simple line
highlight.  In the former case, the current line needs to be made
prominent because it carries a specific meaning of some significance in
the given context: the user has to select a line.  Whereas in the latter
case, the primary mode of interaction does not revolve around the line
highlight itself: it may be because the focus is on editing text or
reading through the buffer's contents, so the current line highlight is
more of a reminder of the point's location on the vertical axis.

Lin can also integrate with the GNOME desktop environment to update
its `lin-face` when the user changes an accent colour. This is what
the minor mode `lin-gnome-accent-color-mode` is for.

+ Package name (GNU ELPA): `lin`
+ Official manual: <https://protesilaos.com/emacs/lin>
+ Change log: <https://protesilaos.com/emacs/lin-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/lin>
  + GitLab: <https://gitlab.com/protesilaos/lin>
+ Backronym: LIN Is Noticeable.

## Cursory

Cursory lets users define preset configurations for the cursor. Those
cover the style of the cursor (e.g. box or bar), whether it is
blinking or not, and how fast, as well as the colour it uses. Having
distinct presets makes it easy to switch between, say, a "reading
mode" with an ambient cursor and a "presentation mode" with a cursor
that is more noticeable and thus easier to spot.

+ Package name (GNU ELPA): `cursory`
+ Official manual: <https://protesilaos.com/emacs/cursory>
+ Change log: <https://protesilaos.com/emacs/cursory-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/cursory>
  + GitLab: <https://gitlab.com/protesilaos/cursory>
+ Backronym: Cursor Usability Requires Styles Objectively Rated Yearlong.

## Notmuch Indicator

This package renders an indicator with an email count of the `notmuch`
index on the Emacs mode line. The underlying mechanism is that of
`notmuch-count(1)`, which is used to find the number of items that
match the given search terms. In practice, the user can define one or
more searches and display their counters. These form a string which
realistically is like: `@50 😱1000 ♥️0` for unread messages, bills, and
fan letters, respectively.

+ Package name (GNU ELPA): `notmuch-indicator`
+ Official manual: <https://protesilaos.com/emacs/notmuch-indicator>
+ Change log: <https://protesilaos.com/emacs/notmuch-indicator-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/notmuch-indicator>
  + GitLab: <https://gitlab.com/protesilaos/notmuch-indicator>
+ Backronym: notmuch-... Interested in Neatly Displayed Indicators
  that Count Any Terms Ordinarily Requested.

## Dired Preview

This is a simple and robust package to automatically preview in a side
window the file at point in Dired buffers.  Preview windows are closed
when they are no longer relevant, while preview buffers are killed if
they have not been used for other purposes beside previewing.  The
package provides several customisation options to control its
behaviour.

+ Package name (GNU ELPA): `dired-preview`
+ Official manual: <https://protesilaos.com/emacs/dired-preview>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/dired-preview>
  + GitLab: <https://gitlab.com/protesilaos/dired-preview>
+ Backronym: Directories Invariably Render Everything Decently; PDFs
  Require Extra Viewing Instructions for Emacs to Work.

## Denote data

An optional, in-memory cache that can speed up all sorts of Denote
operations, such as for retrieving backlinks and finding the path to a
given Denote identifier. Enable `denote-data-mode` and the rest will
happen in the background. Re-enable the mode if you ever need to
rebuild the cache.

If you are happy with your current use of Denote, you do not need
`denote-data`.

This package can open up new possibilities for package developers. Its
data can be used to display a graph or other visuals, to perform
`completion-at-point-functions`, and more.

`denote-data` implements what is described in the manual of Denote
about abstractions that can extend how Denote retrieves relevant data:
<https://protesilaos.com/emacs/denote#h:175b3b5f-4490-4cb0-81d7-26652cf08e79>.

+ Package name (GNU ELPA): `denote-data`
+ Git repository: <https://github.com/protesilaos/denote-data>
+ Backronym: DENOTE ... Data Assiduously Transferred Asynchronously.

## Denote completion

This package defines `completion-at-point-functions` for Denote. They
can be used to insert a link at point in a manner that may feel more
natural than invoking the command `denote-link`.

The `denote-completion-link` triggers if the text it is completing
against starts with the `denote-completion-prefix` (the `@` by
default). The completion interface shows Denote file paths. Picking
one will create a Denote link to that file's identifier.

The `denote-completion-link-everywhere` is like the above except that
it does not need the `denote-completion-prefix`. Whether to use a
prefix or not is a matter of preference.

The functions `denote-completion-link-id-only` and
`denote-completion-link-everywhere-id-only` are the same as above
except the link they insert does not have a description. This is how
the `denote-link` command (and related) do it when a prefix argument
is provided.

By the way, I have explained the `completion-at-point-functions` here:

+ <https://protesilaos.com/codelog/2026-07-19-emacs-completion-at-point-functions/>
+ <https://protesilaos.com/codelog/2026-07-29-emacs-default-minibuffer-completion-overview/>
+ <https://protesilaos.com/codelog/2026-08-29-emacs-completion-preview-mode/>

+ Package name (GNU ELPA): `denote-completion` (⚠️ Coming soon!!!)
+ Git repository: <https://github.com/protesilaos/denote-completion>
+ Backronym: DENOTE ... Completion Only Makes Pertinent Links
  Everywhere That Individuals Organise Notes.

## Denote Org (extras for integrating Denote with Org)

The `denote-org` package contains extra features that better integrate
Denote with Org mode. These used to be available as part of the main
`denote` package in a file called `denote-org-extras.el`, but now live
in this standalone package to main things easier to maintain and
understand.

With `denote-org`, users have Org-specific extensions such as dynamic
blocks, links to headings, and splitting an Org subtree into its own
standalone file. This package's official manual covers the
technicalities.

+ Package name (GNU ELPA): `denote-org`
+ Official manual: <https://protesilaos.com/emacs/denote-org>
+ Git repository: <https://github.com/protesilaos/denote-org>
+ Backronym: Denote... Ordinarily Restricts Gyrations.

## Denote Sequence (Sequence notes or Folgezettel with Denote)

The `denote-sequence` package provides an optional extension to
`denote` for naming files with a sequencing scheme. The idea is to
establish hierarchical relationships between files, such that the
contents of one logically follow or complement those of another.

+ Package name (GNU ELPA): `denote-sequence`
+ Official manual: <https://protesilaos.com/emacs/denote-sequence>
+ Git repository: <https://github.com/protesilaos/denote-sequence>
+ Backronym: Denote... Sequences Efficiently Queue Unsorted Entries
  Notwithstanding Curation Efforts.

## Denote Journal (extras for dailies)

The `denote-journal` package makes it easier to use Denote for
journaling. While it is possible to use the generic `denote` command
(and related) to maintain a journal, this package defines extra
functionality to streamline the journaling workflow.

The code of `denote-journal` used to be bundled up with the `denote`
package before version `4.0.0` of the latter and was available in the
file `denote-journal-extras.el`. Users of the old code will need to
adapt their setup to use the `denote-journal` package. This can be
done by replacing all instances of `denote-journal-extras` with
`denote-journal` across their configuration.

+ Package name (GNU ELPA): `denote-journal`
+ Official manual: <https://protesilaos.com/emacs/denote-journal>
+ Git repository: <https://github.com/protesilaos/denote-journal>
+ Backronym: Denote... Journaling Obviously Utilises Reasonableness
  Notwithstanding Affectionate Longing.

## Consult-Denote

Glue code to integrate my `denote` package with Daniel Mendler's
`consult`. The idea is to enhance minibuffer interactions, such as by
providing a preview of the file-to-linked/opened and by adding more
sources to the `consult-buffer` command.

+ Package name (GNU ELPA): `consult-denote`
+ Official manual: <https://protesilaos.com/emacs/consult-denote>
+ Git repository: <https://github.com/protesilaos/consult-denote>
+ Backronym: Consult-Orchestrated Navigation and Selection of
  Unambiguous Targets...denote.

## Denote Merge

The `denote-merge` package provides commands and relevant user options
to streamline the work of merging contents from one Denote file to
another. This is for users who periodically review their notes to add,
remove, or otherwise consolidate their accumulated knowledge.

+ Git repository: <https://github.com/protesilaos/denote-merge>
+ Official manual: <https://protesilaos.com/emacs/denote-merge>
+ Backronym: Denote... Merging Eventually Reformats the Given Entries.

## Denote Silo

The `denote-silo` package makes it easier to work with multiple
"silos", as explained in the Denote manual. In short, a "silo" is a
localised `denote-directory` that is not connected to the
default/global `denote-directory` and other silos.

The code of `denote-silo` used to be bundled up with the `denote`
package before version `4.0.0` of the latter and was available in the
file `denote-silo-extras.el`. Users of the old code will need to adapt
their setup to use the `denote-silo` package. This can be done by
replacing all instances of `denote-silo-extras` with `denote-silo`
across their configuration.

+ Package name (GNU ELPA): `denote-silo`
+ Official manual: <https://protesilaos.com/emacs/denote-silo>
+ Git repository: <https://github.com/protesilaos/denote-silo>
+ Backronym: Denote... Silos Insulate Localised Objects.

## Denote Markdown

The `denote-markdown` package provides some convenience functions to
better integrate Markdown with Denote. This is mostly about converting
links from one type to another so that they can work in different
applications (because Markdown does not have a standardised way to
define custom link types).

The code of `denote-markdown` used to be bundled up with the `denote`
package before version `4.0.0` of the latter and was available in the
file `denote-md-extras.el`. Users of the old code will need to adapt
their setup to use the `denote-markdown` package. This can be done by
replacing all instances of `denote-md-extras` with `denote-markdown`
across their configuration.

+ Package name (GNU ELPA): `denote-markdown`
+ Official manual: <https://protesilaos.com/emacs/denote-markdown>
+ Git repository: <https://github.com/protesilaos/denote-markdown>
+ Backronyms: Denote... Markdown's Ambitious Reimplimentations
  Knowingly Dilute Obvious Widespread Norms; Denote... Markup
  Agnosticism Requires Knowhow to Do Only What's Necessary.

## sxhkdrc-mode

This is a major mode for editing `sxhkdrc` files. SXHKD is the Simple
X Hot Key Daemon which is commonly used in minimalist desktop sessions
on Xorg (I use it with bspwm, herbstluftwm, and i3wm). The `sxhkdrc`
file configures key chords, binding them to commands. For the
technicalities, read the man page `sxhkd(1)`.

+ Package name (GNU ELPA): `sxhkdrc-mode`
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/sxhkdrc-mode>
  + GitLab: <https://gitlab.com/protesilaos/sxhkdrc-mode>
+ Backronym: Such Xenotropic Hot Keys Demonstrate Robustness and
  Configurability ... mode.

## Standard themes

The `standard-themes` are a collection of light and dark themes for
GNU Emacs. The `standard-light` and `standard-dark` emulate the
out-of-the-box looks of Emacs (which technically do NOT constitute a
theme) while bringing to them thematic consistency, customizability,
and extensibility. Other themes are stylistic variations of those.

In practice, the Standard themes take the default style of the
font-lock and Org faces, complement it with a wider and harmonious
colour palette, address many inconsistencies, and apply established
semantic patterns across all interfaces by supporting a large number
of packages.

Starting with version `3.0.0`, the `standard-themes` are built on top of the
`modus-themes`. This means that all customisation options of the Modus
themes apply to the Standard themes. Same for all Modus commands that load a
theme. Enable `standard-themes-take-over-modus-themes-mode` to set up this
arrangement (or enable `modus-themes-include-derivatives-mode` instead
to blend Standard and Modus into one collection).

+ Package name (GNU ELPA): `standard-themes`
+ Official manual: <https://protesilaos.com/emacs/standard-themes>
+ Change log: <https://protesilaos.com/emacs/standard-themes-changelog>
+ Sample pictures: <https://protesilaos.com/emacs/standard-themes-pictures>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/standard-themes>
  + GitLab: <https://gitlab.com/protesilaos/standard-themes>
+ Backronym: Standard Themes Are Not Derivatives but the
  Affectionately Reimagined Default ... themes.

## Minibuffer Confines Transcended (mct.el)

[ **UPDATE 2026-09-03:** Starting with Emacs 31, this package is no
  longer needed. You can get almost the same experience by configuring
  built-in features. I did a video on the matter:
  <https://protesilaos.com/codelog/2026-07-29-emacs-default-minibuffer-completion-overview/>. ]

Opinionated changes and enhancements to the default minibuffer
completion UI of Emacs:

- Live completions to update the results as you type.

- Passlist and blocklist of commands or completion categories to
  control whether the `*Completions*` buffer shows up eagerly.

- Other relevant options to control when the `*Completions*` are
  displayed.

- Per command or completion category sorting methods.

- A cleaner `*Completions*` buffer, optionally without a mode line.

- Commands to cycle from the minibuffer to the `*Completions*` and
  vice versa.

In essence, MCT is (i) a layer of interactivity on top of the
out-of-the-box completion experience, and (ii) glue code that
combines built-in functionalities to make the default completion
framework work like that of more featureful third-party options.

+ Package name (GNU ELPA): `mct`
+ Official manual: <https://protesilaos.com/emacs/mct>
+ Change log: <https://protesilaos.com/emacs/mct-changelog>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/mct>
  + GitLab: <https://gitlab.com/protesilaos/mct>
+ Video demo: <https://protesilaos.com/codelog/2021-10-22-emacs-mct-demo/>
+ Backronym: Minibuffer Confines Transcended; Minibuffer and
  Completions in Tandem.

## The official Emacs TUTORIAL in Greek

I am the author and maintainer of the `TUTORIAL.el_GR` file that is
part of Emacs 29 since 2022-05-08. You can find it in the Emacs source
code inside the `etc/tutorials/` directory. If you report a bug about
it with `M-x report-emacs-bug`, consider adding me in carbon copy
(Cc). The `etc/tutorials/TUTORIAL.translators` file mentions the email
address you should use.

## Dotemacs

My personal Emacs configuration.  It is comprehensive, both in terms of
the [custom] code it contains as well as the documentation on what each
piece of functionality does.

+ Website: <https://protesilaos.com/emacs/dotemacs>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/dotfiles>
  + GitLab: <https://gitlab.com/protesilaos/dotfiles>
+ Video demo: <https://protesilaos.com/codelog/2023-12-18-emacs-org-advanced-literate-conf/>
+ Backronym: Do Observe, Transpose, Examine, or Mirror All
  Configurations, Stranger (dotemacs); Dotfiles Operate Transparently
  For the Included Linux and Emacs Setups (dotfiles).

## Theme buffet

The `theme-buffet` package arranges to automatically change themes
during specific times of the day or at fixed intervals. The collection
of themes is customisable, with the default options covering the
built-in Emacs themes as well as my `modus-themes` and `ef-themes`.

Bruno Boal is the lead developer and I am a co-maintainer.

+ Package name (GNU ELPA): `theme-buffet`
+ Git repo on SourceHut: <https://git.sr.ht/~bboal/theme-buffet>
  - Mirrors:
    + GitHub: <https://github.com/BBoal/theme-buffet>
    + Codeberg: <https://codeberg.org/BBoal/theme-buffet>
+ Mailing list: <https://lists.sr.ht/~bboal/general-issues>
+ Backronym: Themes Harmoniously Exchanged Mid Evening Beget
  Understandable Feelings of Fascination, Excitement, and Thrill.

## Aporetic

This is not an "Emacs package" per se though I use it full time in my
Emacs setup (it complements my work on Emacs themes and `fontaine`, for
example).

Customised build of the Iosevka typeface, with a consistent rounded
style and overrides for almost all individual glyphs in both upright
(roman) and slanted (italic) variants. This is the successor to my
now-discontinued "Iosevka Comfy" fonts.

+ Git repository: <https://github.com/protesilaos/aporetic>.
+ Sample pictures: <https://protesilaos.com/emacs/aporetic-fonts-pictures>
+ Backronym: Aporetic's Predecessor Objects' Reserved Eponym Truly Included "Comfy".

## Iosevka Comfy

[ As of 2025-02-04, the Iosevka Comfy project is discontinued:
  <https://protesilaos.com/codelog/2025-02-04-aporetic-fonts-1-0-0/>.
  The main reason is that "Iosevka" is a reserved name. See my
  Aporetic fonts instead. ]

This is not an "Emacs package" per se though I use it full time in my
Emacs setup (it complements my work on Emacs themes and `fontaine`, for
example).

_Iosevka Comfy_ is a customised build of the Iosevka typeface, with a
consistent rounded style and overrides for almost all individual
glyphs in both roman (upright) and italic (slanted) variants.  Many
font families are available, covering a broad range of typographic
weights.  The README file in the git repository covers all the
technicalities.

+ Git repositories:
  + GitHub: <https://github.com/protesilaos/iosevka-comfy>
  + GitLab: <https://gitlab.com/protesilaos/iosevka-comfy>
+ Sample pictures: <https://protesilaos.com/emacs/iosevka-comfy-pictures>
+ Backronym: Iosevka ... Could Only Modify a Font, Yes.

## Mandoura

⚠️ WORK-IN-PROGRESS

Use MPV to play media files via Dired.

The name of this package is a reference to a Greek musical instrument
from the island of Crete.  Though according to the Oracle of Delphi,
it is a cryptic message for future generations: "MPV Access Needs
Dired to Output User's Requested Audio".

+ Package name (GNU ELPA): `mandoura` (⛔ not available yet)
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/mandoura>
  + GitLab: <https://gitlab.com/protesilaos/mandoura>
+ Backronym: MPV Access Needs Dired to Output User's Requested Audio.

## Research (research.el)

⚠️ WORK-IN-PROGRESS

Run shell searches and store them reproducibly in buffers.

The goal of `research.el` ("re-search" is a shorthand for "repeatable
search") is to provide a thin wrapper for shell invocations that
search for file names or file contents.  The output is stored in an
Emacs buffer which retains the parameters that generated it.  This
buffer can then repeat the command that created it by means of
`revert-buffer` (bound to `g` by default).  File paths are
automatically buttonised so that they can be used as links to the file
they reference.

RESEARCH provides the means to write the Emacs Lisp that wraps around
the desired shell invocation.  We call the resulting commands and the
buffers they generate "re-searchable".

+ Package name (GNU ELPA): `research` (⛔ not available yet)
+ Official manual: <https://protesilaos.com/emacs/research>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/research>
  + GitLab: <https://gitlab.com/protesilaos/research>
+ Backronym: Repeat Ephemeral Searches in Emacs via Access to
  Reproducible Command Hubs.

## Agitate (experimental)

Agitate is a collection of commands or potentially useful functions
that expand on the available version control features of Emacs.  Those
are meant to complement a workflow that relies on the built-in Version
Control framework and its accoutrements (`diff-mode.el`,
`log-view.el`, `log-edit.el`, `vc-git.el`, and potentially others).

+ Package name (GNU ELPA): `agitate`
+ Official manual: <https://protesilaos.com/emacs/agitate>
+ Git repositories:
  + GitHub: <https://github.com/protesilaos/agitate>
  + GitLab: <https://gitlab.com/protesilaos/agitate>
+ Backronym: Another Git Interface Trying to Agitate Tranquil Emacsers.

## Custom Emacs build for Arch Linux (PKGBUILD)

This is just like every other package recipe for Arch.  We provide a
PKGBUILD and then `pacman` does the rest.  The project's README file
describes the procedure. ⛔ For experts only!

+ Git repositories:
  + GitHub: <https://github.com/protesilaos/emacs-arch-linux-pkgbuild>
  + GitLab: <https://gitlab.com/protesilaos/emacs-arch-linux-pkgbuild>
+ Backronym for "PKGBUILD ... of Emacs": Package Knowhow Germane to
  Building Unapologetically Individuated Local Design ... of Emacs.

* * *

For more on my Emacs-related contributions, check my [coding
blog](https://protesilaos.com/codelog) which includes lots of videos and
written publications on the topic.
