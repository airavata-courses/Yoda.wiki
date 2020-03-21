## Setting up Yoda Weather Dashboard from scratch

### Before you start with the scripts

**Steps to replicate an ubuntu work environment**
- Run an ubuntu dockerized container by executing the following command:
`docker run -it --name=kube_setup ubuntu:latest`. This should land you inside the docker container.
- To restart the container after exiting, do the following:
 - `docker start kube_setup`
 - `docker exec -it kube_setup /bin/bash`
- Install the dependencies required to run openstream commands.
 - Dependencies include: openssh-client, nano, python2.7, pip, ansible
 - Follow these commands: [Pre-Openstack](https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/730234884/Installing+the+Openstack+clients+on+Linux)

**Prerequisite Steps**
- Login into https://iu.jetstream-cloud.org/auth/login/ and ensure your allocation is TG-CCR*****43.
- Download the TG-CCR180043-openrc v3 file.
- Follow the steps in the [Openstack initial setup](https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/35913730/OpenStack+command+line)
  1. Complete the initial 3 group of steps -> security group, network, ssh-key and connect it with openstack.
  2. Keep the ssh-key private and public keys for later use.
  3. Keep in handy the names given to the security group, network, router etc.

### Setup new VM's in Jetstream

1. Clone the automated files from `git clone -b AutoSetup https://github.com/airavata-courses/Yoda.git`
2. Place your openrc.sh file, public and private keys in git cloned folder
3. cd automation/shellScripts
4. run 'source preProcess.sh' (Windows user can use git bash and run preProcess.sh) and follow the instructions given on terminal (names should be provided properly)
5. Store the master and workers IP procured after running the above command.

### Setup Kubernetes master and slave config in the created VM's

1. Add the stored master and workers ip address to the Kubernetes/hosts file, where specified and ensure the user is set to 'ubuntu'.

2. Set the full path for private ssh key for 'ansible_ssh_private_key_file=' in automation/kubernetes/hosts file.

3. Replace the path for the public key in the last line in automation/kubernetes/initial.yml file.

4. run 'bash ansible.sh' for Mac or 'source ansible.sh' for Linux.

5. After the above command is executed, your Kubernetes cluster should be created and you can verify that by using the below command: 
`ssh -i <--sshKeyName--> ubuntu@your.ip.number.here(use VM ip)`

**To verify that the kubernetes setup has occured succesfully, please ssh into the master node and type `kubectl get nodes`**

The above command should list the 3 nodes created by the script with the status ready.

Once you have verified that the cluster is setup, up and running, now we move to Setting up the project in the nodes.

### Steps to setup Yoda Dashboard in master.
1. ssh into the master node as before.
2. copy or create all files inside **deployment** folder to master node.
3. Run the deploy.sh file from within the master node. This should recursively install all the necessary components automatically.
4. You can check the status of the nodes created by running `kubectl get po` and verify that pods are created for each microservice and user interface and are running succesfully.


> After running all the above commands successfully , you should be able to use the dashboard app at:
`<master-ip:<30000>`.

Enjoy the app!



Generated script in collaborated with [**Milan Chheta**](https://github.com/milanchheta)


