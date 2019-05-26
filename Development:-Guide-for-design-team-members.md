After you have completed basic server installation and ensured that it runs, and you can connect at least locally, do the following:
 - Install SSMS https://go.microsoft.com/fwlink/?linkid=2088649
 - "Clone" / Download the OPDB repository: https://github.com/OpenPerpetuum/OPDB/  Find the Green Clone/Download button or follow this link https://github.com/OpenPerpetuum/OPDB/archive/development.zip
 - Run the `apply_all.bat` script

`apply_all.bat` will do a full-drop, restore, and patch sequence from 0.  This means that any data is lost when you run this script.  

Next, depending on what you are working on, you will use SSMS or the OP-DB-Tool to generate SQL for the purposes of a patch to support the changes you are working on (should they be isolated to DB parameters).

If you are writing the patch by hand - speak with our SQL experts about our SQL style and conventions.  We generally do not accept any patches where references are purely by auto-incremented indexes - these are not guaranteed to be the same from your server to others.

Open the OP-DB-Tool as provided in our binaries folder, or as built from https://github.com/OpenPerpetuum/OP-DB-tool

Navigate to the relevant tab and make changes you desire, and press "Save".  
Note: At the moment of pressing "Save" SQL is generated and run against your Database.  It only tracks changes between "Saves" - not from some global difference.  Avoid fragmenting singular changes into many files, as this becomes too onerous to compile and check for errors.
