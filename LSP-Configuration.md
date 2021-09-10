My Emacs configuration uses the Language Server Protocol to bring many of the powerful features of IDEs to Emacs. There are several packages that I have installed that allow for LSP support within Emacs.

# LSP-Mode
This is the heart of LSP support within my configuration. I find that LSP mode has the largest community and is the easiest language server client available for Emacs

# LSP-Java
This package brings Eclipse.jdt.ls language server support to LSP-Mode. This is it's own package due to the complicated nature of the eclipse.jdt.ls language server. I find that this program works very well and is very much plug and play.

# LSP-Pyright
This package brings the Pyright language server to LSP-Mode. Pyright is an excellent Python language server. This package is once again very plug and play.

# C/C++ Configuration
LSP-Mode comes with support for several C/C++ language servers out of the box. However, none of them have automatic install (yet). The language server that I prefer to use for C/C++ is Clangd. This language server is usually installed with LLVM or Clang on some systems. If not see about installing either a dedicated `clangd` package or `clang-tools-extra` package.

# DAP Mode
DAP is a protocol similar to LSP but for debuggers instead. I have not had the opportunity to play around with the Dap-Mode package very much however, it is a dependency for LSP-Java so it is already installed within my configuration. I plan on learning more about DAP mode in the future as well as hopefully integrating it into my workflow seeing as debugging is one of the few things that I need to leave Emacs for currently. 