Overview:
The Continuum Analytics – Anaconda python distribution installs with Python 2.7 as a default. It includes tools to build Pyton 3.3 and Python 3.4 environments.   Once these are built, then they can be 'activated' or 'deactivated'. When 'deactivated',  your system reverts to the default Python 2.7.

The following is intended to help our group use Python 2.7, 3.3, and 3.4, as provided by Continuum Analytics.

I first installed Anaconda on my MS Windows system, selecting  c:/langs directory for the install location.

The following info on how to create a Python 3.3 environment can be found on the Anaconda site:

-- -- -- -- -- -- -- ---- -- -- ---- -- -- ---- -- -- ---- -- -- --

$ conda create -n py33 python=3.3 anaconda

Here python=3.3 and anaconda are package specifications, and it is the job of the SAT solver inside conda to find a consistent set of packages which satisfies these requirements. As the root environment uses Python 2, we had to specify the major version explicitly.

After adding the binary directory of the newly created environment to the PATH environment variable, which may be done using

$ source activate py33
-- -- -- ---- -- -- ---- -- -- ---- -- -- ---- -- -- ---- -- -- -- -- -- -- --
This will create a Python 3.3 environment in  
$ c:/langs/anaconda/envs/py33 
If you didn't install Anaconda to c:/langs, then substitute your base directory into this expression.
(Note that '$' indicates that you are at a command prompt.)

The following expression will create a Python 3.4 (k for latest) environment:
$ conda create -n py3k python=3 anaconda
which will create the following environment on your machine:
$ c:\langs\Anaconda\envs\py3k
The following batch file will activate the Python 3.4 environment on your machine:
$ c:\langs\Anaconda\Scripts>activate py3k  
The following batch file will restore the default Python 2.7 environment on your machine:
$ c:\langs\Anaconda\Scripts>deactivate 
The following batch file will activate the Python 3.3 environment on your machine:
$ c:\langs\Anaconda\Scripts>activate py33  
Use the 'deactivate' script to restore the default Python 2.7 environment on your machine:
$ c:\langs\Anaconda\Scripts>deactivate
Use the 'python -V' to check the version of Python current in your environment.

Anaconda Spider only supports Python 2.7 ...  as far as I know.  iPython does supports other Python versions.
The above steps will allow you to select the version of Python to use at the command line or for iPython notebook.

Norm Heckman  04-24-2014