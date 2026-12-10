# nsi-aura

## Introduction
NSI-AuRA, the Network Service Interface (NSI) ultimate Requester Agent (uRA) for the Advanced
North Atlantic (ANA) consortium (https://www.anaeng.global). This is part of a project called
ANA-GRAM, the ANA Global Resource Aggregation Method, to federate the ANA trans-Atlantic links 
via network automation. 


## Getting started

Clone the GitHub repository:

```shell
git clone https://github.com/workfloworchestrator/nsi-aura.git
```

Create a Python virtual environment, like `venv`, and install the dependencies:

```shell
python -m venv venv
. venv/bin/activate
pip install .
```

And run nsi-aura:

```shell
PYTHONPATH=. python aura
```

## Development

Editable install with development tools:

```shell
pip install '.[dev]'
```

### Create statemachine image(s)

Besides the Python packages from `dev`, also Graphviz needs to be installed and available
in your `PATH`. Depending on the platform being used for development, use something like the following
to install Graphviz:

```shell
brew install graphviz
```

or

```shell
apt install graphviz
```

And then (re)generate the image(s) in the `images` folder:

```shell
python aura/fsm.py
```

## Versioning

The release git tag is the only place a version is written by hand. `pyproject.toml` declares
`dynamic = ["version"]` and setuptools-scm derives it: a tag builds `0.3.2`, any other commit builds
the next patch as a dev release with its commit, `0.3.3.dev3+g1a2b3c4`. AuRA logs that version at
startup and exposes it via `importlib.metadata.version("nsi-aura")`.

The container build has no `.git`, so `.github/workflows/build-push-container.yml` checks out with
`fetch-depth: 0`, resolves the version on the runner, and passes it as `--build-arg VERSION=...`,
which the `Dockerfile` hands to setuptools-scm as `SETUPTOOLS_SCM_PRETEND_VERSION_FOR_NSI_AURA`. A
build without that argument fails rather than producing a mislabelled image:

```shell
docker build --build-arg VERSION="$(uvx --from setuptools-scm python -m setuptools_scm)" -t nsi-aura .
```

## Authors
Arno Bakker (SURF)  
Hans Trompert (SURF)

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions made with AI tools are welcome, but a human
must review, test and stand behind them.

## License
Apache-2.0

<!--
## TODO

## Name
Choose a self-explaining name for your project.

## Description
Let people know what your project can do specifically. Provide context and add a link to any reference visitors might be unfamiliar with. A list of Features or a Background subsection can also be added here. If there are alternatives to your project, this is a good place to list differentiating factors.

## Badges
On some READMEs, you may see small images that convey metadata, such as whether or not all the tests are passing for the project. You can use Shields to add some to your README. Many services also have instructions for adding a badge.

## Visuals
Depending on what you are making, it can be a good idea to include screenshots or even a video (you'll frequently see GIFs rather than actual videos). Tools like ttygif can help, but check out Asciinema for a more sophisticated method.

## Installation
Within a particular ecosystem, there may be a common way of installing things, such as using Yarn, NuGet, or Homebrew. However, consider the possibility that whoever is reading your README is a novice and would like more guidance. Listing specific steps helps remove ambiguity and gets people to using your project as quickly as possible. If it only runs in a specific context like a particular programming language version or operating system or has dependencies that have to be installed manually, also add a Requirements subsection.

## Usage
Use examples liberally, and show the expected output if you can. It's helpful to have inline the smallest example of usage that you can demonstrate, while providing links to more sophisticated examples if they are too long to reasonably include in the README.

## Support
Tell people where they can go to for help. It can be any combination of an issue tracker, a chat room, an email address, etc.

## Roadmap
If you have ideas for releases in the future, it is a good idea to list them in the README.

## Contributing
State if you are open to contributions and what your requirements are for accepting them.

For people who want to make changes to your project, it's helpful to have some documentation on how to get started. Perhaps there is a script that they should run or some environment variables that they need to set. Make these steps explicit. These instructions could also be useful to your future self.

You can also document commands to lint the code or run tests. These steps help to ensure high code quality and reduce the likelihood that the changes inadvertently break something. Having instructions for running tests is especially helpful if it requires external setup, such as starting a Selenium server for testing in a browser.

## Authors and acknowledgment
Show your appreciation to those who have contributed to the project.

## License
For open source projects, say how it is licensed.

## Project status
If you have run out of energy or time for your project, put a note at the top of the README saying that development has slowed down or stopped completely. Someone may choose to fork your project or volunteer to step in as a maintainer or owner, allowing your project to keep going. You can also make an explicit request for maintainers.
-->