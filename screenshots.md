By default, the pfpA tool will automatically screenshot the screen when it finishes, and save it as result.jpg. This can be disabled in `config.toml` by setting `save_final_result` to `false`.

pfpA also provides an option to screenshot a number of intermittent steps (this is mainly used for debugging). this will save jpg files into the `results/` directory.
You can enable this in `config.toml` by setting `sabe_results` to `true`.

> [!WARNING]
> This 2nd option is disabled because one screenshot will revelad the *length* of your password,
> as well as your top page of emails.
> This is one reason why we recommend that you use a private repository
