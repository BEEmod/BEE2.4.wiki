The following article serves to provide a fix to 3 possible scenarios regarding BEE2.4.

**Scenario 1: Build Errors:** BEE2.4 was working fine, and suddenly it started to cause build errors for no apparent reason.

**Scenario 2: Updating BEEmod correctly:** Sometimes when using BEE2.4 after installing a new version, old resources from past releases might not have been overwritten, resulting in bugs that were fixed still being present and some things not working correctly.

**Scenario 3: Missing models-textures:** The puzzlemaker looks like as it is missing some or all the models/textures/palette icons... 

**In order to fix any of these scenarios,** you will have to do the following:

1.  Make sure any antivirus software is not blocking the executable of BEEmod (BEE2.exe) and add it in your antivirus exception list. Also, you'll have do the same with the BEE2.4 compilers that are located in the Portal 2 `bin` folder. Add the entire `bin` folder in your antivirus exception list; if the exception list only allows individual files, add `vbsp.exe` and `vrad.exe`. Not doing this may cause a compile error when building your puzzle.

2. Open BEEmod and click on `File > Uninstall From Selected Game`. Choose Yes in the dialog that appears.

3. Wait 1 minute while BEEmod resources are removed from Portal 2.

4. Verify the Game Cache Files for Portal 2. This option can be found by right-clicking the game in Steam, and selecting `Properties > Local Files > Verify Integrity of Game Files`.

5. Make sure to have installed the latest Packages and Application version of BEE2.4. 
Never use different release versions of the Packages and Application, they always must be from the same Pre-Release Version. Here are the links: [Application](https://github.com/BEEmod/BEE2.4/releases) and [Packages](https://github.com/BEEmod/BEE2-items/releases).


6. Click on: `File > Options`. Go to the Development tab, and uncheck the option `Preserve Game Directories`.

7. Select a palette and style, and export it to the game as normal.

8. If after following these steps solved your issue, make sure to save this in a text file in case you get similar issues with BEEmod in the future.

9.  Happy mapmaking!