# Software Setups

Below are instructions for installing the software used for both editing and using the software in this project

---

## Git Bash
Git bash is a really great terminal for interacting with your system using a unix based system (instead of powershell or cmd, which can be quite different)
- Go to the following link: https://git-scm.com/downloads
- Click "Windows", then, click "Click here to download"
- Run the executable downloaded, and just click next until installed

---
## Vscode
VSCode is awesome, and will be what we will be using to do all our development.
- Go to the following link: https://code.visualstudio.com/
- Install for windows
- Run the downloaded file to install
### Git Bash as default
- In VSCode, hit **CTRL + `** to open the integrated terminal
- The integrated terminal is a sweet way to use the terminal without having to have multiple windows open at once.
- To set to default, open the integrated terminal, and find the chevron down icon, located next to the name of the currently open terminal (likely powershell)
    - Click the arrow, then click "Select default profile"
    - On the drop down, select "Git Bash"
- Use Git Bash for all terminal usage.

---

## NVM & Node
Nvm, or Node version manager, is used to manage node versions, and is probably the best way to use node and npm in windows.

Instructions found here: https://medium.com/@iam_vinojan/how-to-install-node-js-and-npm-using-node-version-manager-nvm-143165b16ce1

Do the following:
1. Check if there is a file named ".bashrc" at your home directory `cd` & `ls`. If not, run the below
```bash
touch ~/.bashrc
```
2. Run the following
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
```
3. Wait for it to finish, close and reopen your terminal
4. Run the following to install the latest lts version of node and npm
```bash
nvm install --lts
```
5. Verify your node and npm versions with
```bash
node -v
```
```bash
npm -v
```