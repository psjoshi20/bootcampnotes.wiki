_This is a log of commands I did to run Docker on Mac under my login_.

### Step1
You see command prompt after opening **Terminal** 

Type following command -

**Shrikant-iMac**:~ psjoshi20$ _docker image_

**Shrikant-iMac**:~ _psjoshi20$ docker ps_ -- This command gives list of running containers

The following output will be displayed on screen 

_CONTAINER ID ->1959601f7b18_

_IMAGE  NAMES mynodenpm_

_PORTS  0.0.0.0:3000->3000/tcp_

_Container Name -my_node_npm_

   

**Shrikant-iMac:~ psjoshi20**$ **docker restart my_node_npm**

**Shrikant-iMac:~ psjoshi20**$ **docker attach my_node_npm**

_docker attach_ command gives us a **comand promt**. 

This command prompts indicates that we are in Docker .

### step2
go to the directory **ptech1** by following path

r**oot@1959601f7b18:/home/psjoshi20/react1/ptech1

### step3

Now start **npm run start** command to start nodejs .


**root@1959601f7b18:/home/psjoshi20**# _npm run start_

