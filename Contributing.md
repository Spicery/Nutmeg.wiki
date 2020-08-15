# How to get in touch

If you are a member of the [CodeHub Bristol meet-up](https://www.meetup.com/CodeHub-Bristol/) Slack workspace, please drop in on the `#nutmeg` channel for a chat. We want to widen participation and there will be a _lot_ to do, so there is a very good chance you can find something that meets your interests and learning goals.

# Building and testing

## Pre-requisites

* .NET Core 3.1+
* Python 3.7+, earlier versions are likely to work
* SQLite 3.19+, earlier versions are likely to work

## Locally

Currently, the builds yield only Python and .NET Core programmes. Builds for self-contained binaries are TBD but are expected.

To run tests on compile-time tools:
 - All compile tools are written in Python, with tests written in pytest
 - Inside the PyCharm IDE, use `Preferences > Tools > Python Integrated Tools` and set the unit test runner to pytest. 

To run tests on the NutmegRunner: 
 - We are using xunit as the unit test framework.
 - Currently we run the unit tests inside the Visual Studio IDE by running `Run > Run Unit Tests`. 

## Pipeline

TBD 

# Locations

Work in progress for language principles and design is in the [Pinboard](https://github.com/Spicery/Nutmeg/projects/1). This material will be fleshed out in this wiki as the language is implemented.

The Nutmeg run-time source code is written in C#, located in [NutmegRunner](https://github.com/Spicery/Nutmeg/tree/integration/NutmegRunner).

Tests are structured as follows ...

The rest of the toolchain is written in Python, located in the [repo root](https://github.com/Spicery/Nutmeg/tree/integration).

Tests are structured as follows ...

# Development workflow

Based on the notes in the [Pinboard](https://github.com/Spicery/Nutmeg/projects/1), stories are prepared as [issues](https://github.com/Spicery/Nutmeg/issues). They are tracked in the [Kanban](https://github.com/Spicery/Nutmeg/projects/2). Work on a story can start when it meets the [Definition of Ready](Definition-of-Ready).

To implement a story, create a feature branch off `integration` for each story. Once the work meets the [Definition of Done](Definition-of-Done), rebase the feature branch from `integration` and create a pull request to merge it.

Branch naming convention for stories: `v{version}/{issueNumber}_{descriptiveTitle}`, where the version number is the version we are working towards.



