# Standards

* There are many processes in a software project, some of which are made a lot easier and more efficient if done following some basic standards.
* From writing software, to agile & trello, code reviews, and more.

## Trello

### Columns

**Project Plan**: Large scale planning for the project, things like scope, risks, objectives, etc (not used much)

**Use Cases**: Scenarios for usage cases that the final product must have.

**Backlog**: Todos that we will eventually need to do. Once we need to do them, move to "Todo" and set a member (or members) to the card

**Todo**: Current sprint cards that the team is currently doing, cards should follow a standard template, and be moved to "Todo/Issues - Complete" when completed

**Issues**: Bugs and issues found in the software, these should include steps for reproducing, as well as a description of the issue. Cards should follow a standard template, and be moved to "Todo/Issues - Complete" when completed

**Todo/Issues - Complete**: Where Todos and Issues go when completed.

**Tasks**: Tasks for the Silvertrek team to do. - Move to "Tasks - Done" when completed

**Tasks - Done**: Where tasks go when completed.

**Templates**: Trello has the ability to add templates, store them here.

### Creating Cards
New issues and todos should use the template cards for todo or issue

### Moving Cards
When a card is finished, set its status to "Done" and move to Complete

## Software

### New Branches
When creating a new branch, the name should be named in the following format:
```
silver_[id]
```
ID is the number found in the url when the trello card is open

### Merging Code
* Code changes should be pushed to a branch, and then a pull request made to main.
* PRs name should match the branch name
* PR should link to the trello card
* Branches need to be approved by another team member before being merged in
* **Important**: Do not merge other peoples code, if asked to approve, just review the code changes and leave the merging to the developers discretion


### Code Reviews
When a large scale change is made, it should be reviewed at more depth then just an approval. The following should occur:
* The developer and another team member should get in call
* All the changes should be looked through by both members
* Changes should be explained by the developer
* If issues are found, they should be fixed before merging in and completing
* If no issues found, approve PR and merge.

### Eslint
When eslint is installed, put it here