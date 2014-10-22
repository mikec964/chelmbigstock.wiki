# Under construction

This Wiki explains how to create a PyDev project on Eclipse to use [our emulator](https://github.com/mikec964/chelmbigstock/wiki/Hadoop-Streaming-Emulator-for-Python).  
  
## Prerequisite  
* Eclipse is already installed  
* PyDev is already installed on Eclipse and configured properly.  
* You have the emulator on your machine.  
  
## Steps to create a PyDev project for the emulator  
First, we create an Eclipse workspace for PyDev, then create a MapReduce project in it.  
Hint:  
_If you already have a workspace for PyDev and want to reuse it, skip 'Create a workspace' and go to 'Create a project'._  
  
## Create a workspace
1. Start Eclipse and create a new workspace for your MapReduce project.  
When you start Eclipse, the Workspace Launcher dialog box appears. Enter a name for your new workspace.  
2. Configure the workspace  
 1. From the top menu, select `<Window><Preferences>`. The Preferences dialog box appears.  
 2. From the list box on the left, select `<PyDev><Interpreters><Python Interpreter>`  
 3. Click the `New...` button. The Select interpreter dialog box appears.  
 4. Click the `Browse...` button. Select the python.exe you want to use. The Selection needed dialog box appears. Just click `OK`.  
 5. Click `OK` on the Preferences dialog box.  

Hint:  
_A workspace can contain multiple projects. You can reuse the workspace for another project later so that you can skip this step. Alternatively, you can also create a new workspace every time you work on a new MapReduce project._

## Create a project
3. Create a new project  
 1. From the top menu, select `<File><New><Project...>`.  
The New Project dialog box appears.  
 2. Enter `pydev` in the Wizards text box. Select `PyDev Project` from the list box. Click `Next >`.  
The PyDev Project dialog box appears.  
 3. In the Project name text box, enter whatever name you like.  
 4. Make sure the version number in the Grammer version dropdown list is correct.  
 5. If you have set up multiple Python interpreter, make sure the Interpreter dropdown list is correct.  
 6. Click `Finish` at the bottom.  
 7. If the Open Associated Perspective message box appears, just click `Yes`.  
The dialog box disappears and the project name you entered appears in the PyDev Package Explorer pane on the left side.  
4. Import the emulator source to the project  
 1. Right click the project name in the PyDev Package Explorer.  
The context menu appears.  
 2. From the context menu, select `<New><Link to Existing Source>`.  
A dialog box appears.
 3. Click `Browse...` From the dialog box which just appeared, select the emulator folder (something like _your-source-path_\chelmbigstock\emulator), and click `OK` then `Finish`.  
 4. Make sure the entry, emulator, appeared under the project name.  
5. Make Mapper and Reducer source files.  
 1. To craete a mapper source file, right click the project name and select `<New><PyDev Module>`.  
The Create a new Python module dialog box appears.
 2. Enter the mapper name in the Name text box. Do not append the `.py` extention to the name. Leave the Package text box blank.
 3. Click `OK`.  
The dialob box disappears and another dialog box appears.  
 4. Select the template, `Module: Main`. Click `OK`.  
The source file for the mapper appears in the editor pane.  
 5. If you are using python 3.x, add the line `#/usr/bin/env python3` at the top. If it is python 2.7, add `#/usr/bin/env python`.  
 6. For the reducer, do the same steps above.  
5. Make or import the test data  
**TBD**  
6. Configure the debug enrionment  
 1. Open `hdemu.py` under the emulator folder under the project.  
 2. **TBD**  

