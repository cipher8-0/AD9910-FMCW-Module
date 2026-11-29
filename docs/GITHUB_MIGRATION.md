# Publishing the combined repository

This folder is an independent clone of the original local firmware repository, preserving its Git history. The remote `origin` points to the existing GitHub repository. The branch `prepare-hardware-and-software` contains the prepared working tree changes; no commit or push was made during preparation.

## Review and publish

Open a terminal in this repository folder, then run:

```powershell
git status
git diff --stat
git add -A
git diff --cached --stat
git commit -m "Organise hardware and software in one repository"
git push -u origin prepare-hardware-and-software
```

Open a pull request from `prepare-hardware-and-software` into `main` on GitHub. Review and merge it to publish the combined structure. The local clone reflects the original local repository at preparation time; GitHub was not fetched, so fetch and check for newer remote commits before merging if the remote has changed.

You do not need to delete or recreate the GitHub repository. Renaming it to `RaptorWatch` or `AD9910-FMCW-Module` is optional; if renamed, update this clone's `origin` URL with `git remote set-url origin <new-url>`.

## Using this as the main working folder

Import the STM32CubeIDE project from `software/Processing_board_testing` and open the KiCad project under `hardware`. First verify that both open correctly and the firmware builds from this location. The original project folders were left untouched. Keep their backups, local IDE workspace data and fabrication plugin data until you have decided whether you still need them; those local files are intentionally absent from this Git-ready copy.

The previous software README's layout now describes paths relative to `software/`, where that README lives.

## References

- [Git status](https://git-scm.com/docs/git-status)
- [Git diff](https://git-scm.com/docs/git-diff)
- [Git push](https://git-scm.com/docs/git-push)
- [Creating a GitHub pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
