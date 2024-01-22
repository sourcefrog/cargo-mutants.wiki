The requirements for when to draw ANSI colors are a bit complicated.

Coloring is related to, but different from, drawing progress bars: in CI we typically do want colors but not progress bars.

Colors apply to `tracing` output, progress bar content, and stdout listing of mutants and results, including outcome codes and syntax highlighting in mutant names.

## Logic

Overrides:

* If `NO_COLOR` is set or `--color=false` (or `never`) is passed then colors definitely are not drawn.
* If `CLICOLOR_FORCE` is set or `--color=true` (or `always`) is passed then colors definitely should be drawn.

If colors are neither forced on or off then:

* In CI colors should be drawn (but no progress bars): maybe the script should set --color or maybe we should look at `$CI`.
* If output is piped (i.e. not a tty) then colors should not be drawn. 
* In most unit and integration tests that inspect stdout/stderr it would be easier if colors were _not_ drawn, so that it's easier to match text and so that debug output isn't cluttered by quoted escape sequences. However, some tests might want to match the coloring.

The environment variables probably should be removed when running CLI tests so that the test results aren't affected by whatever happens to be in the environment where they're run.

Perhaps there should be an `Options::colors_enabled` that checks the environment etc. 

## References

* https://bixense.com/clicolors/
* https://docs.rs/clicolors-control/