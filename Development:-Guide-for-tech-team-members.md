Follow the basic installation instructions, using the steam installer etc..
This unpacks a lot of necessary resource files the server relies on, including the base DB restore - which is the assumed beginning state of the DB patching.

 - Clone https://github.com/OpenPerpetuum/OPDB
 - Run `apply_all.bat` or whatever necessary patches for your development
 - Download and install SSMS or any preferred DB client and SQL editor you prefer
 - Clone https://github.com/OpenPerpetuum/PerpetuumServer
 - Open the `.sln` with visual studio
 - Add `C:\PerpetuumServer\data` to command line arguments for the `Perpetuum.Server` subproject
 - Build and run.

At this point you now have the necessary tools and setup to begin development on the Open Perpetuum Server and DB repositories.  Let's now assume an example unit of work you might do and how you will get those changes to the live server.
This will cover the basic git commands and simplified "gitflow" model we use for server development.
For the OPDB repo:
 - cd `your-repos/OPDB`
 - `git fetch --all` 
 - `git checkout development`
 - `git pull origin development` (Make sure you are caught up!)
 - `git branch your-feature-branch-name`
 - `git checkout your-feature-branch-name`
 - Make the changes, add your SQL patch files to: `OPDB/Staging_Dev/`
 - `git add Staging_Dev/your_patch.sql`
 - `git commit -m "A sensible commit message"`
 - `git push origin your-feature-branch-name`
 - Login to github, go to https://github.com/OpenPerpetuum/OPDB/pulls and make a Pull Request (PR) from your branch TO development (Base=`development` compare=`your-feature-branch`)
 - Add any links to the OP-Project issue, or Server PRs that this DB PR is intended to support.
And that's it for the OPDB patch add.

Server PR submission is even simpler:
 - cd `your-repos/PerpetuumServer`
 - `git fetch --all` 
 - `git checkout Development`
 - `git pull origin Development` (Make sure you are caught up!)
 - `git branch your-feature-branch-name`
 - `git checkout your-feature-branch-name`
 - Make the changes
 - `git add .` (Note: '.' adds ALL changes, you may choose to add specific files)
 - `git commit -m "A sensible commit message"`
 - `git push origin your-feature-branch-name`
 - Login to github, go to https://github.com/OpenPerpetuum/PerpetuumServer/pulls and make a Pull Request (PR) from your branch TO development (BaseRepository=`OpenPerpetuum/Development` compare=`your-feature-branch`)
BE CAREFUL TO SUBMIT THE PR TO THE CORRECT FORK!  

So now you have all the basics necessary to begin development on the Open Perpetuum Project!