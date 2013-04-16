Generally, a PDF viewer with auto reload feature should work with vim-latex-live-preview. Here is a list of PDF viewers that are known to work with vim-latex-live-preview. **Built-in** means vim-latex-live-preview would detect the pdf viewer automatically and choose it for you without your configuration. The detecting order is first `evince` and then `okular`. Feel free to add any new pdf viewers that work for you.

[Evince](http://projects.gnome.org/evince/) (Built-in): `let g:livepreview_previewer = 'evince'`

[Okular](http://okular.kde.org/) (Built-in): `let g:livepreview_previewer = 'okular'`