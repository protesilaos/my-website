---
title: "Emacs: the next version of the 'doric-themes' will be Modus derived"
excerpt: "Information about the current development target of my 'doric-themes'."
---

I am rebuilding my `doric-themes` on top of my `modus-themes`. Since
about a year ago, Modus can be used as the basis for other themes.

Users should not notice any difference out-of-the-box with default
settings. Though the following will be affected:

- Users will benefit from all the user options that Modus provides.
  Palette overrides, headings with different heights and weights, and
  much more.
- Access to all Modus commands, such as `modus-themes-rotate` as well
  as `modus-themes-preview-colors`, among others.
- The option to enable the existing `modus-themes-include-derivatives-mode`
  so as to have, for example, the value of `modus-themes-to-rotate`
  set to `'(modus-operandi doric-oak ef-dream)`.
- Support for a wider range of faces as well as semantic palette
  mappings.
- The macro `doric-themes-with-colors` will be made obsolete. I plan
  to use the colour name specified by Modus: old code that relies on
  `doric-themes-with-colors` will no longer work. The same task can be
  handled by `modus-themes-with-colors`.

I have not pushed any changes yet. I am still testing the prototype.
Things are looking promising, though I need to refine a few things.

I expect the next version of Doric to be available towards the end of
January 2027.

## About the Doric themes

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

## About the Modus themes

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

