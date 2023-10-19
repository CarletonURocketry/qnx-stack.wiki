# Requirements

In order to use this repository you will need:

- The QNX Software Development Platform
- `qcc` (comes with above)

# Setting Up

You should clone this repository using the `--recursive` flag in order to clone the repository _and_ it's sub modules.

If you make any changes to a sub module, those changes will have to go through the pull request/merge process enforced
for that sub module's repository.

Changes made on any of the files that are native to the qnx-stack repository will go through the pull request/merge
process enforced here. See the [contributing guidelines][contrib-guide] for what is enforced on this repository.

# Maintenance

As described above, do all sub module specific work within the appropriate sub module directory. Changes will be handled
by the sub module's repository. As you perform changes, you will notice that the main repository will list sub module
changes like so:

```
[your-username][/path/to/qnx-stack]> git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   packager (new commits)

no changes added to commit (use "git add" and/or "git commit -a")
[your-username][/path/to/qnx-stack]>
```

This is because you've updated the packager (or whatever sub module you were working on) module with new changes. Git
pins sub modules at a specific commit in case the main project is not ready to upgrade a sub module version yet (for
compatibility).

For our purposes, we don't care about pinning sub modules at a specific commit. Therefore, if you make a change to a
sub module and see a similar `git status` output as the above, you may commit the sub module changes under a commit that
reads `"Updated submodule(s)"`. You can open that as a pull request right away.

Alternatively, you do not need to commit the sub module changes to the main repository at all. All developers will be
able to update their local copy of the sub modules using the `git submodule update --recursive` command. You can commit
the changes every time you modify the qnx-stack native files instead.

As mentioned previously, use `git submodule update --recursive` to update all sub modules. Because this is verbose, it
is baked into the project Makefile. Run `make update` instead.

<!--- Links --->

[contrib-guide]: https://github.com/CarletonURocketry/qnx-stack/blob/main/CONTRIBUTING.md
