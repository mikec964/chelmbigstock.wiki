We're a group of professionals in the Chelmsford area learning Big Data and Hadoop. We meet weekly and work through various hands-on projects. We are a subgroup of the Chelmsford, MA [Technical Skills Share Group](https://groups.yahoo.com/neo/groups/TSSG-Chelmsford/info) (TSSG).

We meet during the TSSG general meeting every Wednesday at the Acton or Chelmsford (3rd Wends of month) Library for a status meeting.  We have working meetings every Friday, 1:00 PM - 3:00 PM, at the Acton library and Saturday, 9:30 AM—12:00 PM, at the Chelmsford library. (As of October 2014.)

We have studied Natural Language Processing and have a project and [NLP wiki](https://github.com/andygwebber/chelmnlp/wiki).

## Things We've Learned
We've worked through the IBM Big Insights [tutorial](http://pic.dhe.ibm.com/infocenter/bigins/v2r1/index.jsp?topic=%2Fcom.ibm.swg.im.infosphere.biginsights.tut.doc%2Fdoc%2Ftut_Introduction.html). We have the data files and virtual machines available.

If people want to learn about the machine learning used in the stock analysis they should go to 
The [Coursera Machine Learning Class](https://class.coursera.org/ml-004). All they need to know 
will be in the first 3 weeks of lectures.

## We're using Git.
* Git tutorial video [part 1](https://www.youtube.com/watch?v=mYjZtU1-u9Y) Git Overview, [part 2](https://www.youtube.com/watch?v=8r_IErxmoUc) GitHub, and [part 3](https://www.youtube.com/watch?v=STJBFXskfCc) Branching, Cloning, Pulling, and Merging. If you have a GitHub account, on part 2 skip forward to 11:30.
* Here's a [[Git Guide]] that I made.
* Here's a really great Git Cheat Sheet as a [PNG and source](http://zrusin.blogspot.com/2007/09/git-cheat-sheet.html), and as a [PDF](http://www.cheat-sheets.org/saved-copy/git-cheat-sheet.pdf).
* Here's the normal [[Git workflow]]
* The [Git Reference](http://gitref.org/) is an excellent resource.
* [Understanding Version Control Diffs](http://www.sitepoint.com/understanding-version-control-diffs)
* [Visualized Git practices for team: Branch, merge, rebase](http://kentnguyen.com/development/visualized-git-practices-for-team/)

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

### Installing an IDE (or editor)
Most of us (on Windows) are using [Eclipse](http://eclipse.org/). This runs on all OS. Here are some instructions on configuring [Eclipse for Python](http://www.cs.rit.edu/~vcss242/Docs/SystemSetupInstructions2012.html).

Mike (On Mac OS) is using [Sublime Text](http://www.sublimetext.com/). This also runs on all OS. Here are some instructions on configuring [[Sublime Text for Python]].

### We're starting unit tests.
  * [Dive Into Python 3](http://www.diveintopython3.net/unit-testing.html)
  * [Tests and Python structure](http://stackoverflow.com/questions/5197333/tests-and-python-package-structure)
  * [Test cases and assertions](http://docs.python.org/2/library/unittest.html#test-cases)
  * [[Test framework code]]
  * [[Report test coverage]]
  * [[Testing printed output in Python 2 and Python 3]]
  * Nose extends Unittest to make testing easier. [Nose Introduction](http://pythontesting.net/framework/nose/nose-introduction/) is a starter guide.

## We're studying Hadoop
We're looking at several frameworks for this: http://blog.cloudera.com/blog/2013/01/a-guide-to-python-frameworks-for-hadoop/

### Hadoop Hands-on Workshop
I attended a terrific workshop by Arun Buduri called [Full-day Hadoop MapReduce Hands-On](http://www.meetup.com/FREE-Big-Data-Hands-On-Workshops/events/207393112/). These notes are from there.

  * [Hadoop Workshops](https://docs.google.com/document/d/1WPNcY6aY_DcAQZth5XnT4nVgIOdCV2DiXkaBkD6SYhQ/) -- The main laptop setup instructions
  * [Hadoop Workshop Notes](https://docs.google.com/document/d/1kmCAydV8RH-Cq2RW9cOOK2vaZDX32sUtLVdfEu2Zo8w/edit?usp=sharing)

For Mac users, it's not so bad. But Windows users have to first install Ubuntu. You can make your laptop dual boot, or you can [create an Ubuntu bootable flash drive](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-windows).

  * [How to boot Ubuntu from a flash drive](http://www.ubuntu.com/download/desktop/install-ubuntu-desktop)


## Other
  * Here's a set of [keyboard shortcuts for Bash](http://www.howtogeek.com/howto/ubuntu/keyboard-shortcuts-for-bash-command-shell-for-ubuntu-debian-suse-redhat-linux-etc/)
  * [[Bash shell shortcuts]]