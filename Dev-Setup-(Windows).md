## One-Time Setup

### Cloning the repository
Open up Powershell as an Administrator, and type the following commands:

```
cd ~
mkdir ~/workspace
cd ~/workspace && git clone https://github.com/degen-academy/pictionary.git
```

Explanation:
The repository is where we we host our code. This is how we're going to collaborate, like a google docs but for code.

### Installing a package manager
Follow the instructions to [install chocolatey, a windows package manager](https://chocolatey.org/install), and then run the following commands:
```
choco install -y git vscode
choco install -y nodejs yarn
```

Description:
This is basically a much more streamlined way of telling you "go to this webpage, go through the installation wizard, etc." We're going to be installing the following packages:
* git - our version control software, how we're going to make commits and add things to github
* vscode - our code editor, you can use any you want but vscode's typescript integration is very nice, and I have some nice workspace settings here as well
* nodejs - our javascript runtime environment, how we're able to run our javascript code on our computer without a browser
* yarn - our package management for our javascript libraries, in other words how we're able to manage external libraries


### Installing app dependencies
```
cd js-app
yarn install
```

Description:
This will install all of our application dependencies locally.

## Start Developing on your app
`yarn start`

And that's it! Your browser should open `localhost:3000` and you'll see any changes you make to `App.tsx`.
