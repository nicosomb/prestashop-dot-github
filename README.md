# .github
Default community health files

## Publish a module release

`.github/workflows/publish-release.yml` is a reusable workflow for module repositories. When a GitHub release is published, it:

1. checks that the tag matches `$this->version` in the main module file and that `.github/mktp-metadata.json` exists;
2. builds the module with the `build-module-artifact` action (production Composer dependencies, clean-up, `index.php` files);
3. attaches `<module>-<tag>.zip` to the GitHub release;
4. publishes that zip on the PrestaShop Marketplace with [`prestashop/publish-on-marketplace`](https://packagist.org/packages/prestashop/publish-on-marketplace), using the release notes as changelog. Pre-releases stop after step 3.

### Use it in a module

Add `.github/workflows/publish-release.yml` to the module:

```yaml
name: Publish release

on:
  release:
    types: [published]
  workflow_dispatch:
    inputs:
      tag:
        description: 'Tag of an existing release to publish on the Marketplace'
        required: true
        type: string

jobs:
  publish:
    uses: PrestaShop/.github/.github/workflows/publish-release.yml@master
    permissions:
      contents: write
    secrets:
      MARKETPLACE_API_KEY: ${{ secrets.MARKETPLACE_API_KEY }}
    with:
      tag: ${{ inputs.tag }}
```

And `.github/mktp-metadata.json`, with the module's Marketplace product:

```json
{
  "id_product": "22313",
  "technical_name": "ps_banner",
  "display_name": "Banner",
  "channel": "stable",
  "product_type": "module",
  "compatible_from": "8.2.0"
}
```

`id_product` is the module's id on the Marketplace (`https://api.addons.prestashop.com/v2/products/<module>`). `MARKETPLACE_API_KEY` is an organization secret: the repository must have access to it.

### Publish a release that already exists

Run the module's *Publish release* workflow by hand (Actions tab, or `gh workflow run publish-release.yml -R PrestaShop/<module> -f tag=v1.2.3`) to publish an existing release on the Marketplace, for example one released before the module used this workflow:

- the tag must still match the module version and the release must not be a draft;
- if the release already has `<module>-<tag>.zip` or `<module>.zip`, that zip is published as is; otherwise the module is built at the tag and the zip is attached to the release;
- `mktp-metadata.json` and the workflow come from the branch the run starts on (the default branch unless another one is chosen), so the tag itself does not need them.

### A module with its own build

When the module needs more than the `build-module-artifact` action (npm build, for example), build it in a job of the caller and pass the artifact name:

```yaml
jobs:
  build:
    uses: ./.github/workflows/build-release.yml
  publish:
    needs: build
    uses: PrestaShop/.github/.github/workflows/publish-release.yml@master
    permissions:
      contents: write
    secrets:
      MARKETPLACE_API_KEY: ${{ secrets.MARKETPLACE_API_KEY }}
    with:
      tag: ${{ inputs.tag }}
      artifact_name: ${{ github.event.repository.name }}
```

The version in the artifact must match the tag: a run started by hand builds the branch it starts on, so start it from the tag (`--ref v1.2.3`) when the release has no zip yet.

### Inputs

| Input | Default | Use |
| --- | --- | --- |
| `tag` | | Tag of an existing release to publish, for a run started by hand |
| `module_name` | repository name | Technical name of the module, when it differs from the repository name |
| `metadata_path` | `.github/mktp-metadata.json` | Path of the Marketplace metadata file |
| `artifact_name` | | Artifact built by a job of the caller (for a module with its own build), published instead of building the module here. It must hold the module files, at its root or in a folder named after the repository |
| `makefile_rule` | | Makefile rule run before the clean-up |
| `include_hidden_files` | `false` | Keep hidden files in the zip |
| `autoindex_excluded_folders` | | Folders where no `index.php` is generated, separated by commas |
| `marketplace_dry_run` | `false` | Run the Marketplace step without uploading anything |
