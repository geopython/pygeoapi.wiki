The following are step by step instructions on how to package a release.

## Building the Release Packages

### Source Code

#### Step 1
Make sure the source builds and works locally, and the docs build with no errors

#### Step 2
Make sure the source passes Travis CI, OGC CITE tests and unit tests

#### Step 3
Create a release tag against master:

- update desired branch with `x.y.z` in `pygeoapi/__init__.py`
- update changelog information in `debian/changelog`
- commit the above updates:

```bash
# in branch master
git commit -am 'update release version'
git push origin master # or branch if releasing from a branch
```

Release tags are in the format `x.y.z`

If releasing from master:

```bash
git tag -a x.y.z -m 'tagging x.y.z'
git push --tags
```

If releasing from a branch:
```bash
git checkout x.y
git tag -a x.y.z -m 'tagging x.y.z'
git push --tags
```

Release to PyPI:

```bash
python3 setup.py sdist bdist_wheel --universal
twine upload dist/*
```