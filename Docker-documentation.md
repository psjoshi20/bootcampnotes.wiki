_This is a log of commands I did to run Docker on Mac under my login_.


### Step 1
You see command prompt after opening **Terminal** 

Type following command -

Shrikant-iMac:~ psjoshi20$ _docker image_





Shrikant-iMac:~ psjoshi20$ docker ps

CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                    NAMES
1959601f7b18        mynodenpm           "bash"              5 weeks ago         Up 10 minutes       0.0.0.0:3000->3000/tcp   my_node_npm

Shrikant-iMac:~ psjoshi20$ docker restart my_node_npm

Shrikant-iMac:~ psjoshi20$ docker attach my_node_npm

root@1959601f7b18:/home/psjoshi20# npm run start
