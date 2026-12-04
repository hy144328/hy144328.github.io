+++
date = '2026-12-04T11:46:01+01:00'
title = 'basedpyright is dead; long live Astral'
tags = ['neovim', 'python']
+++

{{< badge >}}neovim{{< /badge >}} {{< badge >}}python{{< /badge >}}

Last week, [`basedpyright`](https://docs.basedpyright.com/) entered [maintenance mode](https://detachhead.codeberg.page/workproperly/blog/2026/11/24/the-state-of-python-type-checking-and-the-future-of-basedpyright/).
I had intended to follow up my [note on IDE set-up](../20260417-neovim/) with another note on language server integration.
The discussion would have included `basedpyright` as my Python language server.
During summer-time, the next [shiny thing](../20261021-peanuts-0/) came along.
So I never got around to follow up.
And now it is too late, at least for `basedpyright`.

Originally, I used [Pyright](https://github.com/microsoft/pyright) as my Python language server.
If I remember correctly, this was my first language server to install since Python is the lingua franca for data engineers and scientists.
I did not put much thought into the choice.
Neovim uses Pyright to illustrate [how to get started with language servers](https://github.com/neovim/nvim-lspconfig/tree/master#quickstart).
If it is good enough for Neovim, it will be good enough for me.
On top of that, I found out later that Pyright serves as the foundation for Pylance in the venerable VS Code.

Over time, I started to customize Pyright both globally and on a per-project basis.
In particular, I was looking for stricter type checking in Python.
I really enjoyed the development experience in Scala, where I had observed that fewer iterations were needed to go from the first draft to a correct program.
I attributed the productivity gain to functional programming features such as immutability and type inference.
I wanted to emulate this development experience in Python by setting up guardrails in the form of linters and type checkers.
This is when I discovered `basedpyright`.
I quickly adopted their [stricter defaults](https://docs.basedpyright.com/latest/benefits-over-pyright/better-defaults/) so that I would not have to set up my own elaborate [`pyrightconfig.json`](https://microsoft.github.io/pyright/#/configuration).

So far, `basedpyright` has served me well.
And there is no urgency to switch to another language server.
But sooner or later, as the Python programming language evolves and new libraries and frameworks enter the ecosystem, the time will come to adopt a new Python language server.
The author of `basedpyright` even gives his own [recommendations](https://detachhead.codeberg.page/workproperly/blog/2026/11/24/the-state-of-python-type-checking-and-the-future-of-basedpyright/#there-are-better-alternatives-now).
Before I give my own verdict, I tried to come up with my own selection criteria:

*   Open source.
    I have not really managed to set foot in the open-source contributor world.
    However, I am fascinated by type theory, and I would love to gain practical experience by contributing to a real-world type checker.
    This said, I am not interested in feeding an AI tool with my code.
    The author of `basedpyright` puts it well in [another blog post](https://detachhead.codeberg.page/workproperly/blog/2026/07/21/i-dont-like-ai/#fnref:chatgpt):
    The idea of a rate limit in my IDE is unacceptable.
*   Type checker and language server all-in-one.
    Consistent feedback from the IDE as well as pre-commit hooks and the CI is unbeatable.
*   Fast-ish.
    The trend seems to be headed towards implementations in Rust or other system programming languages.
    I have had colleagues who obsess quite a bit about the responsiveness of their tools.
    I am more indifferent but I do admire the craftsmanship of engineers like [Andrew Gallant](https://burntsushi.net/).
    Following my motivation for open source, I am curious to learn more about how to make things fast.

There is one criterion that I left out on purpose: corporate sponsorship.
On the one hand, I have a lot of admiration for shops like Astral.
On the other hand, the incentives behind large companies like OpenAI and Meta are less clear to me, which ultimately own `ty` and `pyrefly`, respectively.
There is a careful balance:
If development is backed by large organizations, there is a risk of financial and political incentives swaying product decisions into the wrong direction.
If it is a single volunteer, there is key-person risk in the long term, and no ETA for critical tasks if they become unavailable in the short term.
There is a goldilocks zone where idealistic and pragmatic requirements meet.
Even if the governance structure is found at the edge of the goldilocks zone, open source and the ability to fork projects favorably cushion the impact of rugpulls.
In a nutshell, corporate sponsorship is not a selection criterion for me if the open-source community around the project is healthy.

Enough said, now is the time for drumroll: [`ty`](https://docs.astral.sh/ty/)!
For the longest time, I have resisted the collective migration to Astral tools.
While I use [`uv`](https://docs.astral.sh/uv/), I stick to dependency management, and continue to use [`pyenv`](https://github.com/pyenv/pyenv) for Python version management as well as manual installation and activation of virtual environments.
While I use [`ruff`](https://docs.astral.sh/ruff/) at work, the configuration of [`pylint`](https://pylint.readthedocs.io/en/stable/) still has reference status in my eyes.
In summary, I am a believer in the Unix philosophy of [doing one thing and doing it well](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well).
However, as `basedpyright` enters maintenance mode, and `ty` reaches maturity with [their first major release this month](https://astral.sh/blog/ty-1.0), those were the staws that broke the camel's back.
It will take a few days and weeks to migrate from `poetry` to `uv`, from `pylint` to `ruff`, from `mypy` and `basedpyright` to `ty`.
I am hopeful to include my new tools by the time I publish more notes about my development set-up.
