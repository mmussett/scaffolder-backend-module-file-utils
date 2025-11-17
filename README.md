# @internal/plugin-scaffolder-backend-module-file-utils

# Intro
Welcome to the file-utils scaffolder actions.

This contains a collection of actions to use in scaffolder templates:


# Installing:

From your Backstage root directory

```
cd plugins
git clone https://github.com/mmussett/scaffolder-backend-module-file-utils
```

Modify packages/backend/src/index.ts

```
// file-utils
backend.add(import('@internal/plugin-scaffolder-backend-module-file-utils'));
backend.start();
```

Modify packages/backend/packages.json dependencies

```
"@internal/plugin-scaffolder-backend-module-file-utils": "workspace:^",
```


# Actions:

* listDirectories
* makeDirectory
* readFile
* readfileAndMatch
* regexMatch
* writeFile
