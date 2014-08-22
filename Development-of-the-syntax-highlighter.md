## Current implementation

* Uses [`TextChanged`](http://vimhelp.appspot.com/autocmd.txt.html#TextChanged) for detection of buffer changes; this triggers an iteration
* Requires a call to [`Buffer.GetSlice`](http://godoc.org/github.com/myitcv/neovim#Buffer.GetSlice) each iteration
* Writes to a temp file each iteration
* Parses the entire file each iteration
* Always clears matches each iteration
* Uses a number of massive line and column-based patterns, e.g. `match Keyword /\%5l\%1c.\{4\}\|\%3l\%1c.\{4\}/`
* Uses [`Client.Command`](http://godoc.org/github.com/myitcv/neovim#Client.Command) to set matches each iteration

## Future implementation

* Might have the buffer contents (or at least a diff) pushed, instead of requiring the additional call to `Buffer.GetSlice`
* Might not require a write to a temp file
* Might do diff-based parsing
* Will be more efficient in the clearing of matches as required
* Will hopefully use [`matchaddpos()`](http://vimhelp.appspot.com/eval.txt.html#matchaddpos%28%29) or similar for registering matches, again in a differential manner