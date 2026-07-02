# Trivy SBOM generation issue when using pnpm with devEngines.packageManager 

When you `pnpm init`, it will generate a package.json file that looks like this:

```json
{
  "name": "devengines.packagemanager",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "devEngines": {
    "packageManager": {
      "name": "pnpm",
      "version": "^11.9.0",
      "onFail": "download"
    }
  },
  "type": "module",
  "dependencies": {
    "lodash": "^4.18.1"
  }
}
```

Note that the pnpm version is specified in the `devEngines.packageManager` field
This format seems to cause issues with the Trivy sbom generation. See the sbom.json Trivy produces here: [sbom.json](devEngines.packageManager/sbom.json)
As you can see, the components and dependencies are empty:
```json
{
  "components": [],
  "dependencies": [
    {
      "ref": "ae99d468-13c9-408b-beac-ee3260432585",
      "dependsOn": []
    }
  ]
}
```

## Reproduction steps:
1. run `pnpm init`
2. run `pnpm install lodash`
3. Run `trivy sbom . --output sbom.json`

## Workaround

When you remove the `devEngines.packageManager` field, and specify the pnpm version with the root level `packageManager` field, trivy can generate the [sbom.json](packageManager/sbom.json) correctly again.

```json
{
  "name": "packagemanager",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "packageManager": "pnpm@11.9.0",
  "type": "module",
  "dependencies": {
    "lodash": "^4.18.1"
  }
}
```
