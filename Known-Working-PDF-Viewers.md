Generally, a PDF viewer with auto reload feature should work with vim-latex-live-preview. That is, when the pdf file opened by the viewer changes, the viewer can update it automatically. Here is a list of PDF viewers that are known to work (or partially work) with vim-latex-live-preview. **Built-in** means vim-latex-live-preview would detect the pdf viewer automatically and choose it for you without your extra configuration. The detecting order is first `evince` and then `okular`. Feel free to add any new pdf viewers that work for you.

- [Evince](http://projects.gnome.org/evince/) (Built-in): `let g:livepreview_previewer = 'evince'`
  - On OS X: Evince 3 or later from MacPorts works
- [Okular](http://okular.kde.org/) (Built-in): `let g:livepreview_previewer = 'okular'`
- [Skim](http://skim-app.sourceforge.net/) (doesn't work well when the pdf file updates too frequently): `let g:livepreview_previewer = 'open -a Skim'`