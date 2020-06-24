# Requirements
In order to use this repository and make changes to it, you will need [basic git knowledge](https://git-scm.com/book/en/v2) and the following tools installed locally:
* [git](https://git-scm.com/)
* [openjdk 11+](https://adoptopenjdk.net/) or [java 11+](https://www.oracle.com/java/technologies/javase-downloads.html)

# Cloning
When starting to use the repository, you will need to clone the repository and install the git-hook. This can be done by running the InstallHooks.sh script in the tools directory. This will make sure the ReSerialize script checks all changed ontology files and also abort if the commit is done against the master-branch.

# Working with the repository
After cloning the repository, you can view the master-branch. All changes need to be applied to a seperate-branch, since directly committing to master-branch is not allowed.

```plantuml
start
:Create new branch;
repeat :Apply changes locally;
:Commit and push changes;
if (there is no pull-request) then (yes)
:Create pull-request;
else (no)
endif
:Review;
note left
Other person reviews the changes
end note
repeat while (Changes required) is (yes)
-> no;
:Merge pull-request;
stop
```

