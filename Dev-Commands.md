Here are some useful commands if you are working on development for the site:

**Note: Run commands with the following syntax:**
`bundle exec <command>`

| Command                                        | What it does                                     |
|------------------------------------------------|--------------------------------------------------|
| `jekyll serve --livereload --open` | This runs a local dev server.                    |
| `jekyll build`                     | This builds the site into the `_site` directory. |


## Installation

How to set up the site for local development. A terminal is required.

### Pre-requisites:
- Git
- `netlify` via [node.js](https://nodejs.org/en/download/) (`npm install -g netlify-cli`)
- [Git LFS](https://git-lfs.github.com/)
- [jekyll](https://jekyllrb.com/docs/installation/)
- [bundler](https://bundler.io/)

### Steps
Clone the repo.

Then, run the following in the terminal in the repo directory:

1. `netlify login` . Use the netlify account credentials.
2. `netlify link` . Select the first option (`use current git remote origin`) unless otherwise instructed. 
3. `netlify lm:install`
4. Refresh environment variables, or re-open the terminal session. 
5. `git lfs fetch origin main`