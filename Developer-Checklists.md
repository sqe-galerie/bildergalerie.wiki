# Where should I start?
- If there is any pull request open (= issue in "Review") you can assign yourself as reviewer and do a review
- Select a task in our project backlog from "Current Sprint" and start a feature

# Start a new feature
- [ ] Move corresponding issue to "In Progress" in our project backlog
- [ ] Pull current `develop` branch
- [ ] Create a new branch from current `develop` (!). Consider our branching name agreement: `feature/<label>` (e.g `feature/script-reset-databse`)

# During the development process
- [ ] Document decisions (with reason) in the corresponding issue
- [ ] If you find any bug concerning you current feature take care about it and fix the bug!
- [ ] If you find any bug which does not respect your current feature at least create [a new bug issue](https://github.com/sqe-galerie/bildergalerie/issues/new)

# Finish a feature
- [ ] Create a new pull request to merge your feature branch into `develop` (make sure to choose the project `sqe-galerie/bildergalerie` as base fork and select `develop`)
- [ ] Link the issue in the description of the PR (e.g. `See #<issue-id>`). This allows that the reviewer can directly navigate to the related issue
- [ ] Move the issue to "Review" in our project backlog

# Review
- [ ] Are all criteria of our Definition of Done fulfilled?
- [ ] Do you understand the meaning of each variable / method name / class?
- [ ] Does the feature work?
- [ ] Do we have unit tests for the feature?
- [ ] Double check usage of the `new` keyword to avoid tightly coupled units
- [ ] Check if the types of the method parameters and especially the return values are specified in the php doc comment
- [ ] Double check if the type `mixed` is really necessary as php doc type specification or if it can be replaced by a concrete type
- [ ] ...

# Finish Review
- [ ] Merge pull request
- [ ] Append "Closes #<issue-id>" to the merge commit message
- [ ] Delete the feature branch