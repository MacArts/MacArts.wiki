Here are some useful commands if you are working on development for the site:

**Note: Run commands with the following syntax:**
`bundle exec <command>`

| Command                                        | What it does                                     |
|------------------------------------------------|--------------------------------------------------|
| `jekyll serve --livereload --open` | This runs a local dev server.                    |
| `jekyll build`                     | This builds the site into the `_site` directory. |


## Netlify Admin

Some resources:
* [Widgets](https://www.netlifycms.org/docs/widgets) - sets the data type and interface for input fields
* [Collection types](https://www.netlifycms.org/docs/collection-types/) - configuring the actual input fields
* [General configuration options](https://www.netlifycms.org/docs/configuration-options/) for the `config.yml` file


### Local Testing

When configuring the Netlify admin page (`admin/config.yml`), you may want to test it locally. To do so:

1. Add, but **do not commit**, this line to the config file (e.g. above the `collections` key):
```yaml
local_backend: true
```

2. In the root directory of the repo, run this to start a proxy backend:
```bash
npx netlify-cms-proxy-server
```
*npx comes with [node.js](https://nodejs.dev/download/).*

3. Run the site (`bundle exec jekyll serve`)

4. Go to `localhost:4000/admin/` and enter the remote url to the Netlify site. Then, enter the login credentials.

5. You should be able to test your config changes locally without changing the remote repository. Try adding or updating an item.

[Source / relevant link](https://www.netlifycms.org/docs/beta-features/#working-with-a-local-git-repository)
