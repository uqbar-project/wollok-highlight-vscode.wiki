
## Basic installation

- [Visual Studio Code](https://code.visualstudio.com/), always the latest, with the following extensions
  - XML Language Support by Red Hat (redhat.vscode-xml)
  - Badges for Visual Studio Code (idleberg.badges)
  - GitLens — Git supercharged (eamodio.gitlens)
  - TextMate Languages (togusa09.tmlanguage)

## Recommended extra installation

- Using `Fira Code` with Font Ligatures is not a must, but it has fancy arrows. Please see [this link explaining how to install it in VSC](https://medium.com/@qjli/daily-dev-tips-96-visual-studio-code-how-to-enable-this-new-sexy-fira-code-font-89bafbfa245f), and for [Linux SO](https://gist.github.com/nikhita/95f1314f14cf613e78106eb9b89059e1)

![image](https://user-images.githubusercontent.com/4549002/70863462-37e28880-1f27-11ea-90aa-dc1d2c7fc80e.png)

## Settings

```json
{
    "window.zoomLevel": 1,
    "editor.fontFamily": "Fira Code",    
    "editor.fontLigatures": true,
    "editor.tabSize": 2,
}
```

We'll use a **2 character tabsize using spaces**, please set your configuration for all files because if not it will cause a lot of git differences.
