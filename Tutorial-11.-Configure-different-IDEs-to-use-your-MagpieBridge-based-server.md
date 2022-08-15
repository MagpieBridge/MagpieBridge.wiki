This tutorial shows how to configure your MagpieBridge-based server (or any java-based server) for different IDEs. 
When you use MagpieBridge, the server you built is usually a jar file. Let's call it `YOUR_SERVER.jar`. 
The command to launch the server is simply `java -jar YOUR_SERVER.jar`. Surely `YOUR_SERVER.jar` can be followed by arguments if there is any. 

## VS Code 
Tested version for this tutorial is VS Code 1.33.1.
You should have built a VS Code extension file such as `YOUR_SERVER.vsix` which is a wrapper of the `YOUR_SERVER.jar` file. Read [this tutorial](https://github.com/MagpieBridge/MagpieBridge/wiki/Tutorial-2.-Display-any-results-in-IDEs-with-MagpieBridge) to understand how to build such an extension. 
- Select in VS Code `Extensions >> Install from VSIX...` and choose `YOUR_SERVER.vsix` to install the extension.
- Restart VS Code and open a project to test. 
- Select `VS Code >> View >> Problems` to see the errors reported by your server.

## Eclipse 
Tested version for this tutorial is Eclipse Photon Release 4.8.0
- Install lsp4e - http://download.eclipse.org/lsp4e/releases/latest/ in Eclipse
- Create new External Tools Configuration in `Èclipse >> Run >> External Tools >> External Tools Configuration`as in the following screenshot with the name `RunMagpieServer`
   - Set up `Main >> Location`: `PATH/TO/JAVA8JDK/bin/java`
   - Set up `Main >> Arguments` for java: `-jar PATH/TO/YOUR_SERVER.jar` 
![Eclipse External Tools Configuration](https://github.com/MagpieBridge/MagpieBridge/blob/develop/doc/eclipse.png)
- Configure Eclipse to run `RunMagpieServer` as a language server for language X.
   - Open `Eclipse >> Window >> Preferences >> Language Servers`
   - Click `add >> Text >> X Source File >> Program >> RunMagpieServer >> OK` 
   - If you dont find `X Source File`, then add it by yourself in Eclipse : 
`Preference - > Language server - >  click a small link called content-types - >  add new content type and file associations` 

## IntelliJ/Android Studio
- Install the [IntelliJLSP](https://github.com/MagpieBridge/IntelliJLSP) plugin by following the instructions in README.md. 
- Configure the server as shown in the following screenshot.
![IntelliJ Configuration](https://github.com/MagpieBridge/MagpieBridge/blob/develop/doc/intelliJ2.PNG)


## Sublime Text
Tested version for this tutorial is Sublime Text 3.2.1.
- Install LSP support for Sulbime Text: open the command palette by selecting `Preferences >> Package Control` and type `Install Package`, then select `LSP`.
- Open `LSP.sublime-settings--User` by selecting `Preferences >> Package Settings >> LSP >> Settings`. You will see two setting files opened, the one in right panel with the name `LSP.sublime-seetings--User` is the one you need to configure.
Paste the following lines into the setting file. Change the paths `PATH/TO/JAVA8JDK/bin/java`,  `PATH/TO/YOUR_SERVER.jar` to your local paths. Save the file.
The following lines launches the YOUR_SERVER.jar for analysing Java code with Java.
```
{
  "clients": {
    "YOUR_SERVER": {
    "command": ["PATH/TO/JAVA8JDk/bin/java","-jar", "PATH/TO/YOUR_SERVER.jar"], 
    "enabled": true,
    "languageId": "java",
    "scopes": ["source.java"],
    "syntaxes": ["Packages/Java/Java.sublime-syntax"], 
    }
  }
}
```
An example for `LSP.sublime-settings` file can be seen from [here](https://github.com/MagpieBridge/CryptoLSPDemo/blob/master/doc/LSP.sublime-settings).
- Restart Sublime Text and open a project to test.

## Emacs
Make sure you have installed [Emacs](https://www.gnu.org/software/emacs/download.html). Tested version for this tutorial is GNU Emacs 26.3.

- Edit [Emacs initialization file](https://www.gnu.org/software/emacs/manual/html_node/emacs/Init-File.html) --- `.emacs` by adding the following lines. Change the paths `PATH/TO/JAVA8JDK/bin/java`,  `PATH/TO/YOUR_SERVER.jar` to your local paths. 
The following lines (1)install the Emacs [eglot](https://github.com/joaotavora/eglot) LSP Client support from [MELPA](https://melpa.org/#/eglot) with Emacs the built-in package manager (You can install with the command `M-x package-install`<kbd>ENTER</kbd> `eglot` <kbd>ENTER</kbd> alternatively). (2)launch the your server with Java.

```
;; load emacs 24's package system. Add MELPA repository.
(when (>= emacs-major-version 24)
  (require 'package)
  (add-to-list
   'package-archives
   ;; '("melpa" . "http://stable.melpa.org/packages/") ; many packages won't show if using stable
   '("melpa" . "http://melpa.milkbox.net/packages/")
   t))
(package-initialize)
(package-install 'eglot)
(require 'eglot)
(add-hook 'java-mode-hook 'eglot-ensure) 
(add-to-list 'eglot-server-programs '(java-mode . ("PATH/TO/JAVA8JDK/bin/java" "-jar" "ATH/TO/YOUR_SERVER.jar")))

```
An example for `.emacs` file can be seen from [here](https://github.com/MagpieBridge/CryptoLSPDemo/blob/master/doc/.emacs).

## Vim 
Make sure you have installed [Vim](https://www.vim.org/download.php). Tested version for this tutorial is Vim 8.0.
- Make sure you have intalled `vim-plug` for Vim following the instructions from https://github.com/junegunn/vim-plug. Install `async.vim` and `vim-lsp` with the command `PlugInstall`.
- Edit Vim setting file `.vimrc` by adding the following lines. 
Change the paths `PATH/TO/JAVA8JDK/bin/java`,  `PATH/TO/YOUR_SERVER.jar` to your local paths. 
The following lines (1) define a vim plugin section with two plugins `async.vim` and `vim-lsp`. (2)launch the your server with Java.

```
call plug#begin('~/.vim/plugged')

Plug 'prabirshrestha/async.vim'
Plug 'prabirshrestha/vim-lsp'

call plug#end()


au User lsp_setup call lsp#register_server({
        \ 'name': 'YOUR_SERVER',
        \ 'cmd': {server_info->['PATH/TO/JAVA8JDK/bin/java', '-jar', 'PATH/TO/YOUR_SERVER.jar']},
        \ 'whitelist': ['java'],
        \ })
	
let g:lsp_log_verbose = 1
let g:lsp_log_file = expand('~/vim-lsp.log') 
```
An example for `.vimrc` file can be seen from [here](https://github.com/MagpieBridge/CryptoLSPDemo/blob/master/doc/.vimrc).



