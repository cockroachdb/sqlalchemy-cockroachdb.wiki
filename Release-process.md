1. To release this package, you must have "maintainer" access to [the `cockroachdb` package on PyPI](https://pypi.org/project/cockroachdb/).
1. Submit a PR that bumps the version number in `setup.py` and adds release notes in `CHANGES.md`
1. In a local clone of the repo, check out the merge commit for that PR. 
1. Run `./bootstrap.sh` to make sure you have the necessary tools installed. (note that this installs into `~/envs/cockroachdb-python`)
1. Activate the virtual environment with `source ~/envs/cockroachdb-python/bin/activate`
1. Run `python setup.py sdist`
1. Test the release in a temporary virtualenv: `virtualenv /tmp/testenv; /tmp/testenv/bin/pip install dist/cockroachdb-$VERSION.tar.gz` (TODO: exercise the package installation in CI so this manual step isn't necessary)
1. Run `twine upload dist/cockroachdb-$VERSION.tar.gz`. This will prompt for your pypi.org password (unless you have added it to a `.pypirc` file)

