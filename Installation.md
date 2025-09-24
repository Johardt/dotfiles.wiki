# Installation

You can find a quick-start installation in this repos' [README](https://github.com/Johardt/dotfiles?tab=readme-ov-file#installation).
However, there is quite a lot happening during the installation, and you will probably want to set up your system further after the installation is complete. 
This page will guide you through the installation and post-installation process.

## Post-installation

### Set up SSH signing and authentication with Secretive

Secretive makes it very easy to manage your SSH keys securely. I recommend setting up at least one SSH key for your GitHub account after the installation.  
When you open up Secretive, you can skip the installation instructions. This has all been set up for you already. The only thing you will have to do is create a new key, and copy the public key path. Then, paste that into your ~/.gitconfig.local so that it looks something like this:
```
[user]
  email = your@email.com
  name = Your Name
  signingkey = /Users/user/Library/Containers/com.maxgoedjen.Secretive.SecretAgent/Data/PublicKeys/some-public-key-id.pub
```

Of course you should make your Email match whatever email you use in GitHub, too.  

After that, copy the public key and paste it into two new SSH keys under your GitHub account, one for signing and one for authentication.  
Repeat that process for any accounts or platforms you want to manage SSH keys for.

### Set up SSH signing and authentication with 1Password

Alternatively, you can use 1Passwords SSH-Agent to handle all your SSH keys.  
Follow the [instructions from 1Password](https://developer.1password.com/docs/ssh/agent/) to do so.