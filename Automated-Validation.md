The code in the recipes will be automatically validated.

Minimally, this should guarantee that no unexpected errors occur.  To accomplish this, add the `.ipynb` files to be tested to the appropriate files matching these patterns:

- `.github/workflows/*.yaml`
- `.github/notebook_lists/*.txt`

Checking deeper assertions about the behavior of the code
in the cells is preferred. (Patterns for this coming soon.)

