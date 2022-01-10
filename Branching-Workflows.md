
A short guide to use the branches in this repository.

| steps | description                                                                                        |
| :---: | :------------------------------------------------------------------------------------------------- |
|   1   | a development branch is created from main.                                                         |
|   2   | feature branches are created from development.                                                     |
|   3   | when the feature branch is reviewed and tested, it is merged into development.                     |
|   4   | once we've completed a user stories on development branch, it will be merged into the main branch. |

**Main** - This is the production branch, it contains ready code that can be released. Don’t make changes directly on main branch. Merging the changes to the main it will be the responsibility of Architecture team.

**Development** - This is the base branch that any members should start from. It contains working code that is not ready to be released. The develop branch will be merged into the main branch after it has been sufficiently reviewed and tested.

**Feature** - Instead of committing directly on our local development branch, we will create a new branch every time we start work on a new feature. Once it's finished, it will be merged into the develop branch.

## Working with a feature branch

Make sure you start from the development branch when creating a new feature branch.

Use `git status` or `git branch` to check the current branch you are on.



### Update the development branch

Start with an updated local development branch by checking out the development branch and pulling changes:

```shell
git checkout development
git pull origin development
```

### Create a feature branch

Now that the local branch is all up to date with the remote repository, create a new feature branch.

### Branch naming convention

```shell
<issueId>-<branch-name>

e.g. 4-icons-footer

```

1. Use the identifier/number from corresponding issue.
2. Use hyphens to separate parts of your branch names.
3. Use lowercase.
4. Choose a short descriptive names related to the title of the issue.

```shell

# good
$ git checkout -b 10-login-auth

# bad - too vague, missing issue identifier, uppercase
$ git checkout -b Login

```

**Update your feature branch with the latest changes from development**

### Delete local branch

Suppose you made a mistake and didn’t create `new feature branch` from the `development branch`, you can delete it by using one of the following commands: 

```shell

$ git branch -d <branch_name>
$ git branch -D <branch_name> # Force-delete un-merged branches


```

1. From the terminal make sure you are in the `development branch`. Use `git status` or `git branch` to check it.
2. Use one of the commands mentioned above to **delete your local branch**.
3. Now you can create your feature branch from `development branch`.


### Commit

Commit often. Small, self-contained commits are easier to understand and revert when something goes wrong.

Give each commit a descriptive message to help the reviewers understand what changes the commit contains.

```shell
# good
$ git commit -m "Update footer links"

# bad
$ git commit
```

### Push your commit

Once you have reviewed your changes, and verified formatting and intention, push your changes upstream to origin:

```shell
git push -u origin 10-login-auth
```

### Make a Pull Request

Do a self review: carefully read all the code before opening a pull request.

Create a PR from your feature branch to development branch. **Don’t push changes directly to main branch**.

**Ask for review**

Your code must be reviewed by 2 members. Assign the two architecture members (Rayane and Moamin) and somebody else from the corresponding team.

```shell
e.g feature is to add clickable icons to the footer.

Assignees: Rayane, Moamin and somebody from the Front-end team.
```

If you want early feedback or advice before you complete your changes, you can mark your pull request as a **draft**.

**Linking a Pull Request to an issue**

You can link an issue to a pull request manually or using a supported keyword in the pull request description.

When the linked pull request is merged into the development branch, its linked issue is automatically closed.

### Merge a Pull Request

After your code passes **Code Review** and receive an approval from the **Architecture team** (Rayane or Moamin), your PR will be merged into development branch.

###  Fixing issues and bugs found in the `development branch`

If you **fix** something from a previous task. **Don't reuse your old branch**.

Create a _**new issue**_ and a _**new branch**_ from the `development branch` with the `fix` in the beginning, issue number and descriptive name. everything lowercase and separate by -.

```shell
fix-41-header
```
Everything related to fix header it will be done in this branch. It is not necessary to create one issue for every change.

Don't forget to communicate that you are working on these adjustments. It is important to keep everyone updated.