# @internal/plugin-scaffolder-backend-module-file-utils

The file-utils module for [@backstage/plugin-scaffolder-backend](https://www.npmjs.com/package/@backstage/plugin-scaffolder-backend).

_This plugin was created through the Backstage CLI_
# scaffolder-backend-module-file-utils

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
