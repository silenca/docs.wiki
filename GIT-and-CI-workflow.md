# GIT branches
* DEV 
* STAGE
* PROD

## GIT workflow for developers
### Task
* Checkout from DEV.
* Create task_Y  branch locally (where Y is a number of issue in Cubegg Tracker).
* Do code (commit and push it to the task_Y branch on the repository).
* The developer creates Pull request  task_Y to branch DEV.
* After the review, the Senior developer will make approve of merging.
* The developer merge task_Y with branch DEV on server. Developer makes sure it works on the DEV server.

### STAGE Fix
* Checkout from STAGE branch
* Create stg_fix_Y branch
* Do code
* Push  stage_fix_Y  branch DEV branch. Test the code on DEV server. Make sure it works. 
* Pull request stg_fix_Y  branch to STAGE branch
* After the review, the Senior developer will make approve of merging. Developer makes sure it works on the server. 
* The developer merge dev_Y with branch STAGE on server.

### Hot Fix
![](https://drive.google.com/file/d/1BQwVXURABZg_loRkwOqQ21nmGx6mrpiI/view?usp=sharing)
* Checkout from PROD branch
* Create hotfix_Y branch
* Do code
* Push  hotfix_Y branch to DEV branch. Developer makes sure it works on DEV server. 
* Push  hotfix_Y branch to STAGE branch. 
* Pull request hotfix_Y  branch with STAGE branch.
* After the review, the Senior developer will make approve of merging. Developer makes sure it works on the server.
* Push  hotfix_Y branch PROD branch. 
* Pull request hotfix_Y  branch with PROD branch.
* The Senior developer merge dev_Y with branch STAGE on server.

