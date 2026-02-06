# edspec
Comprehensive specification for the construction of high quality terminal editor programs.

## Objective

This project represents an actively maintained specification of what makes an excellent terminal editor program. The objective
is for programming agents such as Claude Code, Codex, or Cursor to be able to use this specification to produce high quality terminal
editors for any purpose, specialized or general.

For example, if you are a git user and you want to build a terminal editor that would make it very easy for you to review diffs between
two commits in a repo and save that review to disk, you should be able to:
1. Tell your programming agent your use case.
2. Explain to your programming agent how you would like the UI to be laid out.
3. Point your programming agent at this specification.
4. Have your programming agent build you a terminal editor in a single shot that satisfies your use case and this specification and which is
a joy for me, Neeraj Kashyap (a.k.a. zomglings) to use.

Note that last point. This specification subjective to my tastes. So whether or not the editors produced following this specification are a joy for
*you* to use will depend on the overlap in our tastes. My personal goal with this specification is that you should be able to fork it and modify
it very easily to suit your own tastes as long as your tastes are not totally divergent from mine. If you care about terminal editors, chances are they are
not.

The specification does not constrain the language or any particular UI frameworks to be used in the creation of conformal editors. You and your
programming agents should be able to use whatever technology you feel comfortable with to produce the software that you will use.

This repository also contains an `edspec` program which can be used to validate the conformance of any particular editor to this spec. This allows you to
verify that a terminal editor produced by a programming agent according to this spec actually satisfies the spec. For all intents and purposes, the
`edspec` validator is the *formal* representation of this specification.

## Philosophy

### Why a specification?

Agentic tools such as Claude Code, Codex, and Cursor are making it easier and easier with each release to quickly write custom programs that non-trivially
improve productivity at any work related to or involving software. In their limit, assuming they maintain their current pace of improvement, our imaginations
become the only dampeners on how effective we are at such work.

But that's only the asymptotic behavior, and under the strong assumption that the rapid pace of improvement sustains itself. Even if this assumption does not
hold, these tools are already making it possible to build more (and more quickly) than we had even dreamed a few years ago. But currently,
far from the asymptotic behavior, directing these agents effectively is a hard-earned skill. It is a new form of metaprogramming. Like other forms
of metaprogramming, it is very difficult for humans.

In my experience, writing specifications which are detailed in the right ways and in which it is possible to formally verify conformance has been crucial to
effective collaboration with programming agents. I have experienced my greatest successes under this condition and my greatest failures in the absence of
this condition.

[Drew Breunig](https://www.dbreunig.com/)'s [`whenwords`](https://github.com/dbreunig/whenwords), a
["software library with no code"](https://www.dbreunig.com/2026/01/08/a-software-library-with-no-code.html)
brilliantly takes this notion to a logical extreme. This is my inspiration for `edspec`. The only difference is that the goal of creating terminal editors
is rather more generic and complex than that of `whenwords`. As such, `edspec` does contain some code. It contains code that can be used to test if a terminal
editor created according to its specification does indeed conform to it.

### Why terminal editors?

I spend most of my day in a terminal. This was already true before AI programming tools became available. With the advent of Claude Code and Codex, the amount
of time I spend in the terminal has increased significantly. These are now my interface to many tools, sites, and services that I would otherwise have accessed
through a GUI (such as Chrome) in the past.
