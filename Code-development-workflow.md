# Code development workflow

Code workflow is the sequential steps and procedures that are implemented by the pygeoapi project for code development, testing and implementation. This is a more structured sequential description comparing with contribution guidelines.

pygeoapi contributions guidelines are found on this page [CONTRIBUTING.md](https://github.com/geopython/pygeoapi/blob/master/CONTRIBUTING.md).

Check it to understand development workflow. 

## 1. Forking

Developers work on their own (project) forks, this is a personal sandbox where code is developed and implemented by its author. With time, code on main project and fork will start to divert, since code from other branches and forks gets merged into the project. It is rather important for code from the project to be constantly synced into the fork and working branch

Check the github tutorial on how fork and sync: [fork-a-repo](https://help.github.com/en/github/getting-started-with-github/fork-a-repo)

```
pygeoapi-master ---FORK---> pygeoapi-user001-master     
```

## 2. Issues and branches

Github issues can be related to bugs, new feature requests, blue sky research etc. For bug reporting please follow the [what to put in your bug report](https://github.com/geopython/pygeoapi/blob/master/CONTRIBUTING.md#what-to-put-in-your-bug-report)

code development should be oriented in such a way that it solves (or deals with) one issue only. Issues tend to be associated with branches, and code commits go into that specific branch. 

```
pygeoapi-master ---FORK---> pygeoapi-user001-master 
                                                \----------- pygeoapi-user001-issue4456
```

**Don't forget to sync/merge** the main pygeoapi-master into your fork's master and merge (or rebase) master into branch [version-control-branching](https://github.com/geopython/pygeoapi/blob/master/CONTRIBUTING.md#version-control-branching). This requires that you first [configure a remote for a fork](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/configuring-a-remote-for-a-fork), indicating that git should use the pygeoapi repository:

```
git remote add upstream https://github.com/geopython/pygeoapi.git
```

## 3. Code formatting 

pygeoapi follows the [PEP8 style guide](https://www.python.org/dev/peps/pep-0008/), with:
*  `snake_case` for variables 
*  lower case for `modules` and `packages`
*  upper case for `CONSTANTS`
*  `UpperCaseCamel` for classes 
*  Methods can also be protected with `_` or private `__`

For complete code formatting indications please check [here](https://gist.github.com/etigui/7600441926e73c3385057718c2fdef8e)

pygeoapi uses [Flake8](https://flake8.pycqa.org/en/latest/) as style guide enforcement tool

## 4. code/functionality testing 

pygeoapi project implements test driven development see:([advantages-of-test-driven-development](https://apiumhub.com/tech-blog-barcelona/advantages-of-test-driven-development/))   

pygeoapi has 3 levels of code/functionality: local and remote

### 4.1 code testing - local

pygeopapi uses pytest for unit testing based on the [pygeoapi testing documentation](https://docs.pygeoapi.io/en/latest/development.html#testing)

Tests are on folder `/tests` and each python module (`*.py`) bundles several tests based on global functionality or system, root folder contains the `pytest.ini` that env variables. 

After code develop, unit test **SHOULD** be implemented (a bit ok common sense...is also good). New code should have new unit tests and pytest should be run locally to determine that things are OK, for example: 

```python
python -m pytest tests/test_api.py
```


This is the first step to determine if developed code can properly integrate pygeoapi and it doesn't affect pre-existing code and functionality






  







