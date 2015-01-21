If you want to contribute to this wiki, there are essentially two possibilities:

* One is reserved to members of the core development team, who are also members of the indico/indico project. They can click on the `Edit` button of the wiki pages and use the integrated editor of github.

* The more common case is probably that you are a casual contributor. You will have to edit a copy of the indico/indico.wiki git repository, then create an issue on indico/indico to request a `git pull` of your edits. Below are some more detailed and concrete instructions that allow you to also use the integrated editor of github, which gives you immediate feedback to your edits. The "preview" function tab almost makes it a WYSIWYG editor.

## Step by step

1. If you want to use the github editor, you need a github account. Register with github using the dialog/button in the upper right corner, if not yet done. 

1. Then fork the indico/indico repository into your own account \<UserAccount\>/indico. 

1. Generate a wiki there. Typically you will get an error that the wiki home page already exists. (I guess that is, because it was somehow cloned with your fork, but not yet published.) Your wiki should now appear as it was in the original repository at the time of forking.

1. Edit your wiki. Verify your edits.

1. File a [[new issue (ticket)|https://github.com/indico/indico/issues/new]] to make a manual pull request (unlike the ones github manages automatically for you on code repositories!). Do not forget to indicate precisely your repository where you made the changes to the wiki. Make sure it is visible for the indico-team.


### Expert mode

Besides the method described above, you can of course `git clone`, edit, `git commit` and request a pull from your local or any other repository clone, in a way equivalent to the procedure above.

## Cheat sheet for indico/indico admins

_Add here?_
