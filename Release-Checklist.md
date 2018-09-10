1. Review the list of [Pull Requests](https://github.com/frerich/clcache/pulls) to see whether there's anything nice ready to be included in the release.
1. Ensure that the current CI builds are all green
1. Review the `CHANGELOG.mod` file for potentially missing items.
1. Create a 'Bump version number' commit, consisting of two changes:
    1. Bump the `VERSION` constant in `clcache/__main__.py`; remember that clcache uses [semantic versioning](https://semver.org/).
    1. Replace the `## Upcoming release` marker at the top of `CHANGELOG.mod` with the new version and date, e.g. `## clcache 4.1.0 (2017-05-23)`.
1. Run `git tag vX.Y.Z` to assign a new tag to the commit.
1. Run `git push && git push --tags` to publish the commit and trigger package builds
1. Check the [AppVeyor build](https://ci.appveyor.com/project/frerich/clcache) and wait for a job to finish.
1. Download the `SHA256SUM`, `clcache-X.Y.Z.zip` and `clcache.X.Y.Z.nupkg` files.
1. Draft a [new release](https://github.com/frerich/clcache/releases/new):
    1. use `clcache vX.Y.Z` for the release name
    1. mention significant changes; at the very least, reference the `CHANGELOG.md` file for detailed list of changes
    1. Attach the `SHA256SUM`, `clcache-X.Y.Z.zip` and `clcache.X.Y.Z.nupkg` files to the release.
    1. Publish the release!
1. Publish the new version of the [clcache PyPI package](https://pypi.org/project/clcache/). [A tutorial](https://packaging.python.org/tutorials/packaging-projects/) is available for this, the rusty three-line guide is to run (in a virtual environment):
    ```
    pip install wheel twine
    python setup.py bdist_wheel sdist
    twine upload dist\*
    ````
1. Create a 'Post-release' commit, consisting of two changes:
    1. Adjust the `VERSION` constant in `clcache/__main__.py`, append `-dev` to the version number (e.g. `4.1.0-dev`).
    1. Add
    ```
    ## Upcoming release

     * Nothing yet!
    ```
    at the top of `CHANGELOG.md` file to hold future release notes.
1. Push the new 'Post-release' commit