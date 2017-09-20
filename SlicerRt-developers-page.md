## Building Slicer4 with RT extensions

Prerequisites on Windows:
- Install TortoiseSVN (choose the non-default option of including command-line tools) or SlikSVN

Build procedure:
- Build Slicer as described on the [Slicer build instructions](http://www.slicer.org/slicerWiki/index.php/Documentation/4.2/Developers/Build_Instructions) page
  - When configuring Slicer:
      - For 64-bit builds: choose "Visual Studio 9 2008 Win64" or "Visual Studio 11 2012 Win64" and a 64-bit QT package that was built from source. Instructions for building Qt can be found here
      - For 32-bit builds (not recommended): choose Visual Studio 9 2008 (or 11 2012) and an installed binary QT package
  - If the build process stalls at the "Cloning into ..." step then uncheck the "Slicer_USE_GIT_PROTOCOL" option (it is somewhat slower but more robust download method, more suitable for using from behind firewalls), reconfigure, and rebuild the project
- Checkout SlicerRt extension using SVN from https://subversion.assembla.com/svn/slicerrt/trunk/SlicerRt/src
- When configuring the project set the Slicer_DIR to the Slicer version that you have built (e.g., d:/devel/Slicer4-win64rel/Slicer-build)
- Open SlicerRT.sln, select the Debug/Release configuration that matches the configuration that used for Slicer build, and build ALL_BUILD
- Start Slicer and in the application settings add the following additional module paths (replace Debug by Release if you are testing in Release mode):
  - &lt;SlicerRt-bin&gt;\inner-build\lib\Slicer-4.5\cli-modules  # For unix
  - &lt;SlicerRt-bin&gt;\inner-build\lib\Slicer-4.5\cli-modules\[Debug or Release]   # For windows
  - &lt;SlicerRt-bin&gt;\inner-build\lib\Slicer-4.5\qt-scripted-modules
  - &lt;SlicerRt-bin&gt;\inner-build\lib\Slicer-4.5\qt-loadable-modules   # For unix
  - &lt;SlicerRt-bin&gt;\inner-build\lib\Slicer-4.5\qt-loadable-modules\[Debug or Release]   # For windows

## Automatic testing

- Run the automatic SlicerRT tests on your computer:
  - Open a command line in the inner-build in your SlicerRT binary directory, and run the command ctest -C Release -D Experimental
  - If you have a debug build, then use -C Debug instead
  - As a result, a line should appear in the [Slicer dashboard](http://slicer.cdash.org/index.php?project=Slicer4) in the Extensions-Experimental section. Similarly, the nightly appears in the nightly section.
  - It is advised to have a separate directory for the nightly test, which does not contain any local modifications.
- Set up a nightly dashboard on your computer: follow instructions at http://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/Developers/Tutorials/DashboardSetup

## Create a new Slicer extension version

**SlicerRT nightly is released automatically every night now, but stable releases are still manual**

- Confgure SlicerRt: send your MIDAS username and password
- Update the version number in the main CMakeLists.txt file
- Choose Release configuration
- Build the ExperimentalUpload project (this will build, test, and upload the extension as an Experimental build to the dashboard and Slicer App Store)
- If everything works then merge the changes from the trunk to the actual stable SlicerRT version (e.g. https://subversion.assembla.com/svn/slicerrt/branches/Slicer-4.5)
  - List of known differences to keep between the trunk and the stable branch can be found [here](https://www.assembla.com/spaces/slicerrt/wiki/Known_differences_between_trunk_and_stable)
  - Avoid applying the changes of removing workarounds for a bug that has been solved since the release of the latest stable Slicer version (the bug is still there so we need the workaround)

- Commit and push the updated SlicerRT.s4ext file to https://github.com/SlicerRt/ExtensionsIndex/tree/update-SlicerRT-4.5 (clone the master and use the Switch command to the branch)
  - In the commit and push comment enter the following line. Replace (summary of changes) with the actual changes and MMM and NNN with the old and new svn revision number:
ENH: SlicerRT X.YY.Z: (summary of changes). See more info at https://www.assembla.com/code/slicerrt/subversion/changesets/compare/MMMM...NNNN

- [Request a pull to Slicer/ExtensionIndex/tree/4.5](https://github.com/SlicerRt/ExtensionsIndex/pull/new/Slicer:4.5...update-SlicerRT-4.5)
- Update Slicer wiki pages: [Main page](http://www.slicer.org/slicerWiki/index.php/Main_Page), [Nightly documentation](http://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/Extensions/SlicerRT), Stable documentation
- (Links for the nightly releases which are now unnecessary: [SlicerRt/ExtensionIndex](https://github.com/SlicerRt/ExtensionsIndex), [nightly pull request](https://github.com/SlicerRt/ExtensionsIndex/pull/new/update-SlicerRT))

## How to link between external modules

Steve and JC explained to me how to do this, if we want to call plastimatch functions from SlicerRT extension

- Build plastimatch as extension, including library such as libfoo.so
- In SlicerRT, do FIND_PACKAGE(plastimatch), then INCLUDE(${PLM_USE_FILE})
- Use file will set include and library directories for SlicerRT to find header and libraries at build time
- Add "depends" section to SlicerRT .s4ext file, so build machines can build them in the right order
- Extension manager will look at dependency, and automatically install plastimatch if SlicerRT is chosen

## SVN branches

To check out a branch

- svn co https://subversion.assembla.com/svn/slicerrt/branches/ExternalBeamPlanning/SlicerRt/src output-dir

## Sample data

- The SlicerRt test data repository is available here: https://subversion.assembla.com/svn/slicerrt/trunk/SlicerRt/data

## Useful information

- DCMRT API documentation: http://support.dcmtk.org/docs-dcmrt/

## Task tracking

Weekly meeting: Wednesday at 11:00am Eastern time (first one Jan 23, 2012)

Important tasks are tracked as tickets.

Ticket states:

- New: work on the task is not yet started
- Accepted: the task is in progress (don't accept the task to indicate acknowledgment, set it to accepted when you actually start working on it)
- Test: the the task is completed, needs testing
- Invalid: the task has been cancelled
- Fixed: the task has been successfully completed

Please switch ticket state to "Accepted" when you start working on that: not before (because this may prevent others from starting to work on that, thinking that you already work on the item), not after (because then someone may think that you don't work on that, and start working on that, too). 

Assembla has a nice feature for automatically linking the commits to the tickets, and we use it whenever we have a related ticket (which should be the case every time, but sometimes it is just a quick fix without an open ticket). When you don't want to close your ticket or change its state, then include "Re #93" in the commit message, eg. "Re #93: Your commit message" (provided the related ticket is number 93 of course). When you want to change the state then include "Test #93: Commit message" or "Fixed #93: Commit message".

## Coding rules

- Slicer (NA-MIC) coding rules apply: windows file endings for all files, indentation is 2 spaces (no tabs). See http://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/Developers/Style_Guide
- The following exceptions / clarifications are noted:
  - Lines may be longer than 80 characters
  - Curly braces should be on a separate line from the if / for statement
  - Windows line ending is used
  - Comments are C++-style, starting with // in each row
- Variable naming convention
  - Local variables start with lower case
  - VTK members start with upper case
  - Qt members start with m_