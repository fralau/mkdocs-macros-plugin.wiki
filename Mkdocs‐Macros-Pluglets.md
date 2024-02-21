## Introduction

### Purpose

This page contains a list of available **pluglets** for [Mkdocs-Macros](https://github.com/fralau/mkdocs-macros-plugin).

### What are pluglets?

**[A pluglet](https://mkdocs-macros-plugin.readthedocs.io/en/latest/pluglets/) is a preinstalled module for mkdocs-macros, which is installed thanks to Pythons [standard packaging process](https://packaging.python.org/tutorials/packaging-projects/).**


You can use pre-developed pluglets for MkDocs macros, or develop your own ones to:

1. Extend the variables, functions and filters offered by MkDocs-Macros, in the Markdown pages.
2. Extend the functionality of MkDocs, e.g. by providing headers, footers to each Markdown page.
3. Replace MkDocs plugins that would otherwise conflict with MkDocs-Macros (because the syntax of those plugins would conflict with that of the templating engine)



### Installation

Pluglets can generally be installed with pip, e.g. : 

* Pypi: `pip install mkdocs-macros-test`  
* Github: `pip install git+https://github.com/fralau/mkdocs-macros-test.git`

They must then be declared in the configuration file (`mkdocs.yaml`), e.g.:

```yaml
plugins:
  - search
  - macros:
      modules: ['mkdocs_test`] 
```

### How to announce a new pluglet?

Make an announcement in the [discussions of MkDocs-Macros](https://github.com/fralau/mkdocs-macros-plugin/discussions).


## List

1. **Macro-Test**: a test pluglet for mkdocs-macros. Its purpose is to serve as a template for pluglets ([Github](https://github.com/fralau/mkdocs-macros-test)).
1. **Includex**: include _anything_ from any file into your markdown documentation ([PyPI](https://pypi.org/project/mkdocs-macros-includex/), [Github](https://github.com/jannismain/mkdocs-macros-includex)).
1. **File-Include**: defines a macro to include file contents using jinja2 template ([PyPI](https://www.pypi.org/project/mkdocs-pluglet-file-include), [GitHub](https://github.com/sebinjohn/mkdocs-pluglet-file-include)).
1. **Crystals**: Mkdocstrings-Crystal is used to insert an API documentation into Markdown pages (generated from [Crystal](https://crystal-lang.org/)'s source code and doc comments) as part of any Markdown page; this project provides a macro that can be used to dynamically generate Markdown based on the introspection of Crystal's type tree.([Documentation](https://mkdocstrings.github.io/crystal/extras.html#support-for-mkdocs-macros-plugin), [Github](https://github.com/mkdocstrings/crystal)).
