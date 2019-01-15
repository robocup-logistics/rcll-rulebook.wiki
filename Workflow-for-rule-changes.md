# Workflow for rule changes
This page summarizes the workflow for changing the rules of the competition.

## How to create a new change proposal
1. [Create a branch](https://help.github.com/articles/creating-and-deleting-branches-within-your-repository/) for your proposal (starting from `master`)
1. [Write up and commit](https://help.github.com/articles/adding-a-file-to-a-repository-using-the-command-line/) the proposed changes. [Push your branch](https://help.github.com/articles/pushing-to-a-remote/) to the rulebook repository.
1. Once you think your proposal is ready to be reviewed, [create a Pull Request](https://help.github.com/articles/creating-a-pull-request/).
1. Wait for feedback from TC members and adapt your changes accordingly by updating the branch (if you agree with the feedback)
1. If you think the proposal should be voted on, add the label [`vote-in-progress`](https://github.com/robocup-logistics/rcll-rulebook/labels/vote-in-progress). By default, voting remains open for 14 days.
1. Wait for TC members to vote, [merge the pull request](https://help.github.com/articles/merging-a-pull-request/) if the change was accepted

## Giving feedback on a change proposal
1. Check out [all open change proposals](https://github.com/robocup-logistics/rcll-rulebook/pulls?q=is%3Aopen+is%3Apr)
1. Comment on any proposal as you wish
1. If you want to give more detailed feedback, [review the pull request](https://help.github.com/articles/about-pull-request-reviews/). You should accept a pull request if the proposed changes are clear and free of errors.

## Voting on change proposals
1. [Check out all proposals with the vote-in-progress label](https://github.com/robocup-logistics/rcll-rulebook/pulls?q=is%3Aopen+label%3Avote-in-progress+is%3Apr)
1. If you agree with a proposal, comment with `+1`. If you disagree, comment with `-1`. Otherwise, you can comment with `+0` to indicate abstention.

## Voting System
1. Votes are counted at the end of the voting period, which is 14 days unless requested otherwise by a TC member.
1. A proposal is accepted or rejected by simple majority (disregarding abstentions).
1. If a proposal is neither accepted nor rejected within the voting period, voting is extended until a simple majority has been reached.
1. There is no quorum.