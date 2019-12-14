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

```bash
vsce login # or vsce create-publisher
vsce publish minor # this will create a new tag in git repository
```

## Troubleshooting

### Access Denied while publishing

```bash
vsce publish
Personal Access Token for publisher 'uqbar': *********************

ERROR  Access Denied: Fernando Dodino needs the following permission(s)
on the resource /uqbar to perform this action: View user permissions on a resource
```

Please refer to [this StackOverflow article](https://stackoverflow.com/questions/53991377/why-every-time-i-try-to-enter-my-publisher-name-my-npm-says-i-need-to-view-user)


