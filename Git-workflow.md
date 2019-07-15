# Git workflow

The repository has two permanent branches called ```master``` and ```develop```. 
The ```master``` branch contains the state that is live and released. 
The ```develop``` branch contains the current development state of the project and should be ahead of the ```master```. To develop a new feature you should branch out from ```develop``` and create a feature branch. If the the feature is finished you should merge the branch back into ```develop```.
The state of ```develop``` is being merged into master if the state of ```develop``` is ready to be released.
For more info read: [A successful git branching model](https://nvie.com/posts/a-successful-git-branching-model/)