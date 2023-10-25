# Requirements

In order to use this repository you will need:

- The QNX Software Development Platform
- `qcc` (comes with above)

# Setting Up

This guide assumes that you have already followed the [Installing QNX Development Tools][install-dev-tools] guide and
have all of the QNX development tools on your system.

## Cloning the Repo

You should clone this repository using the `--recursive` flag in order to clone the repository _and_ it's sub modules.

If you make any changes to a sub module, those changes will have to go through the pull request/merge process enforced
for that sub module's repository.

Changes made on any of the files that are native to the qnx-stack repository will go through the pull request/merge
process enforced here. See the [contributing guidelines][contrib-guide] for what is enforced on this repository.

## Maintenance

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

## Workflows

### Formatting

All of the repositories enforce formatted code using `clang-format`. You do not need to install anything additional to
use `clang-format` on your code; `git` comes with the utility, which you can use by running `git clang-format`.

Your workflow should be as follows:

1. Modify the code however you please.
2. Stage your changes by using `git add <files to stage>`
3. Format your code using `git clang-format`
4. Stage your changes again
5. Commit your changes with a meaningful commit message
6. Push your changes once you've committed everything you want to change

At this point, your pull request should pass all the formatting checks. If it doesn't, check the job status output and
see what wasn't formatted correctly. You can re-run `clang-format` using the steps above, or you can fix it by hand and
commit your changes (a commit message of `"Fixed formatting."` is fine in this case).

**If this sounds like too much work, see [Configuring Your Editor](#configuring-your-editor) to see how you can format
on save.**

### Documentation

Your pull request will never fail a workflow due to documentation issues, but others may request you add documentation
before getting approving reviews.

All documentation is automatically generated using [Doxygen][doxygen-docs] and then hosted on GitHub pages. This means
you must write your documentation in a certain format. This format is called [JavaDoc][javadoc-docs] style. You can
check out the guide on how to write in that format, or wing it by looking at how other documentation in the repositories
has been written.

**The key for Java-Doc is that comments must begin in a double star:**

```c
/**  <--- Notice this double star
* Here you write whatever you want about your code.
* @param example Here you can write a description for parameters
*/
```

There are many different `@` tags in JavaDoc, but we will only use a subset.

## Configuring Your Editor

<!--- Links --->

[contrib-guide]: https://github.com/CarletonURocketry/qnx-stack/blob/main/CONTRIBUTING.md
[javadoc-docs]: https://www.tutorialspoint.com/java/java_documentation.htm
[doxygen-docs]: https://www.doxygen.nl/
[install-dev-tools]: https://github.com/CarletonURocketry/qnx-stack/wiki/Installing-QNX-Development-Tools
