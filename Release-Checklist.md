This checklist is for me so I won't forget anything when releasing a new version.

1. 6 files need to be changed to add a new perk:
	* Perk's source file
	* `rtd2_perks.default.cfg`
	* `perks.sp`
	* `rtd2_perks.phrases.txt`
	* `rtd2.phrases.txt` (optional)
	* `update.txt` (do it at the end)
1. Bump version in `rtd.sp`.
1. Recompile and update the SMX file.
1. Update `update.txt`:
	* Bump both versions.
	* Add new files if any.
	* Grab `Patch` with: `git diff --stat --name-status <prev tag>`
1. Package everything into a zip file using `makezip.sh`.
1. Update `README.md`, increase the perk count if necessary.
1. Update the wiki:
	* [perk list](https://github.com/Phil25/RTD/wiki/perk-list),
	* [changelog](https://github.com/Phil25/RTD/wiki/changelog).
1. Commit to `master` and push to remote.
1. Create new release with the new .zip file.
1. Push all `master` changes to the `updater` branch which will trigger a deployment to GitHub Pages.
	* `(master) $ git push origin master:updater`
1. Update the [AlliedModders thread](https://forums.alliedmods.net/showthread.php?t=278579):
	* bump version,
	* edit title,
	* update download link,
	* write release post.
1. ???
1. Profit.