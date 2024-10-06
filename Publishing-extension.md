# VSC Marketplace

## Pre-requisites

- You must have an Azure DevOps account with permission to Uqbar organization (if you don't have access, ask [dodain](fernando.dodino@gmail.com) or [elRasta](nahuel.palumbo@gmail.com))
- Set a personal access token (see below)
- You need to change the version in `package.json`
- You need to add changes for the new version in `CHANGELOG.md`

## Personal Access Token generation

If you enter [Azure DevOps page](https://dev.azure.com/uqbar/_usersSettings/tokens) you can regenerate the Personal Access Token for Uqbar. Once you generate the token, copy and save it safely because you will no longer able to see it.

![image](https://github.com/uqbar-project/wollok-lsp-ide/assets/4549002/5579ca1a-e939-4839-84a9-0569bb4b9260)

## Instructions

Follow [this instructions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension). TL;DR, run this command on the root folder of this project:

```bash
npm i -g @vscode/vsce
vsce package
```

After packaging the *.vsix, you must publish it in VSC marketplace.

## Manually install a new version

If you want to publish a new version of an existing extension, 

- Go to [Uqbar marketplace page](https://marketplace.visualstudio.com/manage/publishers/uqbar)
- click on `...` at the right of the extension opening a contextual menu
- then click on `Update`,
- attach VSIX file
- click on Upload

![publishMarketplace2](https://github.com/uqbar-project/wollok-highlight-vscode/assets/4549002/22150c6d-309e-492d-af96-7384addaf8f2)

More information could be found [here](https://docs.microsoft.com/en-us/visualstudio/extensibility/walkthrough-publishing-a-visual-studio-extension?view=vs-2017)

# Open VSX

We also publish .vsix file in https://open-vsx.org/extension/uqbar/wollok-highlight.

In order to update the file, you can go to `uqbar` namespace in open-vsx. Follow instructions in [this page](https://github.com/EclipseFdn/open-vsx.org/wiki/Publishing-Extensions).