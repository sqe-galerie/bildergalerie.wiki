# Where should I start?
- If there is any pull request open (= issue in "Review") you can assign yourself as reviewer and do a review
- Select a task in our project backlog from "Current Sprint" and start a feature

# Start a new feature
- [ ] Move corresponding issue to "In Progress" in our project backlog
- [ ] Pull current `develop` branch
- [ ] Create a new branch from current `develop` (!). Consider our branching name agreement: `feature/#<issue-id>/<label>` (e.g `feature/#6/script-reset-databse`)

# During the development process
- [ ] Document decisions (with reason) in the corresponding issue

# Finish a feature
- [ ] If you finish any issue add `Close #<issue-id>` in your commit message. This will close the issue after the commit will be merged on `develop`
- [ ] Create a new pull request to merge your feature branch into `develop` (make sure to choose the project `sqe-galerie/bildergalerie` as base fork and select `develop`)
- [ ] Link the issue in the description of the PR (e.g. `See #<issue-id>`). This allows that the reviewer can directly navigate to the related issue
- [ ] Move the issue to "Review" in our project backlog

# Review
- [ ] Do you understand the meaning of each variable / method name / class?
- [ ] Does the feature work?
- [ ] Do we have unit tests for the feature?
- [ ] Double check usage of the `new` keyword to avoid tightly coupled units
- [ ] ...

# Finish Review
- [ ] Merge pull request
- [ ] Remove source branch
- [ ] Go to the issue and add comment `Closed with PR #<pr-id>` and click "Close issue" -- if the issue isn't already closed via a commit message
- [ ] Delete the feature branch