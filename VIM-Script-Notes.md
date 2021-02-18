Vim script variable naming convention:
* Use `:help <prefix>:var` to get help in vim
* `g:var` : global variable
* `l:var` : local variable, the `l:` prefix is optional, local to function
* `s:var` : script variable, vim script visability
* `a:var` : argument variable, check `:help` for special meaning of `a:0`, `a:1, a:2, ...`, `a:000`
* `v:var` : vim predefined variable

