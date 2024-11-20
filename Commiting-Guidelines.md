
## Committing Guidelines
- Please commit to your particular feature branch and once your feature is complete, 
create a pull request to merge your feature branch into the `dev` branch.
- The `main` branch is only for the finished versions of the project. 
- Please make sure to write a descriptive commit messages.

## Peer Review & Collaboration
_Excerpt from our Project Plan, Chapter 6.5_	
### 6.5.1	Peer Reviews
Every team member should review each other’s code at various stages, especially before merging into the dev branch. This ensures high-quality work and helps catch bugs early. There will be protection set up on the dev branch, where the pull request will need to be opened to squash the changes from feature branches onto the dev. A reviewer or two are then needed to review the piece of feature, tests or documentation written. This aims to ensure members check each other’s work. 
#### Pull Request Guidelines
Once the feature is completed and working, the pull request should be open to put the changes from the feature branch onto the dev branch, so that it can be integrated with the rest of the code.
There should be no added code changes by the reviewer to the feature branch with open pull request. Instead, after you review the code, put your remarks in the pull request comment section and give the maintainer a chance to improve the code according to your suggestions. That aims to avoid conflicts on the feature branches and confusing branch maintainers. 
#### Adherence to the PIP-8 and refactoring
Although it is recommended to keep the code clean at each commit, the code must be clean when opening a pull request. The adherence to PIP-8 should be checked by reviewers too, besides other things. Reviewers should not approve before formatting is fixed by the maintainer. Usage of linters is recommended to automate the formatting on local machine before committing.
Commit cleanups separately & include the “Refactor” in the commit title
The formatting changes across separate pieces of code (e.g., across distinct functions), should be committed together in a separate commit dedicated to the formatting changes only. Naturally, that commit having single responsibility should not introduce any changes other than formatting changes and should include “Refactor – formatting” in the title. The refactoring are changes in the code that do not change how the code works but are “cosmetic”. That will make navigating the commit history easier.
### 6.5.2	Collaborative Troubleshooting
If any member runs into challenges, others can help by pairing up and brainstorming solutions together. 

### 6.5.3	Weekly Check-ins
There is an agreement among the team members that collaboration in person is more engaging and helpful. Therefore, we will aim our weekly check-ins to be in person, but we will not hinder the opportunity for those who cannot attend in person to be able to join online. The team will be prepared to be able to spin-up an online appointment on Teams whenever a person wants to join online or cannot attend. That way everyone’s screen and speech can be shared, recorded, and presented live at the same time. By doing this we want to foster participation to the fullest.
Members must present their progress during the meeting and explain the code they wrote. They should also answer questions patiently and receive feedback.
