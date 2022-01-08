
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

**Tip**
If you have an error and don't create the `new feature branch` from the `development branch` you can delete it by following these steps:

1. From the terminal make sure you are in the `development branch`
2. Use the following command to `Delete Local Branch` `$ git branch -d <branch_name>` `$ git branch -D <branch_name>`
3. Now you can recreate your branch from `development branch` 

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