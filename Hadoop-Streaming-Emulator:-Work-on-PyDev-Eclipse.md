# Under construction

This Wiki explains how to create a PyDev project on Eclipse to use [our emulator](https://github.com/mikec964/chelmbigstock/wiki/Hadoop-Streaming-Emulator-for-Python).  
  
### Prerequisite  
* Eclipse is already installed  
* PyDev is already installed on Eclipse and configured properly.  
* You have the emulator on your machine.  
  
### Steps to create a PyDev project for the emulator  
Hint:  
_If you already have a workspace for PyDev and want to reuse it, skip the first two steps._  
  
1. Start Eclipse and create a new workspace for your MapReduce project.  
When you start Eclipse, the Workspace Launcher dialog box appears. Enter a name for your new workspace.  
2. Configure the workspace  
 1. From the top menu, select `<Window><Preferences>`. The Preferences dialog box appears.  
 2. From the list box on the left, select `<PyDev><Interpreters><Python Interpreter>`  
 3. Click the `New...` button. The Select interpreter dialog box appears.  
 4. Click the `Browse...` button. Select the python.exe you want to use. The Selection needed dialog box appears. Just click `OK`.  
 5. Click `OK` on the Preferences dialog box.  
Hint:  
_A workspace can contain multiple projects. You can reuse the workspace for another project later so that you can skip the first two steps. Alternatively, you can also create a new workspace every time you work on a new MapReduce project._
3. Create a new project  
 1. From the top menu, select `<File><New><Project...>`. The New Project dialog box appears.
 2. Enter `pydev` in the Wizards text box. Select `PyDev Project` from the list box. Click the `Next >` button.
4. Configure the new project  
