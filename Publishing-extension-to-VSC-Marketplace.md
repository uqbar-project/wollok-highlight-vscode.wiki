## Pre-requisites

You must have an Azure DevOps account with permission to Uqbar organization. If you haven't any permission, please send an email to fernando.dodino@gmail or nscarcella@gmail.com 

## Instructions

Follow [this instructions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)

### Packaging

If you want to test it locally, you can run

```bash
vsce package
```

This will generate a `.vsix` file that you can install in your Visual Studio Code:

![installingLocally](https://user-images.githubusercontent.com/4549002/70848131-b7028e80-1e4b-11ea-8c92-24c236bbdb34.gif)

### Publishing

We created a publisher named **uqbar** in VSC Marketplace:

https://marketplace.visualstudio.com/manage/publishers/uqbar

Your Azure DevOps account should be a member associated with this publisher (apparently, the best way is to have an outlook account, or you'll get an [invalid domain error](https://stackoverflow.com/questions/56032912/vs-marketplace-add-member-displayes-invalid-domain-error))

Assure `package.json` has the correct version and run

```bash
vsce publish
```

or you can upgrade major, minor or patch version by running

```bash
vsce publish minor
```

which will change `package.json` file automatically. Publishing requires using a PAT (Personal Access Token) from a certain user **which should be member of uqbar publisher in VSC Marketplace**, otherwise you'll get a 403 error message.

More information could be found [here](https://docs.microsoft.com/en-us/visualstudio/extensibility/walkthrough-publishing-a-visual-studio-extension?view=vs-2017)