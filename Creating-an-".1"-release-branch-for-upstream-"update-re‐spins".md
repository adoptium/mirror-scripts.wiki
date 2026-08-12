## Introduction

This Adoptium mirrors upstream Skara openjdk repos directly to the "master" branch on this mirror.

The "dev" branch is the merge of the lastest upstream HEAD, merged with the "Adoptium patches".

The "release" branch is the merge of the upstream "build tags" in chronological order, merged with the "Adoptium patches", and then tagged with "jdk-a.b.c+d_adopt".

Adoptium Release builds build from these "_adopt" tags, ie.the latest upstream build tag merged with "Adoptium patches".

## **Problem:** When a subsequent non-chronological upstream ".1" "update re-spin" occurs, no _adopt tag for this is created, as it is not chronoglically created from the upstream HEAD, but from the GA tag that is being "updated/re-spinned".

### Resolution
The resolution depends on how upstream perform the "update" in terms of git branching & tagging. The usual method is to create a new "update" branch, which is branched from the previous "-ga", they tag this branch point with a "+0" tag for the update release version.

Use the following command to examine the upstream git repository to check the branching and tags:
```
git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --all
```

**Important: If the "+0" branch point for the new upstream release branch is NOT a matching "_adopt" tagged build, then "STOP" and re-evaluate this process, as it means we don't have a matching Adoptium mirror point with patches to branch from.**

### Assuming the "+0" branch point tag and new upstream <update release> branch branches from the "+0" commit, and it matches an existing "_adopt" mirror tag

Branch the "+0" branch point "\_adopt" release mirror tag, to a new branch called "release_\<update version\>", then merge the upstream update release branch build tag into this new mirror branch and tag with "_adopt". As follows as an example:

**Note: To perform these changes you will require "write" access to the Adoptium mirror to push the new branch.**

**Example: Say jdk-17.0.20-ga is being "updated with a monthly CSPU" as a new release jdk-17.0.20.1-ga (build tag: jdk-17.0.20.1+1)**

Determine the matching "_adopt" mirror tag for the previous jdk-17.0.20-ga release, ie."jdk-17.0.20+8_adopt"

**Important:** Check the Adoptium mirror jobs are all "green", and resolve if not : https://ci.adoptium.net/view/git-mirrors/job/git-mirrors/job/adoptium/

```
git clone git@github.com:adoptium/jdk17u.git
cd jdk17u
git checkout -b release_jdk17.0.20.1 jdk-17.0.20+8_adopt
git merge -m"Merging jdk-17.0.20.1+1 into release_jdk17.0.20.1" jdk-17.0.20.1+1
git tag -a "jdk-17.0.20.1+1_adopt" -m "Merged jdk-17.0.20.1+1 into release_jdk17.0.20.1"
git push --tags origin release_jdk17.0.20.1
```
