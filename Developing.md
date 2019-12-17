We started using [Iro](https://medium.com/@model_train/creating-universal-syntax-highlighters-with-iro-549501698fd2), a tool for developing syntax highlighters. The result was [this file](https://github.com/uqbar-project/wollok-sublime/blob/master/wollok.iro), saved in another repository which was intended for Sublime 3 editors.

For the second iteration, we decided it was easier to play with VSC extensions directly, since the whole process could be a bit tedious (change iro file, see the changes in a Browser environment, copy textmate solution into this repository, build the extension locally, test it on VSC) and not-so-accurate as working directly with VSC. Besides, there won't be a lot of changes in grammar (just a few words), so we are working just from this repo now. 

### Useful links

- [Visual Studio Code - Syntax Highlight Guide](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide)
- [Building a VSC theme from scratch](https://medium.com/@caludio/how-to-write-a-visual-studio-code-color-theme-from-scratch-7ccb7e5da2aa)
- [Writing a TextMate Grammar - Lessons I learned](https://www.apeth.com/nonblog/stories/textmatebundle.html)
- [TextMate manual](https://macromates.com/textmate/manual/)
- [Regular Expressions Online](https://regexr.com/)

## Future work

After we master in LSP, it could be better to parse a text file and highlight according AST nodes instead of using regular expressions, since certain tokens like variables or parameters can't be detected.
