# Termux Environment Documentation

A technical manual for a three-device development environment: Windows 11 PC, Android PHONE and Android TABLET running Termux.

## Documentation website

The site is built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and deployed to GitHub Pages through GitHub Actions.

## Local preview (Windows PowerShell 7)

Create a Python virtual environment:

~~~powershell
py -m venv .venv
~~~

Install the documentation dependencies into that isolated environment:

~~~powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
~~~

Start the local development server:

~~~powershell
.\.venv\Scripts\mkdocs.exe serve
~~~

Open http://127.0.0.1:8000/ in a browser. Stop the server with Ctrl+C.

Build the static site and treat warnings as errors:

~~~powershell
.\.venv\Scripts\mkdocs.exe build --strict
~~~

The generated website is written to site/, which is excluded by .gitignore.

## GitHub Pages setup

After the documentation pull request is reviewed and merged:

1. Open repository Settings.
2. Open Pages.
3. Under Build and deployment, select GitHub Actions as the source.
4. Check the Actions tab for the deployment workflow.
5. The expected project site URL is https://skwebs.github.io/termux-environment-docs/.

The Pages deployment workflow runs on pushes to main that modify docs/, mkdocs.yml, requirements.txt or the workflow itself. A manual workflow dispatch is also configured.

## Documentation principles

- Distinguish observed device settings from assumptions and design recommendations.
- Keep complete configuration examples with explanations.
- Do not publish device-specific usernames, private IP addresses, SSH trust data or secrets.
- Never commit private keys, passwords, API tokens, .env files or unencrypted private backups.
- Update the relevant chapter when a device configuration changes.

## Repository structure

~~~text
docs/                 Documentation chapters
.github/workflows/    GitHub Pages deployment workflow
mkdocs.yml            MkDocs site configuration
requirements.txt      Python documentation dependencies
~~~

See the documentation home page at docs/index.md.
