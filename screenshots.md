By default, the pfpA tool will automatically screenshot the screen when it finishes, and save it as result.jpg. This can be disabled in main.py by setting `SAVE_FINAL_RESULT` actions secret to `no`.

pfpA also provides an option to screenshot a number of intermittent steps (this is mainly used for debugging). this will save jpg files into the `results/` directory.
You can enable this in main.py by setting the `SAVE_RESULTS` actions secret to `no`.

> [!WARNING]
> This is disabled because one screenshot will revelad the *length* of your password.
> This is one reason why we recommend that you use a private repository
