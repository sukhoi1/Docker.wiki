* FROM 
* WORK - current working dur;
* COPY 
* CMD - specifies startup commands;
* RUN - execute command inside intermediate container;
* AS - alias for Docker from stage;


* # escape=`
* SHELL
* ARG - build argument and its default value;
    * ARG ENV_NAME=DEV
    * --build-arg ENV_NAME=TEST
* EXPOSE - make port available in the image;