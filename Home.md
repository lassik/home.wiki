Setup on a new computer:

    origin="git@github.com:lassik/home.git"
    origin="https://github.com/lassik/home.git"
    git clone --bare "$origin" "$HOME/.config/home.git"
    git --work-tree="$HOME" --git-dir="$HOME/.config/home.git" config --local status.showUntrackedFiles no
    git --work-tree="$HOME" --git-dir="$HOME/.config/home.git" checkout

Explained at https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/