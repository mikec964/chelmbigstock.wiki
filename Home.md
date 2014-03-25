We're a group of professionals in the Chelmsford area learning Big Data and Hadoop. We meet weekly and work through various hands-on projects.

We're meeting every Monday and Saturday, 9:30 AM—12:00 PM, at the Chelmsford library. (As of Feb, 2014.)

## Agenda for Monday Feb 17
Make sure everyone has the pre-requisites:
* Python with numpy, scipy, matplotlib, sklearn
* Git and a clone of our project

And... 

## Things We've Learned
We've worked through the IBM Big Insights [tutorial](http://pic.dhe.ibm.com/infocenter/bigins/v2r1/index.jsp?topic=%2Fcom.ibm.swg.im.infosphere.biginsights.tut.doc%2Fdoc%2Ftut_Introduction.html). We have the data files and virtual machines available.

We're using Git.
* Git tutorial video [part 1](https://www.youtube.com/watch?v=mYjZtU1-u9Y) Git Overview, [part 2](https://www.youtube.com/watch?v=8r_IErxmoUc) GitHub, and [part 3](https://www.youtube.com/watch?v=STJBFXskfCc) Branching, Cloning, Pulling, and Merging. If you have a GitHub account, on part 2 skip forward to 11:30.
* Here's a [[Git cheat sheet|git-cheat-sheet]]
* Here's the normal [[Git workflow]]

We're using Python.
* Here's a [[Python style guide|python-style-guide]]
* The key libraries are numpy, and [sci-kit](http://scikit-learn.org/stable/install.html).
* Packaging tutorial from [Dive Into Python 3](http://www.diveintopython3.net/packaging.html) and [Python.org](http://docs.python.org/2/distutils/setupscript.html#additional-meta-data). Avazea has another, very helpful [packaging tutorial](http://www.azavea.com/blogs/labs/2014/02/python-cicero-a-python-packaging-tutorial/). 
  * Here's a list of [classifiers](https://pypi.python.org/pypi?:action=list_classifiers)
  * The README should be in [reStructuredText](http://sphinx-doc.org/rest.html) for Pypi, and can be reStructuredText or [MarkDown](http://daringfireball.net/projects/markdown/syntax) for GitHub. We'll start using reStructuredText.  **Note: The wiki has been formatted in MarkDown to date, but we'll probably switch to ReStructuredText.**
  * Licensing instructions from [GNU](http://www.gnu.org/licenses/license-recommendations.html). We picked [GPL](http://www.gnu.org/licenses/gpl.html).
* We're starting unit tests.
  * [Dive Into Python 3](http://www.diveintopython3.net/unit-testing.html)
  * [Tests and Python structure](http://stackoverflow.com/questions/5197333/tests-and-python-package-structure)
  * [Test cases and assertions](http://docs.python.org/2/library/unittest.html#test-cases)

For Python 2.7 it is best to install [Anaconda](http://docs.continuum.io/anaconda/).

For Python 3.3 it is best to install [Miniconda](http://continuum.io/blog/anaconda-python-3)

To make Python run on Eclipse it is recommended to follow the instructions [here]
(http://www.cs.rit.edu/~vcss242/Docs/SystemSetupInstructions2012.html)

## Things we have done since last meeting
* Andy: I have edited the learningData.py class to add an append function so we can create multiple objects from one stock. I have introduced cross validation data along with training data and written a loop to find the value of alpha to optimize overfitting (Trade off between overfitting and bias) I will explain more on this in next meeting.
* Mike: I've packaged the software and added the GPL license. I think (hope) this is the last time all the files will get moved around.
* Mike: I've added a unit test.

## Downloadable version of free eBook for NLP
http://www.cs.vassar.edu/~cs366/NLTK-book-2009.pdf
