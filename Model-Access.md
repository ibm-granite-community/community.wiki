# Model Access from Recipes

## Everything Local (... except, perhaps, the model)

Minimize the reader's exposure to sign-up flows and stateful network calls.

In most cases, the user should expect to do a single `git clone`,
run a notebook, and then optionally do some `pip install` early in
the execution of the notebook.

The recipes should not depend on the model being either remotely hosted
or local.  It is OK for a recipe to make a choice, but providing a link
to instructions for the other choice is useful.
