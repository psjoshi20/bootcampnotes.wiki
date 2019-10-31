npm commands - 
node package manager

npm run restart

npm install

Github command-->
git: an open source, distributed version-control system
GitHub: a platform for hosting and collaborating on Git repositories
commit: a Git object, a snapshot of your entire repository compressed into a SHA
branch: a lightweight movable pointer to a commit
clone: a local version of a repository, including all commits and branches
remote: a common repository on GitHub that all team member use to exchange their changes
fork: a copy of a repository on GitHub owned by a different user
pull request: a place to compare and discuss the differences introduced on a branch with reviews, comments, integrated
tests, and more
HEAD: representing your current working directory, the HEAD pointer can be moved to different branches, tags, or commits
when using git checkout
G


### To work on docker-
Docker container contains **Postgresql** as database  and **Adminer** as GUI for postgresql.

_Total 2 demons run on Docker_ 

To **start docker** - go to terminal and Run following commands-

cd ~/IOT/IOTstack
docker 
**start** -> docker-compose -f docker-compose-postgres.yml up -d

**shutdown** -> docker-compose -f docker-compose-postgres.yml down

------------

Adminer is a web / Browserbased GUI which uses diff database types.

start web browser 

localhost:8080

system -> PostgreSQL
server-> postgres
Username-> postuser
Username-=postuser
password=postpassword
DB=postdb



## Following config is used as two monitors are being used

To work on big monitor - sudo cp ~/tmp/config_orig.txt /boot/config.txt

To work on small monitor - sudo cp ~/tmp/config_magedok /boot/config.txt

