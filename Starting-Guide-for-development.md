##First time setting up
###Necessary software 
First, follow the guide at http://wiki.ros.org/indigo/Installation for the ROS installation. It is recommended to use the Desktop-Full Install. Additionally, you need the extra ROS packages(For Debian the command is: sudo apt-get install ros-indigo-<package name>:
- [depthimage to laserscan](http://wiki.ros.org/depthimage_to_laserscan)
- [3Mxl library](http://wiki.ros.org/threemxl) <-- Only if you use the 3Mxl platform 

If you need a list of all ROS packages used, see the file "all_dependencies.md".

###Script
This repository contains a Shell(bash) script that makes using catkin somewhat easier by offering a simple graphical
interface. 
This script is found in either the directory where you copied this repository code into(git clone or zip) or in the created workspace (see below)

You can run this script by using the following in a terminal:
```shell
bash project_setup.bash
```
###Different tools
When using the script the first time, it will say that you must run setup(option 5). In this menu, you can select in option 1(tools) what kind of tool this script must use.

Currently, you can choose between the following tools:
- catkin_tools
- (preinstalled) catkin

There is some differences between those tools namely:
The catkin_tools build the packages independently. This means that it can multithread actions and it creates an Eclipse project for every packages. It also haves a formatted, colored terminal output.
The (preinstalled) catkin builds the packages one by one. This means that it can only create one Eclipse project for all packages together.

Catkin_tools has to installed separately but fortunately this script checks if you have it installed. If you have it not installed, it will ask if you want that the script will install it for you.

###Creating Workspace
Start the "project_setup.bash" script (see above) and select the first option(Create workspace). In here you can select if you want a new or if you want to use an existing workspace. For both options, you have to type the full path name.(e.g. /home/user). 
It will initialise the workspace(if it didn't existed) and it will move all files in the current directory to the workspace. This means that it will also move all git related stuff(if used) so you can use git from that directory.

##Build/Test/Install
Start the "project_setup.bash" script (see above) and select either build,test or install. 
In all three menu's you get the option of either do it for all packages of for a specific package. 
It will then run with the preselected tool(see above).

##How to use Eclipse

###Creating Eclipse project files
Start the "project_setup.bash" script (see above) and use the first option(Create workspace). Then, select the third option(Create Eclipse project). 

If you are using catkin tools, you can select the first option, the other is not available(at the moment). For the other tool, only the second option can be used. 

###Importing in Eclipse
Import the project into Eclipse by selecting "import existing project" 
and navigate to the "build" folder of the catkin workspace.

After importing, right click on the project and select properties -> C/C++ general -> Preprocessor Include Paths, Macros etc. Click the tab "Providers" and check the box next to "CDT GCC Built-in Compiler Settings [ Shared ]".

After that, right click the project, select Index -> Rebuild. This will rebuild the index and "refreshes" the linked paths.
###Note
The script is using a build process called 'out of source build'. This means that the binary files are on a different location then the source files. While Eclipse can still successfully build then, it can't find them automatically for debugging or running. If you need those functions within Eclipse, visit http://answers.ros.org/question/52013/catkin-and-eclipse/.