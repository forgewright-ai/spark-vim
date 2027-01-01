# Changelog

## 1.0.3

- The prompt reads `sk> `, the name the program has now. Your key opens it as
  before, and every command and setting keeps its name.

## 1.0.2

- A summary-shaped rewrite is shown, not spliced: words without a ?
  ("summarize this") that come back at less than half of a text past
  600 characters land in the pane, the file untouched -- an answer
  wearing a rewrite's clothes must not destroy the text it answers
  about. The infobar teaches the grammar: a question starts with ?.

## 1.0.1

- The `spark: thinking` notice names the size -- `spark: thinking --
  6142 characters` -- the same fact the reader plugins' pulse shows;
  the editor stays non-blocking, so the line is still, not animated.

## 1.0.0

- spark in vim, spark-micro's whole shape under one key: the `spark> `
  prompt (complete at the cursor, rewrite the selection or the file, `?`
  asks in a pane, `??` goes on in its thread, `ledger [clear]`), the pane
  keys (q, Enter to a quote, a applies code, d declines to the ledger),
  and the splice safety -- an answer whose text moved meanwhile opens in
  a pane instead of being spliced over the wrong place.
- Everything is one call to `spark edit` with the text on stdin: the
  filetype, the basename and the about-hint travel as hints, the path
  never does; the plugin speaks no HTTP and sees no token.
- Legacy vimscript on vim 8.2's `+job`/`+channel`; the pty test
  (`tests/vim_pty.py`) drives a real vim against a stub spark,
  spark-micro's cases ported whole; CI runs it on Ubuntu, Arch and macOS.
