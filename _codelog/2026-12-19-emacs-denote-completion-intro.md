---
title: "Emacs: I am working on the new denote-completion package"
excerpt: "The 'completion-at-point-functions' backends for the Emacs Denote package."
---

Recently I published the `denote-data` package, which provides an
optional in-memory cache for Denote. As I have already hinted at, this
allows us to perform certain operations faster, such as to have
integration with `completion-at-point-functions` for in-buffer
completion. I have discussed this functionality at length here:

+ <https://protesilaos.com/codelog/2026-07-19-emacs-completion-at-point-functions/>
+ <https://protesilaos.com/codelog/2026-07-29-emacs-default-minibuffer-completion-overview/>
+ <https://protesilaos.com/codelog/2026-08-29-emacs-completion-preview-mode/>

My plan was to write `denote-completion` during a livestream but this
has been the coldest December ever, so I did it privately. It is a
pity, but the functionality is nice anyway.

## What `denote-completion` does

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

## Sample configuration

The package is not on GNU ELPA yet, so you have to install it from
source:

```elisp
(use-package denote-completion
  :init
  ;; Then upgrade it with the command `package-vc-upgrade' or `package-vc-upgrade-all'.
  (unless (package-installed-p 'denote-completion)
    (package-vc-install "https://github.com/protesilaos/denote-completion.git"))
  :config
  (add-hook 'completion-at-point-functions #'denote-completion-link))
```

Once I put it on GNU ELPA, you can use this instead and delete
the package you had built from source:

```elisp
(use-package denote-completion
  :ensure t
  :config
  (add-hook 'completion-at-point-functions #'denote-completion-link))
```

**UPDATE 2026-12-19 10:01 +0200:** You also need to have `denote-data`
set up:

```elisp
(use-package denote-data
  :ensure t
  :init
  ;; Here add any symbols you have modified which you want the cache to be aware of.
  (setq denote-data-asynchronous-build-variables-extra nil)
  :config
  (denote-data-mode 1))
```

## Sources

+ Package name (GNU ELPA): `denote-completion` (⚠️ Coming soon!!!)
+ Git repository: <https://github.com/protesilaos/denote-completion>
+ Backronym: DENOTE ... Completion Only Makes Pertinent Links
  Everywhere That Individuals Organise Notes.

## Further development

I know that the `company` package implements some keywords to handle
how the individual candidates display documentation and can be
presented in a standalone buffer. I have not covered those yet but I
will check if they are worth covering. I think I once saw somewhere
in core Emacs some `:company-` keyword for this matter, but I need to
search again.

At any rate, there can be additional functions for completion such as
to present only file titles, titles and signatures, and more, but I
prefer to develop those only if there is a need for them.
