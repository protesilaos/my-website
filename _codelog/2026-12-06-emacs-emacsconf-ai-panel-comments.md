---
title: "Comments on the EmacsConf 2026 panel on AI"
excerpt: "My comments on the intersection of Emacs and AI, as this is discussed during EmacsConf 2026."
---

EmacsConf 2026 is next weekend. I am participating in the community
panel and have already published the comments I made during the video
recording of the main event:
<https://protesilaos.com/codelog/2026-11-08-emacsconf-community-panel-comments/>.
The Q&A session will be done live. Make sure to join us.

There is another panel on the intersection of Emacs and AI:
<https://emacsconf.org/2026/talks/llms/>. They are open to comments
from the community. Here are mine in the spirit of "one minute per
answer".

## The ideal AI in Emacs

> If you were to imagine an ideal AI software you would use with
> Emacs, how would it look like? How would it not look like? Would it
> be LLM text generator or entirely different architecture? What
> freedoms would it need: free/libre source code, open weights and
> training data if it is an LLM model, or something else? If your
> answer is that no such software should exist, that is a valid
> answer.

Life is the process of muddling through suboptimal situations.
Everything comes with trade-offs and whatever you enjoy is harmful if
taken to the extreme. For as long as humans are involved or affected,
we need to have responsible people handling things with care. An ideal
AI, however defined, will be no different. The ideal AI is benign when
it augments people and empowers them to do more with their available
resources, within the confines of responsibility, individual or
collective. The ideal AI is pernicious when its use leads to
complacency, the erosion of interpersonal trust, and ultimately the
prevalence of opportunistic nonsense. For Emacs, an ideal AI with the
full power of Lisp has immense potential to upgrade every aspect of
the computing experience. It is a matter of how it is used.
Personally, I would still not have a need for it, as I enjoy doing my
computing the old fashioned way: it keeps me sharp and super
effective.

## Emacs with or without AI

> There is a broad range of uses of AI within Emacs. Pick an
> Emacs-related scenario that you find especially exciting or
> worrisome and offer us a sense of why that is capturing your
> attention.

Technology is an indirect commentary on people. When I think of the
pros and cons of AI, I am always considering its application, which
brings humans into focus and, by extension, politics. For Emacs in
particular, its power is now available to more people. With the help
of LLMs and coding agents, users of all skill levels can develop
highly specialised workflows even without knowing any Elisp. This
might be good for the community as a whole because interesting ideas
can emerge. The downside is that AI right now is designed to be a
solitary consumer experience, so there is less of a need for a
community. What has always made Emacs relevant are the people around
it: maintainers, contributors, communicators, support groups, event
organisers, and more. If users stop seeking each other, or if their
involvement is not supported by the requisite expertise, Emacs as such
will become less interesting.

## Harms or benefits of LLM-generated text

> LLM-generated text can show up in many places not limited to source
> code (commit messages, documentation, mailing lists, etc). What do
> you think about harms or benefits (if any) of LLM-generated text in
> non-code scenarios?

What you keep doing reveals who you are. When you take the time to
write something in your own words, you are indirectly telling us that
you care about the topic, have thought it through, are willing to
become better yourself, and will likely remain involved. More so in
the context of a mailing list, where you must demonstrate that you are
actually reading what you are responding to. If you show no
commitment, we have no reason to think you are reliable. Trust is what
communities depend on. That granted, there is plenty of room for
automation. For example, the standard commit message style in
emacs.git can be delegated to a machine. There is nothing special
about it. Documentation can be done this way as well, assuming the
human involved provides the correct guidelines and checks everything
thoroughly. What matters though, is that all contributions are
consistent with the policies of Emacs. Right now the legal status of
LLM-generated output is unknown. It is better to err on the side of
caution: do not use LLMs anywhere in Emacs until further notice.

## Judging LLM code contributions

> Imagine a partly or fully LLM-generated code submitted to Emacs that
> implements a long-awaited feature, for example multi-threading
> support in Emacs or time-zone support in Org. How would you deal
> with such submission as a maintainer or as a user? What motivates
> your judgement? You can answer as a maintainer, as a user, or as
> both.

You praise what is worthwhile and merge only what you understand. If
the code is working and you are confident in every part of it, then
there is no problem about it in this regard. Whatever outstanding
issues pertain to matters of politics at-large, such as intellectual
property rights, humanity's role in climate change, how local
communities are treated by multinational corporations, and so on. All
of them are important. Anyone who cares should be involved in the
political process. Emacs is not going to fix the world. Still, the
maintainer cannot merge code without factoring in the general
sentiment of the community. Hotly contested issues have to be
discussed and an accord must be reached. Maintaining a free software
project is also about keeping people involved long-term. I would
personally merge the code if (i) there was no issue with copyleft and
(ii) existing contributors were not objecting to it.

## Anything to build around AI for the coming year

> What is one thing the Emacs community should build, document, or
> support around AI (be it LLM chatbots or other machine learning
> tech) in the next year? And one thing it should decline to do?

Focusing on the long-term improves the chances that "next year" will
have a productive "next year" after it. For Emacs specifically, my
focus is on copyleft. Until we figure out the legal issues, I am
against LLM-generated code in Emacs. It is a pity to dilute decades
worth of free software with contributions that cannot be licensed
under our preferred terms. Though new packages not related to GNU ELPA
can be written with AI in the loop because their code is not part of
Emacs. They can still show us something useful and address problems
people have today. I welcome those solutions, am happy that users can
get what they need, and am interested to learn from others. Whatever
the specifics though, we are all here because there has been a
community built around an ethos of sharing. I want everyone to remain
involved. The big ideas continue to come from people. And even if
machines can be more inventive, we still want to socialise for the fun
of it.
