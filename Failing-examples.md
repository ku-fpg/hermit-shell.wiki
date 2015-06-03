* The `assume` command only exists in interactive proof mode, so we can't access
  it with `eval`. This causes the `nub` and `qsort` examples to fail. Another strange thing is that it only seems to work when its used in a file loaded by HERMIT from the command line. If I try to use it in the existing interactive `hermit` shell, it says the command isn't found.

* The following items fail in hermit-shell with the error
    `"Rewrite failed:This rewrite can only succeed at quantified nodes."`:
  - NewLast.hss works with hermit but not hermit-shell
  - new_reverse works with hermit but not hermit-shell

* Some commands take lists as arguments (e.g., `bashExtendedWith`), but we don't currently have an `External [a]` instance.

* In HERMIT, `set-pp-width` doesn't seem to do anything.