npm commands - 
node package manager

npm run restart

npm install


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

