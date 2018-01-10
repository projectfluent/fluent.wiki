# Roadmap

<details>

<summary>2017</summary>

## 2017 Q1

### Main goals
* Establish Fluent as a separate project

### Objectives
* Update the FTL syntax
* Create a project hub (www, github, wiki)
* Release a standalone fluent.js implementation
* Publish parsers in JS and Python for tools' use
* Reach out to a small number of industry experts
* Reach out to a small number of framework authors
* Publish an updated version of l20n.js which uses fluent.js
* Publish an early version of the Rust implementation


## 2017 Q2

### Main goals
* Improve localizers' experience
* Design the HTML integration

### Objectives
* Design UI for localization authoring tools (e.g. Pontoon)
* Improve the syntax guide and create more demo-able examples
* Add a layer on top of fluent.js which handles language negotiation and resource fallback
* Integrate with DOM via MutationObservers
* Implement [DOM overlays](https://github.com/l20n/spec/blob/master/dom-overlays.markdown)
* Integrate with React
* Reach out to more external parties

## 2017 Q3

### Main goals
* Improve the syntax for edge cases
* Integrate Fluent into Gecko

## 2017 Q4

### Main goals
* Simplify Syntax.
* Release beta versions of Rust for JS and Rust

</details>

## 2018 Q1

  - Fluent Syntax
    - Release 0.5 in January (the last major version before the stable 1.0)
    - Improve the guide chapters about Functions
  - Deprecate and archive L20n repos
    - Release l20n.js 6.0 which uses `fluent` 0.6.
  - fluent (JS)
    - Fix the autogeneration of Fluent docs
    - Add test coverage
    - Dynamic references to messages
    - Experiment with parser combinators
    - Release `fluent` 0.6 which supports both Syntax 0.4 and 0.5.
  - fluent-dom
    - Document DOM overlays
  - fluent-react
    - Write a tutorial for fluent-react
    - Fix follow-ups to DOM overlays
    - Allow async generateMessages
  - fluent (Rust)
    - Share test fixtures for parser with fluent.js and python-fluent
    - Release fluent-rs 0.2 which supports Fluent Syntax 0.5

## 2018 Q2

  - Fluent Syntax
    - Release 0.7 (skip 0.6) if needed with improvements addressing feedback from developers and localizers using Fluent in Firefox.
    - Semantic comments
    - Release 1.0 by the end of June.
  - fluent (JS)
    - Linter
    - Pseudolocales
    - Error handling
  - fluent (Rust)
    - Error handling

## 2018 Q3

  - Fluent Syntax
    - List data type and list formatting
    - Flattened nested variants