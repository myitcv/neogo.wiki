## Current implementation

* Uses an `autocmd` with [`TextChanged`](http://vimhelp.appspot.com/autocmd.txt.html#TextChanged) and `TextChangedI`  to `send_event` on buffer changes; this triggers an iteration
* `neovim-go` receives the event and makes a call to [`Buffer.GetSlice`](http://godoc.org/github.com/myitcv/neovim#Buffer.GetSlice) to get the entire buffer contents
* The buffer contents are written to a temp file
* Parses the entire temp file into an AST
* Walk the AST to generate syntax highlights positions, a quad of `{type, line, col, len}`
* Calculate which positions to keep, which to add and which to delete
* To add a new syntax highlight position, make a call to [`Client.Eval`](http://godoc.org/github.com/myitcv/neovim#Client.Eval) with `matchadd('<TYPE>', '\%<LINE>l\%<COL>c\_.\{<LEN>\}')` taking values from the position quad
* To remove a syntax highlight position, 
* Uses a number of massive line and column-based patterns, e.g. `match Keyword /\%5l\%1c.\{4\}\|\%3l\%1c.\{4\}/`
* Uses [`Client.Command`](http://godoc.org/github.com/myitcv/neovim#Client.Command) to set matches each iteration

## Future implementation

* Have the buffer contents (or at least a delta) pushed, instead of requiring the additional call to `Buffer.GetSlice`
* Do not require a write to a temp file
* Delta-based parsing
* More efficient in the clearing of matches as required
* Use [`matchaddpos()`](http://vimhelp.appspot.com/eval.txt.html#matchaddpos%28%29) or similar for registering matches, again in a differential manner - first needs to be merged into Neovim