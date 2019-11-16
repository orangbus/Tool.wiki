## docker别名
```
# vim ~/.bashrc
# Docker
alias cls="clear && ls"
alias RM='rm -rf'
alias dc='docker-compose'
alias dca='dc up -d nginx phpmyadmin'
alias dcps='docker-compose ps'
alias dcres='docker-compose restart && dcps'
alias dcn='docker-compose restart nginx && scps'
alias dcd='dc down'
```