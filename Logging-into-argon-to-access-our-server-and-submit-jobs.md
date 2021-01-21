# Introduction to our HPC Argon

"Argon" is our high performance computer (HPC) that allows us to run software using clusters of computers linked together. This allows us to have access to a much more powerful computer than we could afford to have for each individual in the lab. Nevertheless each of us has access to it!

Others use this resource as well, so think of argon as a community of scientists using a community of computers. Learning the expectations for use is part of being a good citizen in the local HPC community:)
* How common is it for neuroimaging labs to utilize HPCs?  It's becoming more common. For an overview of different lab computing models for neuroimaging or computing intensive work generally, see [here](http://www.russpoldrack.org/2019/12/computing-models-for-neuroimaging-lab.html).

## Argon resources:
* [argon usage wiki](https://hpc.uiowa.edu/)
* Apply for access to argon [here](https://hpc.uiowa.edu/user-services/apply-account)

## Steps to log in:
1. If you're off campus, you'll need to be logged into VPN
2. It's often helpful at first to also have our lss server (://itf-rs-store15.hpc.uiowa.edu/vosslabhpc/)mapped to your local drive. This allows you to see the filesystem you're accessing through argon in the terminal.
3. On your local computer, open a shell terminal 
4. At prompt, type `ssh hawkid@argon.hpc.uiowa.edu`
  * two-stage security step
  * information & links about argon usage
5. Get to know where you are by typing `pwd` to see present working directory and `ls` to list contents of the directory
6. Access our server by going to `/Shared/vosslabhpc/`: type/paste `cd /Shared/vosslabhpc/`

You can now run software on data stored on our server, using the computing power of the hpc! But before you can do that, you need to learn a little more about how software is run on a computing cluster. Because it's a shared community, it works differently than running software interactively on your local computer. The basic components you need are (1) concept of a "job" submission, which is submitting what you want to do in a shell script to the cluster, and (2) having commands in that shell script specify parameters of how much computing power you need, who to contact when issues come up, and having the commands access software you need even though they're running inside the cluster ecosystem.

# Jobs:



