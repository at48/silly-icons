# How to Contribute / Voice your opinions!

This document covers how to contribute and voice your opinions.

## I don't like how an icon looks!

Open an issue. If it is an objectively bad icon (i.e. bad contrast, too small, unclear, plain ugly, ugly colour scheme, etc.) I'll consider redesigning it. And if I don't want to/don't have time to, you can just make a fork of the repository and make your *own* awesome icons using [Paint.NET](https://paint.net/), since the extension licensing allows for it!

## You missed my favourite obscure file extension!

Open an issue. If you'd like, contribute an image for it, too!

## I wanna contribute icon(s) that doesn't already exist!

1. Make a fork of the repo and make a branch for your change.
2. Put new file icons in `icons/` and folder icons in the appropriate directory under `icons/folders/`.
3. Save final icon as PNG. Don't replace existing icons.
4. Add or update the matching entry in `themes/silly-icons.json`.
5. Open a pull request and explain which file types or folders the icon should cover.

## Registering an icon

File icons are registered under `iconDefinitions` and assigned in `fileExtensions`, `fileNames`, or `languageIds` inside `themes/silly-icons.json`.

Folder icons are registered under `iconDefinitions` and assigned in both `folderNames` and `folderNamesExpanded`, so the folder has matching closed and open forms.

Before opening a pull request, validate the theme:

```ps1
node -e "const fs=require('fs'),path=require('path'); const p=JSON.parse(fs.readFileSync('themes/silly-icons.json','utf8')); let missing=[]; for(const [name,def] of Object.entries(p.iconDefinitions)){const file=path.resolve('themes',def.iconPath); if(!fs.existsSync(file)) missing.push([name,def.iconPath]);} if(missing.length){console.error(missing);process.exit(1)} console.log('Theme JSON is valid and all icon paths exist.')"
```

## I wanna build my branch/fork into a VSIX file that can be applied and used in VSCode!

Open the directory with the package.json and license stuff using Powershell and type:

```ps1
npx.cmd @vscode/vsce package
```

This creates a `.vsix` package in the project folder. Install it with **Extensions > ... > Install from VSIX...** to test it locally.

And please test things to make sure they look, not objectively utter garbage, before opening an issue!