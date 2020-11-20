# Code development workflow

Code workflow is the sequential steps and procedures that are implemented by the pygeoapi project for code development, testing and implementation. This is a more structured sequential description comparing with contribution guidelines.

pygeoapi contributions guidelines and instruction on how to submit tickets are found on this page [CONTRIBUTING.md](https://github.com/geopython/pygeoapi/blob/master/CONTRIBUTING.md).

Check it to understand development workflow. 

## 1. Forking

Developers work on their own (project) forks, this is a personal sandbox where code is developed and implemented by its author. With time, code on main project and fork will start to divert, since code from other branches and forks gets merged into the project. It is rather important for code from the project to be constantly synced into the fork and working branch

Check the github tutorial on how fork and sync: [fork-a-repo](https://help.github.com/en/github/getting-started-with-github/fork-a-repo)

```
pygeoapi-master ---FORK---> pygeoapi-user001-master     
```

## 2. Issues and branches

Github issues should be related to bugs, new feature requests, blue sky research etc. For bug reporting please follow the guideline [what to put in your bug report](https://github.com/geopython/pygeoapi/blob/master/CONTRIBUTING.md#what-to-put-in-your-bug-report)

code development should be oriented in such a way that it solves (or deals with) one issue only. Issues tend to be associated with branches, and code commits go into that specific branch. This also facilitates the Pull Request reviewing process.

```
pygeoapi-master ---FORK---> pygeoapi-user001-master 
                                                \----------- pygeoapi-user001-issue4456
```

**Don't forget to sync/merge** the main pygeoapi-master into your fork's master and merge (or rebase) master into branch [version-control-branching](https://github.com/geopython/pygeoapi/blob/master/CONTRIBUTING.md#version-control-branching). This requires that you first [configure a remote for a fork](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/configuring-a-remote-for-a-fork), indicating the upstream location of the main code:

```
git remote add upstream https://github.com/geopython/pygeoapi.git
```

## 3. Code development

A good programmer is the one that writes clear and easy to understand code based on well established guidelines, not the one that writes smart code. 

### 3.1 PEP8 

pygeoapi follows the [PEP 8 — the Style Guide for Python Code](https://pep8.org) and [Python naming conventions](https://gist.github.com/etigui/7600441926e73c3385057718c2fdef8e), in a nutshell:

* `snake_case` for variables 
* lower case for `modules` and `packages`
* upper case for `CONSTANTS`
* `UpperCaseCamel` for classes
* CAPITALS for constants  
* Methods can also be protected with `_` or private `__`
* Variable name collision is avoid by adding an extra `_` e.g Use `csv_ instead of `csv`
* English words only, with proper description of functionality and/or content.

### 3.2 Understandable code

PEP8 style convention helps on readability, but code should **also** be understandable. This can be achieved by simple English variables, good comments, and consistency.    

[Hoe to write code that everyone can read](https://medium.com/python-in-plain-english/how-to-write-code-that-everyone-can-read-f00027db77b1)


![code quality](https://imgs.xkcd.com/comics/code_quality.png)

Source: [https://xkcd.com/1513/](https://xkcd.com/1513/) and [Geo-python](https://geo-python.github.io/site/master/notebooks/L3/gcp-3-pep8.html)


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






  







