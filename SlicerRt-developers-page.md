[Assembla tickets archive](http://slicerrt.github.io/legacytickets.html)

## Building Slicer4 with RT extensions

Prerequisites on Windows:
- Install Git and TortoiseGit

Build procedure:
- Build Slicer as described on the [Slicer build instructions](https://www.slicer.org/wiki/Documentation/Nightly/Developers/Build_Instructions) page
  - When configuring Slicer:
      - For 64-bit builds: choose "Visual Studio 12 2013 Win64" and the 64-bit Qt package that was built from source. Instructions for building Qt can be found [here](https://www.slicer.org/wiki/Documentation/Nightly/Developers/Build_Instructions/Prerequisites/Qt#Windows)
      - For 32-bit builds (not recommended): choose Visual Studio 12 2013 and an installed binary Qt package
  - If the build process stalls at the "Cloning into ..." step then uncheck the "Slicer_USE_GIT_PROTOCOL" option (it is somewhat slower but more robust download method, more suitable for using from behind firewalls), reconfigure, and rebuild the project
- Checkout SlicerRT extension code using Git from https://github.com/SlicerRt/SlicerRT.git
- When configuring the project set the Slicer_DIR to the Slicer version that you have built (e.g., c:/d/S4D/Slicer-build)
- Open SlicerRT.sln, select the Debug/Release configuration that matches the configuration that used for Slicer build, and build ALL_BUILD
- Start Slicer and in the application settings add the following additional module paths (replace Debug by Release if you are testing in Release mode):
  - &lt;SlicerRt-bin&gt;\inner-build\lib\Slicer-4.7\cli-modules  # For unix
  - &lt;SlicerRt-bin&gt;\inner-build\lib\Slicer-4.7\cli-modules\[Debug or Release]   # For windows
  - &lt;SlicerRt-bin&gt;\inner-build\lib\Slicer-4.7\qt-scripted-modules
  - &lt;SlicerRt-bin&gt;\inner-build\lib\Slicer-4.7\qt-loadable-modules   # For unix
  - &lt;SlicerRt-bin&gt;\inner-build\lib\Slicer-4.7\qt-loadable-modules\[Debug or Release]   # For windows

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
- If everything works then merge the changes from the trunk to the actual stable SlicerRT version
  - List of known differences to keep between the trunk and the stable branch can be found [here](https://www.assembla.com/spaces/slicerrt/wiki/Known_differences_between_trunk_and_stable)
  - Avoid applying the changes of removing workarounds for a bug that has been solved since the release of the latest stable Slicer version (the bug is still there so we need the workaround)

- Commit and push the updated SlicerRT.s4ext file to https://github.com/SlicerRt/ExtensionsIndex/tree/update-SlicerRT-4.6 (clone the master and use the Switch command to the branch)
  - In the commit and push comment enter the following line. Replace (summary of changes) with the actual changes and MMM and NNN with the old and new svn revision number:
ENH: SlicerRT X.YY.Z: (summary of changes)

- [Request a pull to Slicer/ExtensionIndex/tree/4.6](https://github.com/SlicerRt/ExtensionsIndex/pull/new/Slicer:4.6...update-SlicerRT-4.6)
- Update Slicer wiki pages: [Main page](http://www.slicer.org/slicerWiki/index.php/Main_Page), [Nightly documentation](http://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/Extensions/SlicerRT), Stable documentation
- (Links for the nightly releases which are now unnecessary: [SlicerRt/ExtensionIndex](https://github.com/SlicerRt/ExtensionsIndex), [nightly pull request](https://github.com/SlicerRt/ExtensionsIndex/pull/new/update-SlicerRT))

## How to link between external modules

Steve and JC explained how to do this, if we want to call plastimatch functions from SlicerRT extension

- Build plastimatch as extension, including library such as libfoo.so
- In SlicerRT, do FIND_PACKAGE(plastimatch), then INCLUDE(${PLM_USE_FILE})
- Use file will set include and library directories for SlicerRT to find header and libraries at build time
- Add "depends" section to SlicerRT .s4ext file, so build machines can build them in the right order
- Extension manager will look at dependency, and automatically install plastimatch if SlicerRT is chosen

## Sample data

- The SlicerRt test data repository is available here: https://github.com/SlicerRt/SlicerRtData

## Documentation

- Design documents, logos, presentations, tutorials, etc: https://github.com/SlicerRt/SlicerRtDoc

## Useful information

- DCMRT API documentation: http://support.dcmtk.org/docs-dcmrt/

## Task tracking

Important tasks are tracked as GitHub issues: https://github.com/SlicerRt/SlicerRT/issues

Make sure the link of the GitHub issue the commit is related to is pasted on the bottom of the commit message in a new line.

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