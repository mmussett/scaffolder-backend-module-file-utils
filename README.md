# @internal/plugin-scaffolder-backend-module-file-utils

# Intro
Welcome to the file-utils scaffolder actions.

This contains a collection of actions to use in scaffolder templates.


# Installing:

1. From your Backstage root directory:

```
cd plugins
git clone https://github.com/mmussett/scaffolder-backend-module-file-utils
```

2. Modify packages/backend/src/index.ts, add the following lines to the bottom:

```
// file-utils
backend.add(import('@internal/plugin-scaffolder-backend-module-file-utils'));
backend.start();
```

3. Modify packages/backend/packages.json dependencies. Scroll to the dependencies section and add the following:
   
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
