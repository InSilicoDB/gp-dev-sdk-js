# GP Dev SDK for JavaScript

Small JavaScript SDK for the GenePlaza developer API.

## Development

```bash
yarn install
yarn lint
yarn test
```

## Notes

`querySNPGenotypesFromFile()` supports `.gen.zip`, `id_<datasetId>.vcf.zip` and `.vcf.gz` dataset files, in that order of preference.

## Publish

```bash
git commit -m "<msg>"
npm version <major|minor|patch>
npm publish
```
