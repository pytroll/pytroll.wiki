Add package to conda-forge
==========================

Some users prefer to use conda as their primary python environment and package manager. The easiest way for the PyTroll group to get packages to users is either via a custom channel (see conda documenation) or getting it added to the `conda-forge` channel. Conda forge (https://conda-forge.github.io/) is a community led collection of conda recipes and build infrastructure. Most importantly they have a large audience and the packages are served by them. If your package is not on conda-forge yet you can follow their contribution documentation here: https://conda-forge.github.io/#contribute. If it is already included (like pyresample) then there are a few common instructions for updating the package version.

Updating a conda-forge package
------------------------------

These instructions assume you already have conda installed on your system.

1. Fork the `conda-forge/X-feedstock` repository on github.
2. Clone **your** fork:

        git clone <git url>
        cd pyresample-feedstock

3. Add the conda-forge as an upstream remote:

        git remote add upstream <git url for conda-forge repository>

4. Pull and merge any new conda-forge changes:

        git fetch upstream
        git rebase upstream/master

5. Install `conda-smithy` if not already installed and update it:

        conda install -c conda-forge conda-smithy
        conda update -c conda-smithy conda-smithy

6. Run `conda smithy rerender`. This rebuilds any scripts/configs that conda-forge's build system uses.
7. Commit changes based on smithy output
8. Download new pytroll package tarball from github `wget https://github.com/pytroll/X/archive/v1.2.8.tar.gz`
9. Get the 256 bit shasum (on mac, `shasum -a 256 v1.2.8.tar.gz`)
10. Update `recipes/meta.yaml` with new version number and new sha hash
11. Commit and Push to **your** github fork
12. Go to fork on github website and create PR with subject line like "Update to 1.2.8"
13. Wait for tests to pass and acceptance by conda-forge moderator