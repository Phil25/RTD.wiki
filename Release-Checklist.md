This checklist is for me so I won't forget anything when releasing a new version.

1. 7 files need to be changed to add a new perk:
	* **Perk's source file**
	* **rtd2_perks.default.cfg**
	* **includes.sp**
	* **rtd2_perks.phrases.txt**
	* **manager.sp** (optional)
	* **rtd2.phrases.txt** (optional)
	* **updater.txt** (do it at the end)
1. Bump version in **rtd.sp**.
1. Update **updater.txt**.
1. Run **./makezip.sh** to update the binary.
1. Update README.md, increase the perk count if necessary.
1. `git push` the `dev` branch.
1. Create new branch with `git checkout -b release-X.X.X dev`.
1. Push new release branch with `git push origin release-X.X.X`.
1. Update the wiki:
	* [perk list](https://github.com/Phil25/RTD/wiki/perk-list),
	* [changelog](https://github.com/Phil25/RTD/wiki/changelog).
1. Merge new release to `master`.
1. Create new release and upload the .zip file.
1. Update the [AlliedModders thread](https://forums.alliedmods.net/showthread.php?t=278579):
	* bump version,
	* edit title,
	* update download link,
	* write release post.
1. ???
1. Profit.