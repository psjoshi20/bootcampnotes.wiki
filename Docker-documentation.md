_This is a log of commands I did to run Docker on Mac under my login_.


### Step 1
You see command prompt after opening **Terminal** 

Type following command -

Shrikant-iMac:~ psjoshi20$ _docker image_


Shrikant-iMac:~ psjoshi20$ docker run mynodenpm echo "hello"
hello
Shrikant-iMac:~ psjoshi20$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                    NAMES
1959601f7b18        mynodenpm           "bash"              5 weeks ago         Up 10 minutes       0.0.0.0:3000->3000/tcp   my_node_npm
Shrikant-iMac:~ psjoshi20$ pwd
/Users/psjoshi20
Shrikant-iMac:~ psjoshi20$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS                          PORTS                    NAMES
ac53944d91d6        mynodenpm           "echo hello"             About a minute ago   Exited (0) About a minute ago                            dazzling_swanson
78191acbcfb5        mynodenpm           "echo 'hello from my…"   3 weeks ago          Exited (0) 3 weeks ago                                   elated_leavitt
236cd3e4cab1        mynodenpm           "node"                   3 weeks ago          Exited (0) 3 weeks ago                                   nervous_swanson
17b0613c70a0        mynodenpm           "echo 'hello from my…"   3 weeks ago          Exited (0) 3 weeks ago                                   sweet_euler
2a9dd01ae947        mynodenpm           "node"                   3 weeks ago          Exited (0) 3 weeks ago                                   hardcore_rhodes
99f909113745        hello-world         "/hello"                 3 weeks ago          Exited (0) 3 weeks ago                                   friendly_greider
1959601f7b18        mynodenpm           "bash"                   5 weeks ago          Up 10 minutes                   0.0.0.0:3000->3000/tcp   my_node_npm
4e7c9156eeac        2ca708c1c9cc        "/bin/sh -c 'mkdir /…"   5 weeks ago          Exited (1) 5 weeks ago                                   exciting_shockley
6ba7358facc9        2ca708c1c9cc        "/bin/sh -c 'mkdir /…"   5 weeks ago          Exited (1) 5 weeks ago                                   exciting_johnson
Shrikant-iMac:~ psjoshi20$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                    NAMES
1959601f7b18        mynodenpm           "bash"              5 weeks ago         Up 10 minutes       0.0.0.0:3000->3000/tcp   my_node_npm
Shrikant-iMac:~ psjoshi20$ docker restart mynodenpm
Error response from daemon: No such container: mynodenpm
Shrikant-iMac:~ psjoshi20$ docker restart my_node_npm

my_node_npm
Shrikant-iMac:~ psjoshi20$ 
Shrikant-iMac:~ psjoshi20$ ls
Appjscopy.txt			myG99js2.txt
Applications			myG99js3.txt
Desktop				myG99jsarray.txt
Devasunltd			mycss
Documents			mycss-1
Downloads			myjs1.js
Library				mynodenpm.bash
Movies				nodejs
Music				proj
Pictures			stepbystep-webapp-react.txt
Public				tmp
VirtualBox VMs			todolist
docker				w3csstemplet.txt
index.html			webstyle1
Shrikant-iMac:~ psjoshi20$ docker attach my_node_npm
root@1959601f7b18:/home/psjoshi20# npm run start
