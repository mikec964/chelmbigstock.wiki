## We're using Python.
* Here's a Python tutorial for experienced programmers [Dive Into Python](http://www.diveintopython.net/toc/index.html)
* Here's another useful eBook from O'Reilly, available for free download - [Python for Data Analysis](http://it-ebooks.info/book/1041/)
* Here's an interactive tutorial with videos: [Edx MIT 6.00.1x Intro to Computer Science and Programming Using Python](https://www.edx.org/course/mitx/mitx-6-00-1x-introduction-computer-1122)
* Here's a [[Python style guide|python-style-guide]]
* Packaging tutorial from [Dive Into Python 3](http://www.diveintopython3.net/packaging.html) and [Python.org](http://docs.python.org/2/distutils/setupscript.html#additional-meta-data). Avazea has another, very helpful [packaging tutorial](http://www.azavea.com/blogs/labs/2014/02/python-cicero-a-python-packaging-tutorial/). 
  * Here's a list of [classifiers](https://pypi.python.org/pypi?:action=list_classifiers)
  * The README should be in [reStructuredText](http://sphinx-doc.org/rest.html) for Pypi, and can be reStructuredText or [MarkDown](http://daringfireball.net/projects/markdown/syntax) for GitHub. We'll start using reStructuredText.  **Note: The wiki has been formatted in MarkDown to date, but we'll probably switch to ReStructuredText.**
    * Here's an [RST editor](http://rst.ninjs.org)

  * Licensing instructions from [GNU](http://www.gnu.org/licenses/license-recommendations.html). We picked [GPL](http://www.gnu.org/licenses/gpl.html).
  * [Python progression path](http://stackoverflow.com/questions/2573135/python-progression-path-from-apprentice-to-guru?rq=1) - From apprentice to guru
  *  VirtualEnv creates a sandbox for each project where you can have a unique set of libraries. Here's a [Primer on virtualenv](http://iamzed.com/2009/05/07/a-primer-on-virtualenv/). In Python 3.3, it's being replaced by [venv](https://docs.python.org/3.4/library/venv.html).

### Installing Python
We're trying to focus on Python 3, but in cases where libraries are not ready you'll need Python 2. You also need to install the "scipy" stack. For Mac and Windows, the easiest solution seems to be to install a version of Python that includes these:
* For Python 2.7 it is best to install [Anaconda](http://docs.continuum.io/anaconda/). You can install Python 3.3 in the Anaconda envs directory with [these instructions] (https://github.com/mikec964/chelmbigstock/wiki/Installing-environments-and-switching-between-Conda-Python-2.7,-3.3-and-3.4).
* For Python 3.3 it is best to install [Miniconda](http://continuum.io/blog/anaconda-python-3). In the case that you didn't install Python 3.3 in the Anaconda envs. 

Alternatively, you can go with the standard distribution and add the modules yourself. (Mike is doing this.) When installing packages, [use pip instead of easy_install](http://stackoverflow.com/questions/3220404/why-use-pip-over-easy-install?rq=1). You should usually use `pip install -U`; the -U option forces pip to upgrade the package to the latest version if it's already installed.
* Get Python 2 and Python 3 from [Python.org](www.python.org)
* Install [numpy](http://www.numpy.org/) for Python 2 with `pip install -U numpy` and on Python 3 with `pip3 install -U numpy`. I think that requires that you have a C compiler (gcc) installed.
* Install [scipy](http://www.scipy.org/install.html) for Python 2 with `pip install -U scipy` and on python 3 with `pip install -U scipy`
* Install [sci-kit](http://scikit-learn.org/stable/install.html) for Python 2 with `pip install -U scikit-learn` and on Python 3 with `pip3 install -U scikit-learn`.

### Virtual Environments for Python
http://www.sitepoint.com/virtual-environments-python-made-easy