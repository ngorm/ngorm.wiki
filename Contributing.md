Like all other Go projects. Following good Go practices is not an option. Before submitting Code is it recomended to run `gofmt`, `golint`, `govet` and any other tool necessary to ensure the quality of the code is good.

This can be automatically checked with modern text editors. I personally use neovim with `vim-go` plugin you can check my `nvimrc` [here](https://github.com/gernest/dotfiles/blob/master/nvimrc), I also use vscode and ngorm comes with some sane default workspace configuration meaning if you use vscode you can just open this project and start haking on it. These are some of the plugins which I have installed on my vscode.

- `code-spell-checker ` helps with spell checking 
- `go` for golang development make sure all tools are installed


Prelequisites
 
- The latest version of Go. I'm using go1.8`
- Postgresql for testing with postgres driver