Run the [ReleaseToProd.sql](https://github.com/bensonche/tools/blob/master/sql/ReleaseToProd.sql) script. The first two tables should be pasted into Excel. The 3rd table is the `data.js` for the release page webpage.

### Pre-release verification
1. Create a release folder somewhere with today's date to hold all the database scripts for this release and also all the supporting files.
1. Run `git fetch` to update your machine with github (`git fetch -p` if you also want to delete old branches).
1. Make sure your `release` and `master` branches are pointed at the same commit, otherwise it will cause oddities when reviewing history. Run the following as one command to update both branches: `git checkout release && git pull origin release && git pull origin master && git push origin release && git checkout master && git pull origin master && git pull origin release && git push origin master`
1. Run `git checkout -B staging release` to create the staging branch. The `-B` flag will overwrite any previous staging branch if it exists.
1. In the Excel spreadsheet, run the **log** column. This will create a `log.txt` file. Review that file as a quick final check that all commits look normal.
1. Run the **mprod** column. This will merge all the branches into the staging branch. After it's all merged and conflicts are resolved, build the solution as a final check. Reject any branches with non trivial conflicts.
1. Run `db -s prod` to create the database script to quickly check that everything is normal. The `-s` flag means it will not open SSMS when it is finished.
1. Copy all one time scripts to the release folder and prepend the PT number if it's not already there. Run each of them on test if necessary. PTs with one time scripts will be indicated in the Excel spreadsheet if it has a *sql count* of 1 or higher. They will also be indicated on the first section of the release webpage.

### Mark commits with PT number and date
1. Run the **resetMark** column. This will generate a `resetMark.sh` script. Copy this script to your release folder. This script will be used to reset all branches in case there's an issue with appending the PT number and date to all commits.
1. Run the **markBranch** column. This will update each branch with `master`, then update each commit with the PT number and today's date.
1. Run the **pushAll** column. This will force push each branch to github.
1. On github, verify that the first and last branches (and any other branches of concern) for this release have the PT number and date correctly appended to.

### Merge into release
1. Checkout the release branch.
1. Run the **mprod** column. If there are conflicts, after resolving them, it is safe to run the entire column again.
1. Push the release branch and merge it to master: `git push origin release && git checkout master && git pull origin release && git push origin master**.
1. Run `db -s prod` and copy the `db_deleted.sql` and `db_script.sql` to the release folder.

### Release
1. Send an email via the [build scheduler](https://www.resourcedata.com/privatedn/About/IntranetRestartSched.aspx).
1. Build and deploy prod via [Jenkins](http://anc-ci2:8080/).
1. Run all the one time scripts.
1. Run `db_delete.sql`.
1. Run `db_script.sql`.
1. After prod has rebuilt, open all the critical pages to make sure there are no issues. A list of them will be on the release webpage.

### Post release
1. Assign all the PTs back to the developers. If you have the Intranet Extension installed, you can open each of the PTs in the 2nd section of the release webpage to assign them back to the developers automatically. 
1. Make sure none were left out by running the [Release to Prod query](https://www.resourcedata.com/privatedn/ProjectTrack/ItemList.aspx?QueryID=1101).
1. Update the test branch with master.
1. Update the test database.
1. Save the Excel spreadsheet to the release folder.