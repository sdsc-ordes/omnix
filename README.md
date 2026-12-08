<p align="center">
  <img src="./docs/assets/logo.svg" alt="project logo" width="250">
</p>

<h1 align="center">
    omnix
</h1>
<p align="center">
  Prototype to fetch, structure and browse MIND xenograft data from SLIMS.
</p>

[![Pipeline Status](https://img.shields.io/github/actions/workflow/status/sdsc-ordes/omnix/normal.yaml?label=ci)](https://github.com/sdsc-ordes/omnix/actions/workflows/normal.yaml)
[![License label](https://img.shields.io/badge/License-Apache2.0-blue.svg?)](http://www.apache.org/licenses/LICENSE-2.0.html)

## Installation

### With Nix (recommended)

Follow the [instructions](https://nix.dev/install-nix.html) to install `Nix`.

The project uses the `flakes` experimental features. It must be enabled by
adding `experimental-features = nix-command flakes` to your nix.conf (either at
`~/.config/nix/nix.conf` or `/etc/nix/nix.conf`)

The development shells defined in `tools/nix` provide all tools for development.
`Direnv` makes it convenient to automatically load the default shell with
necessary environment when entering the repository (see
[direnv documentation](https://direnv.net)). To make it available for your nix
profile, run from the repository root:

```bash
nix profile install --accept-flake-config ./tools/nix#bootstrap
```

Add the direnv's hook to your shell startup file:

```bash
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
source ~/.bashrc

# Or for zsh
echo 'eval "$(direnv hook zsh)"' >> ~/.zshrc
source ~/.zshrc
```

And finally, run from the project root ( this is only needed once):

```bash
direnv allow
```

See [Usage](#usage) for a description of the just recipes to run nix and other
commands.

### Without Nix

The python environment can be manually set up using `uv`, which locks
dependencies for reproducibility (see
[uv installation](https://docs.astral.sh/uv/getting-started/installation/)).
With `uv` installed, run:

```bash
uv sync
source .venv/bin/activate
```

Install [just](https://just.systems/man/en/packages.html) to benefit from the
commands defined in the `justfile`.

## Usage

### Add your SLIMS credentials

Copy `.example.env` to `.env` and fill in your SLIMS credentials to be able to
connect to SLIMS provided the VPN.

### omnix CLI

Whether you installed with `uv` or you're in the nix devshell (`direnv allow` /
`just develop`), run the following to build a snapshot of SLIMS Content and
serve the dashboard:

```sh
omnix snapshot     # pull SLIMS -> build the local .omnix/snapshot.db  (add --limit N to limit the number of rows fetched)
omnix serve        # browse it at http://127.0.0.1:8000
```

The web app serves entirely from the local SQLite snapshot, so browsing needs no
live SLIMS access. Building a snapshot does reach your SLIMS instance over the
network — connect to its VPN first if it requires one (the EPFL instance does).

`omnix dump` prints raw records for debugging.

You get filterable tables of Tumors, Mice and Assays, drill-down from a tumor
into its linked mice and assays, and CSV/JSON export of the filtered set. Re-run
`omnix snapshot` to refresh. To rebuild the type tables, for example after an
adaptation of the data model (see the
[data model documentation](docs/slims-data-model.md)), you can use
`omnix rebuild`. This does not need to refetch from SLIMS and thus does not
require a VPN access.

### Just commands

Just is a command runner for project-specific tasks. It simplifies running some
recipes stored in a justfile (similar to makefile). For an overview of the
available `just` recipes, run:

```bash
just
```

There are three different groups of commands:

- **general**: convenient commands to automatically setup and test and lint the
  project
- **nix**: they require a flake-enabled Nix installation
- **omnix**: they are convenience wrappers to run the omnix CLI

## Documentation

- [SLIMS data model](docs/slims-data-model.md): how SLIMS content is fetched,
  stored and linked in the snapshot.
- [Recommended next steps](docs/next-steps.md): the proposed PDX data model and
  how to standardize data entry in SLIMS.

## Development

Read first the [Contribution Guidelines](/CONTRIBUTING.md).

For technical documentation on setup and development, see the
[Development Guide](docs/development-guide.md)

## Copyright

Copyright © 2026-2028 Swiss Data Science Center (SDSC),
[www.datascience.ch](http://www.datascience.ch/). All rights reserved. The SDSC
is jointly established and legally represented by the École Polytechnique
Fédérale de Lausanne (EPFL) and the Eidgenössische Technische Hochschule Zürich
(ETH Zürich). This copyright encompasses all materials, software, documentation,
and other content created and developed by the SDSC.
