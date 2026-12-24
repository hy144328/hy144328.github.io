+++
date = '2026-12-22T21:41:57+01:00'
title = 'Just file it'
+++

As a software engineer, I notice every once in a while how obtuse I am about the benefits of a finely tuned development environment.
When I am not writing code inside Neovim, I type Git commands into the terminal, call Make recipes, and navigate around the file system using two-letter acronyms like `cd` and `ls`.
Replace Neovim with Vi or Emacs, and Git with CVS or Subversion, and this is probably how Ken Thompson, Dennis Ritchie and Brian Kernighan developed software some fifty years ago.

I blame it on my academic roots.
Firstly, science is inductive by nature.
You strive for a simple set of rules to explain a wide range of phenomena.
This reductionism has led me to embrace the Unix philosophy of picking tools that [do one thing and do it well](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well).
Secondly, science focuses on innovation and discovery.
You blaze a trail, and leave the construction of roads and bridges to others.
In software and engineering, industry's demand for reliability has led to a convergence of development and operations.
This is evident from the proliferation of interdisciplinary roles and profiles in industry such as DevOps, SRE, and cybersecurity.
Thirdly, scientists are simply messy people.
Day in, day out, you wander along the frontier of your knowledge, and run into one dead end after another.
Human beings only have so much discipline so they cut corners elsewhere.
With a sense of pride, these pioneers eventually survive in the intellectual wilderness with nothing but the equivalent of a Swiss army knive.
This is not to say that there are not professionally run laboratories like CERN.
But when I think back to my high-performance computing days, I regularly logged into a promiscuous number of servers via SSH.
And when you end up spending one night after another debugging a flow solver on a stranger's computer, you develop a thick skin to the friction of imperfect development environments.

Today, I was reminded once more how old-fashioned my set-up is.
At work, we maintain data pipelines in a repository consisting of multiple Python projects.
The pipelines have to build and run in various environments: locally in people's IDEs and during CI, on Docker and Kubernetes, and inside Airflow, Spark and Jupyter notebooks.
Last year, I started to collect glue commands in a [Makefile](https://www.gnu.org/software/make/).
I think that they have served us well with all due modesty.
Yesterday evening, the base image of our managed Airflow cluster was updated.
There was a breaking change in an indirect dependency affecting DAG processing.
The pipelines silently failed although no change had been deployed.
This type of failure fell outside the scope of my set-up.
However, when I started to draft the necessary changes to the plumbing, I have finally noticed how obsolete Makefiles are:
`.PHONY` targets whenever the outcome is not an artifact; `sh` as default shell; no `pipefail` by default; `$` for Makefile variables and `$$` for shell variables; no `.env` file import; and so on.

As a build tool, I had already lost faith in Makefiles.
Most recently, when I was looking for multi-language mono-repository frameworks like [Bazel](https://bazel.build/), the shortcomings were evident in terms of scalability and flexibility.
For mono-language projects, modern languages come with their own package managers, e.g. [`poetry`](https://python-poetry.org/) or [`uv`](https://docs.astral.sh/uv/) for Python, [`cargo`](https://doc.rust-lang.org/cargo/index.html) for Rust and [`sbt`](https://www.scala-sbt.org/) for Scala.
I still find Makefiles useful for less modern programming languages and documentation, e.g. LaTeX.
But for daily glue work, I am now looking for something different.

Other than build tools, Makefiles are experiencing competition in the category of task runners, too.
There is [`just`](https://just.systems/man/en/) with a syntax inspired by Makefiles.
There is [`task`](https://taskfile.dev/) with YAML syntax.
There is [`mise`](https://mise.jdx.dev/) with TOML syntax although it is closer to a full-fletched multi-package manager.
Hence, let me compare `just` and `task` in a few categories:

*   Syntax.
    `just` syntax is close to the OG; `task` uses [YAML](https://noyaml.com/). Enough said.
*   Implementation.
    `just` is implemented in Rust; `task` in Go. Both are great languages.
*   Environment variables.
    Both support environment variables and `.env` files -- thank you!
*   Command-line arguments.
    Both support command-line arguments.
    Arguably, from what I hear and from what I [read](https://just.systems/man/en/recipe-parameters.html), `just` really knocks this one out of the park.
*   Script execution.
    `just` offers [shebang recipes](https://just.systems/man/en/shebang-recipes.html) and [script recipes](https://just.systems/man/en/script-recipes.html).
    I am not sure if it is best practice to dump whole scripts into the task runner file.
*   Dependency resolution and concurrency.
    Both allow tasks to form a directed acyclical graph.
    `task` runs dependencies concurrently by default; `just` runs sequentially.
    Intuitively, I prefer the `task` model, and find it natural to control concurrency during runtime by limiting the worker pool.
*   Incremental build.
    `task` is able to use either checksums or timestamps to [skip execution](https://taskfile.dev/docs/guide/up-to-date).
    It is even able continuously [watch and re-run tasks](https://taskfile.dev/docs/guide/watch).
    `just` explicitly states that it does not aim to be a [build tool](https://just.systems/man/en/introduction.html).

On paper, it is basically a tie.
My gut tells me to go with `just` for now.
I like the more narrow scope, and the Makefile-like syntax. (no YAML!)
Unfortunately, `just` has no mechanism to cache executions.
This means that I have to put extra effort into idempotent tasks.
But `just` and Makefiles are not mutually exclusive, either.
I am looking forward to exploring this set-up for LaTeX and Typst projects.
