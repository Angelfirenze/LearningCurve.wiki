Git configurations for Any New Machines:

[user/email]

    git config user.name

    git config user.email    

[global/catalogue]    

    git config --global --list

    cat ~/.gitconfig

[core]

    autocrlf { -carriage -return -line -feed } = input

[color]

    ui = true

[push]

    default = simple
    [b]code:[b] git config --global push.default simple

[pull]

    rebase = true

[rerere]

    enabled = true

[alias]

    s = status -s
    lg = log --oneline --decorate --all --graph
    g = grep --break --heading --line-number

[filter: media]
    
    clean = git-media-clean %f
    



    