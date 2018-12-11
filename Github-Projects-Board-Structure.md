This page outlines the configuration of the ZoKrates core github project board.

## Columns
* Product Backlog
* Release Backlog
* In Progress
* To Review
* Complete

## Automation Rules
The following [Automation rules](https://help.github.com/articles/about-automation-for-project-boards/) are implemented:

* Product Backlog uses the following "to do" column preset automation rules
  * Move all newly added issues here
  * Move all reopened issues here

* In Progress uses the following "in progress" column preset automation rules
  * Move all newly opened pull requests here
  * Move all reopened pull requests here

* Complete uses the following "done" column preset automation rules
  * Move all closed issues here
  * Move all merged pull requests here