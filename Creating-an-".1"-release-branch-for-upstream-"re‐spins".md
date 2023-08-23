## Introduction

This Adoptium mirrors upstream Skara openjdk repos directly to the "master" branch on this mirror.

The "dev" branch is the merge of the lastest upstream HEAD, merged with the "Adoptium patches".

The "release" branch is the merge of the upstream "build tags" in chronological order, merged with the "Adoptium patches", and then tagged with "jdk-a.b.c+d_adopt".

Adoptium Release builds build from these "_adopt" tags, ie.the latest upstream build tag merged with "Adoptium patches".

## **Problem:** When a subsequent non-chronological upstream ".1" "re-spin" occurs, no _adopt tag for is created, as it is not chronoglically created from the upstream HEAD, but from the GA tag that is being "re-spinned".

### Resolution
To resolve this we need to create a new Adoptium mirror "release_<respin version>" branch, which is a branch from the upstream re-spin tag.




