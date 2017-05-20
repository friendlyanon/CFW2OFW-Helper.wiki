Some games require no conversion. I'm making a list here of those games based on the [CFW2OFW Compatibility List](http://www.psdevwiki.com/ps3/CFW2OFW_Compatibility_List)

NPEB00100
---
Requirement:  
 * NPEB90200 (Trine DEMO)
 * Patch for NPEB00100 `EP4029-NPEB00100_00-TRINEINSTALLER00-A0103-V0100-PE.pkg`

Steps:  
 * Extract DEMO to folder `NPEB90200`
 * Delete everything in `NPEB90200/USRDIR/` except EBOOT.BIN
 * Extract full game to folder `NPEB00100`
 * Extract patch into `NPEB00100`
 * Rename `NPEB00100/USRDIR/data3.fbz` to `NPEB00100/USRDIR/data3.zip`
 * Open `data3.zip`, copy `data` and paste into `NPEB00100/USRDIR/`
 * Repeat the above 2 steps for `NPEB00100/USRDIR/data1.fbz`
 * Delete `data3.zip` and `data1.zip`
 * Cut `NPEB00100/USRDIR/` and merge with `NPEB90200/USRDIR/`
 * `NPEB90200` is ready for DTU/TABR exploit

NPEB00108
---
 * Find `local_config.txt` in `NPEB00108`
 * Open console by typing `cmd` into the explorer address bar
 * Run this command `(echo. && echo.trialmode = false) >> local_config.txt`
 * `NPEB00108` is ready for DTU/TABR exploit