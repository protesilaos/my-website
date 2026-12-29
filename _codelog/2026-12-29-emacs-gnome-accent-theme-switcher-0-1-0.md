---
title: "Emacs: gnome-accent-theme-switcher version 0.1.0"
excerpt: "Information about the latest version of my gnome-accent-theme-switcher package for Emacs."
---

Make Emacs use the theme styles of the GNOME desktop environment.

+ Git repository: <https://github.com/protesilaos/gnome-accent-theme-switcher>
+ Video demonstration (wrote it live!): <https://protesilaos.com/codelog/2026-02-13-emacs-gnome-accent-theme-switcher/>

Below are the release notes.

* * *

## Version 0.1.0 on 2026-12-29

The package has been stable and usable for months though. But tagging
this version gave the opportunity to review the code, make some final
refinements, and, more importantly, come up with backronyms.


### Make Emacs follow the GNOME accent and light/dark preference

In the GNOME desktop environment there are options to personalise the
appearance of some user interface elements. One is to pick an accent
colour, such as blue, pink, and green. Another is to choose whether
you want a light or a dark background. The latter choice also affects
the style of websites that are designed accordingly (such as my
website, protesilaos.com).

Enable `gnome-accent-theme-switcher-mode` to make Emacs respond to
changes in those GNOME settings. For example, if you switch from light
to dark, Emacs will automatically change from the `modus-operandi`
theme to `modus-vivendi`


### Specify your favourite themes

Define your preferred themes per accent colour and light or dark
preference by modifying the user option `gnome-accent-theme-switcher-collection`.

By default, it covers practically all my themes across the packages
`modus-themes`, `ef-themes`, `doric-themes`, and `standard-themes`.

Because there are so many themes, when a new one is loaded you will
get a message in the echo area with something like this:

```
"From accent `pink' loaded `ef-summer' among `(ef-summer ef-reverie doric-cherry ef-kassio)'"
```

Set the user option `gnome-accent-theme-switcher-report-theme` to `nil`
if you want to suppress those messages.


### Commands to switch styles on demand

You can change themes inside of Emacs but also affect GNOME itself. The
command `gnome-accent-theme-switcher-toggle-mode` toggles the GNOME
light/dark preference from inside Emacs. While the command
`gnome-accent-theme-switcher-change-accent` prompts for an accent
color and changes it accordingly.

The command `gnome-accent-theme-switcher-load-random-from-current-set`
loads a theme from the set that matches the current accent colour and
light/dark preference.


### Backronyms for GNOME ACCENT THEME SWITCHER

- Gnome Nonetheless Only Manages Epiphenomena
- Accent Choice Causally Effects Next Theme
- Themes Help Emacs Meet Expectations
- Switching Without Interruption Theme Colour Harmonies Embraces Randomness
