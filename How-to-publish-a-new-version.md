# Requirements

- Python 2
- Install bumpversion: ``pip install bumpversion``

# Steps

1. Create a milestone for an upcoming release
2. Assign issues and pull requests to the milestone
3. Create a commit which saves a summary of changes to HISTORY.rst
4. Make sure everything runs smoothly
5. The next step requires direct push access to master, which is currently only given to the administrator. Switch to the master branch and make sure it is up to date with the last changes of the upcoming release. Type ``bumpversion major/minor/patch`` to change the version number in files indicated in ``setup.cfg`` and create a tag. Then, ``git push --tags`` to push version change with tag to the repo. The package will be automatically uploaded to PyPi.