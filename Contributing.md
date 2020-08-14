# How to get in touch

If you are a member of the [CodeHub Bristol meet-up](https://www.meetup.com/CodeHub-Bristol/) Slack workspace, please drop in on the `#nutmeg` channel for a chat. We want to widen participation and there will be a _lot_ to do, so there is a very good chance you can find something that meets your interests and learning goals.

# Building and testing

## Pre-requisites

* .NET Cor* e v???+
* Python 3.???+
* SQLite 3.???+

## Locally

Currently, the builds yield only Python and .NET Core programmes. Builds for self-contained binaries are TBD.

To run tests on compile-time tools, ???

To run tests on the NutmegRunner, ???

## Pipeline

TBD

# Locations

Work in progress for language principles and design is in the [Pinboard](https://github.com/Spicery/Nutmeg/projects/1). This material will be fleshed out in this wiki as the language is implemented.

The Nutmeg run-time source code is written in C#, located in [NutmegRunner](https://github.com/Spicery/Nutmeg/tree/integration/NutmegRunner).

Tests are structured as follows ...

The rest of the toolchain is written in Python, located in the [repo root](https://github.com/Spicery/Nutmeg/tree/integration).

Tests are structured as follows ...

# Development workflow

Based on the notes in the [Pinboard](https://github.com/Spicery/Nutmeg/projects/1), stories are prepared as [issues](https://github.com/Spicery/Nutmeg/issues). They are tracked in the [Kanban](https://github.com/Spicery/Nutmeg/projects/2). A story should not be developed until the issue meets the [Definition of Ready](Definition of Ready).

To implement a story, create a feature branch off `integration` for each story. Once the work meets the [Definition of Done](Definition of Done), rebase the feature branch from `integration` and create a pull request to merge it.

Branch naming convention for stories: `v{version}/{issueNumber}_{descriptiveTitle}`, where the version number is the version we are working towards.



