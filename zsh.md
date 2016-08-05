oh-my-zsh is used as the default configuration to ZSH.

Because [.zshrc](https://github.com/krisleech/ansible-desktop/blob/master/templates/zshrc) is managed by this project there is an additional file `.zshrc.local` which is created but never overwritten in which you can place configuration you wish to keep outside of version control. For example you might set env var's with passwords.

