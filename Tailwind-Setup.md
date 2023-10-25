# Tailwind Setup
The following document will describe and show the correct steps to set up Tailwind.

***
## Verification NVM

First make sure that the `nvm` is installed. To check, run the following command: 
```
nvm --version
```
For more information regarding the installation of `nvm` visit https://github.com/silvertrek-capstone/silverpi/wiki/Software-Installations#nvm--node.

Sidenote:
If using Git Bash and `nvm` is not working regardless of the installation, one might need to verify `/.bashrc`.
Make sure to have the following code in `/.bashrc` file.

```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads NVM
```

## Installation
For more detailed reference, use the following: https://tailwindui.com/documentation.

As well as for Tailwind CSS : https://tailwindcss.com/docs/installation.
1. Make sure that the latest Tailwind is being used:
```
npm install tailwindcss@latest
```
## Using React
Tailwind UI for React depends on:
* [Headless UI](https://headlessui.com/) - to power all of the interactive behavior
* [Heroicons](https://heroicons.com/) - for icons

Add the libraries:
```
npm install @headlessui/react @heroicons/react
```
