Hadoop Streaming Emulator for Python is a command line program which emulates the behavior of Hadoop when you'd run Python scripts as a mapper and a reducer. With this emulator, you can debug your mapper and reducer in Python before you actually run them on Hadoop.
  
  
### Prerequisite
* Python 2.7.x

### Install
The emulator consists of three files:
* hdemu.py
* TextInputFormat.py
* TextOutputFormat.py

Copy these three files from [mikec964/chelmbigstock](https://github.com/mikec964/chelmbigstock)/emulator to your local directory. The three files should be in the same directory.

### How to run
From command prompt, run  
python _install_dir_\hdemu.py -input _input_data_ -output _output_dir_ -mapper _python_mapper_ -reducer _python_reducer_

ex)  
`> python ..\emulator\hdemu.py -input data -output output_dir -mapper wc_mapper.py -reducer wc_reducer.py`

**Command line parameters**  

| parameter                | required/option | description                                        |  
| ------------------------ |:---------------:| -------------------------------------------------- |  
| -input input_data_or_dir | required | Input data or directory. If a directory is specified, all files in the directory are used as input |
| -output output_dir | required | Output directory. mustn't exist. If it does, the emulator returns error |
| -mapper python_script | required | Python script for mapper |
| -reducer python_script | required | Python script for reducer |

### Known problems
* the `aggregate` reducer is not supported yet.

## Programming mapper/reducer in Python
### Mapper input
### Mapper output
### Between mapper and reducer
### reducer input
### reducer output
_**under construction**_