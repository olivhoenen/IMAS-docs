# IMAS documentation hub

**IMAS**, the Integrated Modelling & Analysis Suite, is the physics software that supports ITER
operations and research: it is used to prepare plasma scenarios and control strategies, and to
analyse each discharge. It is built on a **machine-independent data model** that describes
simulation and experimental data in the same way, so that codes, tools and data can be shared
across devices. IMAS is open source and already used outside ITER, for example in production
at the WEST tokamak and as a data standard supporting existing tokamaks data mapping activities
and code benchmarking efforts.

This site is the entry point: it explains the main ideas, shows short working examples, and
points you to the full documentation of each IMAS component. Pick the path that matches what you
want to do.

::::{grid} 1 2 2 2
:gutter: 3

:::{grid-item-card} New to IMAS?
:link: background/what-is-imas
:link-type: doc

Learn how IMAS is organised: a common data model (the Data Dictionary and its IDSs), generic
tools to access and use the data, and the applications built on them.
:::

:::{grid-item-card} Adapt your code to IMAS
:link: user-stories/adapting-a-code
:link-type: doc

You have a working code and want it to read and write IMAS data. Start here.
:::

:::{grid-item-card} Hands-on tutorials
:link: tutorials/index
:link-type: doc

Jupyter notebooks you can run in your browser on Google Colab.
:::

:::{grid-item-card} IMAS software
:link: software/index
:link-type: doc

Catalogue of IMAS components, with links to their documentation and repositories.
:::
::::

Everything here uses public packages from PyPI and open data, so you can follow along from
your own laptop.

```{admonition} Missing your use case?
:class: tip
This hub is built around **user stories**. Tell us what you are trying to do by
[opening a user story](https://github.com/olivhoenen/IMAS-docs/issues/new?template=user_story.yml),
or [contribute a page](contributing.md).
```

```{toctree}
:hidden:
:maxdepth: 2

background/index
user-stories/index
tutorials/index
software/index
contributing
```
