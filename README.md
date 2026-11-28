## Hi there 👋

**Chief Information Officer (CIO)** at one of France's leading universities, with international professional experience
and active involvement in European higher education and research networks.

Passionate about amateur development and contributing to open-source projects—**wherever the code lives**—for the joy
of creating, improving, and giving visibility to overlooked tools. I use **both GitHub and GitLab** to collaborate,
test pipelines, and experiment with CI/CD workflows, and remain platform-agnostic.

---

## What I work on

Rather than group projects by language, here they are grouped by the problem each one addresses—several of them
share code or dependencies across languages, but the themes below are about the *subject*, not the implementation.

### Data structures & content representation

Organising and structuring data—from generic, language-level building blocks up to a specific applied domain
(multilingual content).

- [**Nested dictionaries**](https://github.com/biface/ndt) — an implementation of nested dictionaries with support
  for key hierarchies, published on [pypi.org](https://pypi.org/project/ndict-tools/) and documented on
  [Read the Docs](https://ndict-tools.readthedocs.io/).

  > This project is now entering the _maintenance phase_: I will focus primarily on correcting any errors that are identified or clarifying procedures. I may therefore release patches for previously published versions if I consider the fixes to be essential to the version.
  >
  >I will also keep up to date with Python releases; new versions will be released in the final quarter of the year.
- [**Simple advanced Data Structures**](https://github.com/skyfrigate/sds) — graphs, trees, stacks, and more, published on [pypi.org](https://pypi.org/project/pysds-tools/) and documentation on [Read the Docs](https://pysds-tools.readthedocs.io/en/stable/)
  > This project is first and foremost an exercise in relearning the fundamental algorithms of data structures. It is published for educational purposes and is not intended for use in production.
  >
  > This project also provided an opportunity to explore the generation of documentation using [`sphinx-doc`](https://www.sphinx-doc.org/en/master/) and the use of the documentation’s internationalisation features.
- [**Translation management**](https://github.com/biface/pyi18t-tools) — inspired by Babel, structuring multilingual content with support for multiple translations and plural forms, published on [pypi.org](https://pypi.org/project/pyi18t-tools/) and documentation on [Read the docs](https://pyi18t-tools.readthedocs.io/en/stable/)
- [**Clade**](https://gitlab.com/open-works/clade) — a [Django-based](https://www.djangoproject.com/) module for building and managing hierarchical data models and published on [pypi.org](https://pypi.org/project/django-clade/) and also published as a Django component on [Django Packages](https://djangopackages.org/packages/p/clade/). Its documentation is available on [Read the Docs](https://clade.readthedocs.io/en/stable/index.html)
### Formal languages & computation theory

- [**Automata**](https://github.com/biface/automata) — a study of automata, languages, and formal grammars, published
  on [pypi.org](https://pypi.org/project/fsm-tools/) and documented on [Read the Docs](https://fsm-tools.readthedocs.io/)

### Scientific computing — chromatography

For several months now, I have been exploring Rust as a potential successor to C—resuming work I stopped about
thirty years ago—applied to a specific physical/chemical domain.

- [**Oxiflow**](https://github.com/biface/oxiflow) — published on [crates.io](https://crates.io/crates/oxiflow)
- [**Chromatography**](https://github.com/biface/chromatography) — published on [crates.io](https://crates.io/crates/chrom-rs)

### Tooling & automation

Tools built to support the other projects, rather than a domain of their own.

- [**Dynamic CLI**](https://github.com/biface/dynamic-cli) is a configurable CLI library — also published on [crates.io](https://crates.io/crates/dynamic-cli). It is my very first Rust project and is intended for use in my other projects for simulation tools.
- [**Kiln**](https://gitlab.com/open-works/kiln) is a suite of tools for preparing and tracking a development project using dedicated code.

---

This repository also serves as the **reference implementation** for test automation methods and CI/CD pipelines used
across my projects. The methodology is documented in the [biface wiki](https://gitlab.com/biface/biface/-/wikis/home);
the concrete configuration files and their explanations live here.

→ Automation reference: [Français](automation/automation.fr.md) · [English](automation/automation.en.md)

---

This space is where I occasionally share **personal reflections** on software development, IT governance, and technical
experiences — always behind the comfort of a pseudonym.

<!--
**biface/biface** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->
