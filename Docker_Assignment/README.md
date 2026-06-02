# Building a Dockerfile -- Assignment Instructions:

Your goal for this assignment is to build a working docker image.

1. For this file you will work from the `docker/Dockerfile`. Do not change the name or location of this file.
2. Create a new branch to work from for this assignment.
3. Add to this file so it uses a base image and installs your desired packages.
4. You can develop this locally/on your own computer or on github.com/here.
5. When you are ready to test the Dockerfile build, open a pull request with the branch you created.
6. You will see a test called `Docker Assignment Eval` begin running on this branch.
7. This evaluation test, a GitHub Action (GHA), will comment on your open PR whether your docker image builds successfully or not.
8. Keep working on your Docker image using the troubleshooting strategies we discussed in the Containers for Scientists course.
9. Should your image build successfully, you will be given a validation code.
10. Copy this code and paste it in your Coursera Graded Assignment.
11. Submit your quiz! If you got a real code it should work and you will get credit for this work!

----

## Intro

There are too many ways in wich you can user Docker for creating a developement environment.  
For this project, I plan to use Python and Jupyter for creating a basic data science environment.  
I could be using a python environment, may be with venv, UV or Poestry (among others) although, for reproducibility, scalability and because it's a good alternative for isolation, I'm going to use Docker.

## The Docker image

Regarding Jupyter Lab or Jupyter notebook, there are available images with the stack needed, so I wouldn't need to reinvent the wheel. But, for this particular case, I picked the [python:3.12-slim](https://hub.docker.com/layers/library/python/3.12-slim/images/sha256-830fcc8e47160de613b719d172d24c1ef24d26c02a2d802c53d9e262cab78077) as a base image. I prefer using that image for installing packages on the top. It is ligthweight (41.19 MB) and it offers the basics stuff I need. 
   

## The libraries

### Without package manager
The first way I use is installing the libraries directly, without using any python virtual environment or package manager. The main reasons:  
- a container offers isolation and it is for default an environment it self
- as I won't need to have different environments inside my docker container, 
- to keep it simpler 

### Using UV for dependencies

...

## Container execution

### Steps for this project

building the image:
```bash
docker build . -t dockertest -f Docker_Assignment/docker/Dockerfile
```
- "." as the conext directory. 
- Being inside that folder, using "-f" especify the Dockerfile full path. 
- With "-t", name the new image.


Running the container:
```bash
docker run --rm -it -p 8889:8888 dockertest:latest
```

- with "--rm" you remove previous container and recreate it
- "-it": not necessary, but usefull for debugging in console. Could be "-d" for example.
- "-p": specifies the container port (second one) and the host port (first one).

*Warning*
Avoid using using "bash" when using "-it" parameter. This won't let you access to jupyter web interface, beacuse the container will interpret you are trying to use the bash console, not initializing the Jupyter server.

If you want to get inside the container, you can use (after  "docker run ..."):
```bash
docker exec-it dockertest:latest bash
```

 To access the container, in a web browser navigate to:

 - [without token](http://localhost:8889/lab)
 - [with token]( localhost:8889/lab?token=my-token)



### Some alternatives

#### Straight method

Using the basic notebook image:

```bash
docker pull jupyter/base-notebook
```
As detailed in the [Docker Stack documentation](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html), this image adds base Jupyter Applications like JupyterLab, Jupyter Notebook, JupyterHu

```bash
docker run --rm -p 8889:8888 quay.io/jupyter/base-notebook start-notebook.py --NotebookApp.token='my-token'
```
