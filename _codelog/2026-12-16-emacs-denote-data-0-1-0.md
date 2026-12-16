---
title: "Emacs: denote-data version 0.1.0"
excerpt: "Information about the latest version of my 'denote-data' package for Emacs."
---

+ Package name (GNU ELPA): `denote-data`
+ Git repository: <https://github.com/protesilaos/denote-data>
+ Backronym: DENOTE ... Data Assiduously Transferred Asynchronously.

Below are the release notes.

* * *

## An in-memory cache with no dependencies

With `denote-data` I have written something that is written entirely
in Emacs Lisp and has no external dependencies. The cache is created
when you enable `denote-data-mode` and it is cleared as soon as you
close Emacs. Nothing is written to a file and no other program is
involved.

## Same Denote, more options

I made changes to core Denote that do not affect how things work by
default. Before, we had code like this:

```elisp
(some-fn-to-get-data argument1 argument2)
```

Now we have this:

```elisp
(defvar fn-to-get-data 'some-fn-to-get-data)

(funcall fn-to-get-data argument1 argument2)
```

These are tiny abstractions. Though they provide the means to extend
how Denote works. External packages, such as `denote-data` can now set
the relevant variables to their own functions. Then they can handle
internally how the data is retrieved.

The idea is to speed things up. This may not be needed for the typical
use-case of Denote, though it is helpful for more involved workflows.

## Who needs `denote-data`

If you are happy with how Denote works right now, then you do not need
this package. `denote-data` is for the following use-cases:

1. You have several thousand notes with lots of links/backlinks and
   need to access data as fast as possible.
2. You have a large collection of files, many of which are images that
   you want to preview in Org files (remember that Denote is not only
   for "notes" but for every file name you care about).
3. You are a developer who intends to read from a cache in order to
   display a graph, or dashboard, or some completion interface, etc.
   (a little bird has told me something relevant, but more on that
   when we are ready).

If you have no such requirements, then congratulations: you have the
same simple use-case as I do. Keep using Denote without `denote-data`:
everything is exactly the same as before. I wrote the code because (i)
it is fun and (ii) I am the maintainer of Denote, after all.

Indeed, core Denote has been the same in terms of workflow since the
day I wrote the first version in 2022. That will never change because
the workflow is not a matter of the implementation details.

Enjoy!

## Thanks to Philip Kaludercic

Philip reviewed the package before adding it to GNU ELPA:
<https://lists.gnu.org/archive/html/emacs-devel/2026-12/msg00263.html>.

I implemented all of the suggested refinements, except the one about
possibly doing something with the help of `cl-loop`. I do not know
`cl-loop` and am not inclined to study it right now because I am not
convinced it is right to have that style of coding mixed with Elisp:
it looks strange to me and it may be harder to maintain code that
effectively uses two languages in one. Or maybe I simply do not know
enough and this concern is baseless: I will review `cl-loop`
eventually just as I did with `pcase` and friends.
