

## Testing and contributing a patch for a new feature or a bugfix

If you would like to contribute some code to the project, 
you can do so by creating a branch of your fork with the code you  would like to contribute.
If you try to make an edit directly in the project's Github repo,
you will see that when trying to save the edit, you will be given the option
of saving the edit to your fork's main branch, or of creating a feature branch.
If you are planning on making more than one contribution (and you never know,
even if you're not planning on it, you could wind up making more than one contribution),
it's best to save the edits to a separate branch on your fork, so that your main branch
reflects the main branch of the project's repo.

If you have already forked the project before, make sure your fork's main branch is up to date
with the project's main branch (in Github there is now a very useful "fetch upstream" option
at the top of your fork's codebase) before creating the feature branch (otherwise you will have to 
"fetch upstream" on the feature branch also).

Even if you created a feature branch on your fork remotely (i.e. through the Github interface),
you should still test it locally before making a Pull Request out of it. In your local environment,
issue a `git pull` to make sure everything is up to date, then checkout your feature branch
(for example, if you called the feature branch 'patch-1', you would issue `git checkout patch-1`).

Now you can run the app again to test your feature: `bundle exec rails server`, and once the server
is running, open your browser at <http://127.0.0.1:3000>.

## Creating a patch from the source repo
If you only need to create a simple patch with a small fix, you can do so by editing any file directly from Github,
on the project's source repository. When you try to save the changes, you will not be able to commit them directly to the source repo,
but you will be given the option of committing the changes to a new branch on your fork.
This is a simple and fast way of creating a patch on your fork, against which you can create a PR.

## Creating unit tests
When using the scaffolding generator, basic unit tests for the routes and views are created automatically.

|      «            GO BACK TO THE PREVIOUS SECTION           |           CONTINUE TO THE NEXT SECTION           »      |
|:-------------------------------------|--------------------------------:|
|      [[1 Setting up the development environment]]  |  [[3 Handling i18n]]       |
