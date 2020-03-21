# Testing CI/CD:

 ### Clone the branch Repository :
`git clone -b <branch_name> https://github.com/airavata-courses/Yoda.git`

Clone any of the below branches using the above command:
1. DataModelAPI
1. DataPostProcessorAPI
1. DataRetrivalAPI
1. GatewayServerAPI
1. RealTimeAPI
1. SessionManagement
1. UserInterface
1. UserAPI

If you wish to run all the microservices together, clone the development branch 
<br/>
`git clone -b development https://github.com/airavata-courses/Yoda.git`

### Steps to test the CI/CD pipeline:

- Make minor change to the code.

- Check status of the branch to check if changes were reflected.

`git status`

- Add changes, commit and push to branch

`git add --all`
<br/>
`git commit -m <commit message>`
<br/>
`git push origin <branch_name>`

### Go to [Travis-CI](https://travis-ci.org/github/airavata-courses/Yoda)
Check if new build has been triggered for the same branch with the specified commit message.

### Go to [Docker Hub](https://hub.docker.com) and log in
Credentials for docker hub: `docker ID: teamyoda; password: teamyoda123`
Check whether docker image has been updated for respective branch. 
             
| Branch Name          | Docker Image Name          |
|----------------------|----------------------------|
| DataModelAPI         | teamyoda/datamodel         |
| DataPostProcessorAPI | teamyoda/datapostprocess   |
| DataRetrivalAPI      | teamyoda/dataretrieval     |
| GatewayServerAPI     | teamyoda/gatewayserver     |
| RealTimeAPI          | teamyoda/realtime          |
| SessionManagement    | teamyoda/sessionmanagement |
| UserInterface        | teamyoda/userinterface     |
| UserAPI              | teamyoda/userapi           |

### Go to [Weather App Link](http://149.165.171.52:30000/)
Check if the changes are reflected on application.

### Testing Kubernetes
Contact any of the team members to ssh into the master node to check and edit kubernetes.
<br/>
[Goutham Gopal](http://airavata.slack.com/team/UTPJTP14Z)
<br/>
[Tanvi Thote](http://airavata.slack.com/team/UTRN5LWHG)
<br/>
[Shruti Desai](http://airavata.slack.com/team/UU4FWKAN4)