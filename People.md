Modifying the people information should be as easy as a single commit.

Currently we are using the `dev` branch.

## Steps

### Add your information

The people data is stored in [`/data/people.yaml`](https://github.com/ChicagoHAI/chicagohai.github.io/blob/dev/data/people.yaml). You can add your information to this YAML file under the right section (phd, postdoc, masters and undergrads etc.).

```yaml
- id: john_doe # last-name_first-name is preferred. Use underscore to connect.
  name: John Doe
  homepage: https://chicagohai.github.io/ # Optional. Omit the key-value pair if you don't have one.
```

If you are using VSCode, this file should have an auto type check.

### Add your avatar

The avatars are stored in [`/assets/images/people`](https://github.com/ChicagoHAI/chicagohai.github.io/blob/dev/asset/images/people). Crop your avatar to 1x1 ratio (the size doesn't matter) and **rename it to your id** you set in the `people.yaml` file. You can use JPG or PNG format. Put your avatar inside the folder.

### Commit and push

Commit the changes above to the git repo and push it to the remote server on GitHub. A push will trigger GitHub Actions to build the website. You can check the progress on the [Workflows log page](https://github.com/ChicagoHAI/chicagohai.github.io/actions/workflows/build.yml). After it's done, GitHub Pages will [automatically deploy it](https://github.com/ChicagoHAI/chicagohai.github.io/actions/workflows/pages/pages-build-deployment). Wait for some time and then refresh the homepage, and it's done. You may need to manually clear the cache.