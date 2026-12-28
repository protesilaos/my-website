---
title: "Emacs: the Doric themes development version is now built on top of Modus"
excerpt: "The current development version of the doric-themes is now built on top of the modus-themes."
---

This concerns the current development target of my `doric-themes`. As
I mentioned in a previous announcement, the plan is to retain the
minimalist aesthetic of Doric while having the customisability and
reliability of the Modus themes. It also is easier for me to maintain
all my theme projects this way.

Building Doric on top of Modus gives users access to all user options
that Modus supports. For example, to have headings of varying heights,
to override specific entries in the palette (e.g. for headings with
distinct colours), determine which themes should be handled by the
command `modus-themes-rotate`, and much more as documented in the
manual of the Modus themes.

I will continue testing the new Doric themes for another month or so.
They are already looking "okay", but I am not content with that
standard. The difference between a good and an excellent theme is a
matter of details.

If you do try the development version, please let me know if something
looks strange to you.

Below is the copy of the commit I just pushed. You will notice that I
greatly reduced the size of `doric-themes.el` while making some
necessary adjustments to the individual theme files.

```
commit 72d21306fe8e9c125df1bb5988afbc2df730ec68
Author: Protesilaos <info@protesilaos.com>
Date:   Mon Dec 28 16:05:22 2026 +0200

  BREAKING: Build the doric-themes on top of the modus-themes

  This is a WORK-IN-PROGRESS.

  I have already done plenty of teesting. The goal is to have the style
  of the Doric themes with the customisability of Modus.

  I wrote about this here: <https://protesilaos.com/codelog/2026-12-26-emacs-doric-next-modus/>.

 contrasts.org              |  883 +++++++++----------
 doric-almond-theme.el      |  112 ++-
 doric-beach-theme.el       |  112 ++-
 doric-borage-theme.el      |  112 ++-
 doric-cherry-theme.el      |  112 ++-
 doric-copper-theme.el      |  112 ++-
 doric-coral-theme.el       |  114 ++-
 doric-dark-theme.el        |  112 ++-
 doric-earth-theme.el       |  116 ++-
 doric-fire-theme.el        |  112 ++-
 doric-jade-theme.el        |  116 ++-
 doric-light-theme.el       |  112 ++-
 doric-lilac-theme.el       |  112 ++-
 doric-lion-theme.el        |  112 ++-
 doric-magma-theme.el       |  112 ++-
 doric-marble-theme.el      |  112 ++-
 doric-meadow-theme.el      |  112 ++-
 doric-mermaid-theme.el     |  112 ++-
 doric-mountain-theme.el    |  116 ++-
 doric-oak-theme.el         |  112 ++-
 doric-obsidian-theme.el    |  112 ++-
 doric-pine-theme.el        |  112 ++-
 doric-plum-theme.el        |  112 ++-
 doric-siren-theme.el       |  112 ++-
 doric-themes.el            | 2103 +++++---------------------------------------
 doric-tiger-theme.el       |  116 ++-
 doric-valley-theme.el      |  112 ++-
 doric-walnut-theme.el      |  116 ++-
 doric-water-theme.el       |  112 ++-
 doric-wind-theme.el        |  116 ++-
 tests/doric-themes-test.el |   98 ---
 31 files changed, 2608 insertions(+), 3638 deletions(-)
```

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
