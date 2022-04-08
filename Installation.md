How to set up the site for local development. A terminal is required.

## Pre-requisites:
- Git
- `netlify` via [node.js](https://nodejs.org/en/download/) (`npm install -g netlify-cli`)
- [Git LFS](https://git-lfs.github.com/)
- [ruby](https://www.ruby-lang.org/en/)
- [bundler](https://bundler.io/) via `gem install bundler` (requires ruby)

## Steps

0. Install the above tools. 

Ensure that `netlify-cli` was properly installed by checking if `netlify` and `git-credential-netlify[.exe]` are in your path:
- `where netlify`, `where git-credential-netlify` in Command Prompt
- `gcm netlify`, `gcm git-credential-netlify` in PowerShell

<details>
  <summary>If they are not:</summary>

- Refresh your console session (environment variables have updated)
- Check if the following files exist. On Windows:
    - `C:\Users\username\AppData\Roaming\npm\netlify`
    - `C:\Users\username\AppData\Roaming\netlify\Config\helper\bin\git-credential-netlify.exe`
- Add their containing directories to your path. On Windows:
    - `C:\Users\username\AppData\Roaming\npm`
    - `C:\Users\username\AppData\Roaming\netlify\Config\helper\bin`
- Temporarily add the following to your git config file:
  ```
  [credential]
    helper = ""

  [credential]
    helper = netlify
  ```
  This may also be in the form of an `[include]` section with a path to something like the following (example from Windows: `C:/Users/username/AppData/Roaming/netlify/Config/helper/git-config`. That file should contain the above lines. 
  This should be permanently added to the *local* git config file once the repo has been cloned.

- Consult [this](https://github.com/netlify/netlify-credential-helper) for alternate installation methods. 
</details>

Afterwards, run the following in the terminal in the repo directory:

1. `netlify lm:install`
2. Refresh environment variables, or re-open the terminal session. 
3. `netlify login` . Use the netlify account credentials given (not your own). 
4. Clone the repo with command-line git
5. `netlify link` . Select the first option (`use current git remote origin`) unless otherwise instructed. 
6. `git lfs fetch origin main`
7. `bundle install`

Check that the site can be run locally with `bundle exec jekyll serve`.
