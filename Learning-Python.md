## We're using Python.
* Here's a Python tutorial for experienced programmers [Dive Into Python](http://www.diveintopython.net/toc/index.html)
* Here's another useful eBook from O'Reilly, available for free download - [Python for Data Analysis](http://it-ebooks.info/book/1041/)
* Here's an interactive tutorial with videos: [Edx MIT 6.00.1x Intro to Computer Science and Programming Using Python](https://www.edx.org/course/mitx/mitx-6-00-1x-introduction-computer-1122)
* Here's a [[Python style guide|python-style-guide]]
* [Google Python Style Guide](google-styleguide.googlecode.com/svn/trunk/pyguide.html)
* Packaging tutorial from [Dive Into Python 3](http://www.diveintopython3.net/packaging.html) and [Python.org](http://docs.python.org/2/distutils/setupscript.html#additional-meta-data). Avazea has another, very helpful [packaging tutorial](http://www.azavea.com/blogs/labs/2014/02/python-cicero-a-python-packaging-tutorial/). 
  * Here's a list of [classifiers](https://pypi.python.org/pypi?:action=list_classifiers)
  * The README should be in [reStructuredText](http://sphinx-doc.org/rest.html) for Pypi, and can be reStructuredText or [MarkDown](http://daringfireball.net/projects/markdown/syntax) for GitHub. We're using MarkDown for this wiki.
    * Here's an [RST editor](http://rst.ninjs.org)

  * Licensing instructions from [GNU](http://www.gnu.org/licenses/license-recommendations.html). We picked [GPL](http://www.gnu.org/licenses/gpl.html).
  * [Python progression path](http://stackoverflow.com/questions/2573135/python-progression-path-from-apprentice-to-guru?rq=1) - From apprentice to guru
 * [Python in the Cloud](www.pythonanywhere.com) - PythonAnywhere provides free python consoles for those learning basic python from one of the books and tutorials above needing the IDLE interface. Create an account and try it.

### Installing Python
We're trying to focus on Python 3, but in cases where libraries are not ready you'll need Python 2. You also need to install the "scipy" stack. For Mac and Windows, the easiest solution seems to be to install a version of Python that includes these:
* For Python 2.7 it is best to install [Anaconda](http://docs.continuum.io/anaconda/). You can install Python 3.3 in the Anaconda envs directory with [these instructions] (https://github.com/mikec964/chelmbigstock/wiki/Installing-environments-and-switching-between-Conda-Python-2.7,-3.3-and-3.4).
* For Python 3.3 it is best to install [Miniconda](http://continuum.io/blog/anaconda-python-3). In the case that you didn't install Python 3.3 in the Anaconda envs. 

### Python by hand
Alternatively, you can go with the standard distribution and add the modules yourself. (Mike is doing this.) When installing packages, [use pip instead of easy_install](http://stackoverflow.com/questions/3220404/why-use-pip-over-easy-install?rq=1). You should usually use `pip install -U`; the -U option forces pip to upgrade the package to the latest version if it's already installed.

First, get Python 2 and Python 3 from [Python.org](www.python.org)

http://docs.python-guide.org/en/latest/starting/install/osx/

*Warning: I'm not clear on virtualenv and Python3.*

[Install Pip, Virtualenv, and Virtualenvwrapper](http://jamie.curle.io/blog/installing-pip-virtualenv-and-virtualenvwrapper-on-os-x/):

VirtualEnv creates a sandbox for each project where you can have a unique set of libraries. Here's a [Primer on virtualenv](http://iamzed.com/2009/05/07/a-primer-on-virtualenv/). In Python 3.3, it's being replaced by [venv](https://docs.python.org/3.4/library/venv.html).

1. Install pip with `sudo easy_install pip`
2. Install virtualenv with `sudo pip -U install virtualenv`
3. Install virtualenvwrapper with `sudo pip install -U virtualenvwrapper`
  1. cd $HOME
  2. mkdir .virtualenvs
4. Add `source /usr/local/bin/virtualenvwrapper.sh` to ~/.bash_rc.
5. You might want to create a virtualenv for Hadoop and one for Pygame, for example.
  1. Check out the instructions for [virtualenvwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/)
  2. And some [usage tips with autoenv](http://www.sitepoint.com/virtual-environments-python-made-easy/)
  3. `mkvirtualenv bigdata`
  4. `lssitepackages`
  5. `mkvirtualenv pygames`
  6. `ls $WORKON_HOME`
  7. `workon bigdata`
  8. If needed, you can turn it off with `deactivate`.
  9. If needed, you can remove a virtualenv with something like `rmvirtualenv pygames`.

### Set up your bigdata env
1. Install [numpy](http://www.numpy.org/) for Python 2 with `pip install -U numpy` and on Python 3 with `pip3 install -U numpy`. I think that requires that you have a C compiler (gcc) installed.
2. Install [scipy](http://www.scipy.org/install.html) for Python 2 with `pip install -U scipy` and on python 3 with `pip install -U scipy`
3. Install [sci-kit](http://scikit-learn.org/stable/install.html) for Python 2 with `pip install -U scikit-learn` and on Python 3 with `pip3 install -U scikit-learn`.
