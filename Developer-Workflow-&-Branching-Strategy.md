Hi Developers, 

As discussed we will be using the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), which means that you as a developer will have assigned feature on which you work and as you develop it, you will be using a branch dedicated to that feature's development. We have separate feature branches for each feature and we integrate them onto the `dev` (short of development) branch as soon as they are relatively contained, they need to be modular and not modify variables from its outer scope (unless justified) just so that if multiple people put the code in same scope it does not just execute, but execute only when called (if that makes sense 🤔).

### Example
That means that if you are responsible for working on a GUI (Graphical User Interface) and as you develop make changes to the code, you commit them to the branch dedicated to GUI development. Once your feature (or its part/version) is ready and tested, you open a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) in the GitHub web interface (it might also be possible from the GitHub app). You then need to ask someone from the team to approve your code (you can assign reviewers in the Pull Request interface on GitHub). You might want to first present and explain to to your teammates on a meeting ;) That just aims that people read each other's code.

## Releases 🚀
The final part are releases. As you might've noticed, we need to present our alpha release somewhere near the the mid of the project timeline. 
#### Alpha release?
> Alpha Releases: The Initial Testing Phase
> This early testing stage is crucial as it permits developers to perform comprehensive checks in a controlled environment. While the software might be incomplete and missing some features, the **essential functionality should be operational**.

Once it is almost time for the alpha release we need to integrate the functioning parts of the app into a working version with essential functionality. We should have this in mind when planning and prioritise the progress on the right functionalities before the alpha release deadline!

Then a person responsible for releases integrates the changes people put out onto the `dev` branch into `main`. The intermediate release branches might be used before release to prepare it to be in the presentational stage while the rest of development of the app is ongoing and changes being integrated onto `dev` so do not be surprised if there are some release branches appearing sometimes. This only aims to "separate" development paths at certain points and crucial changes to the app that happen in release branches will be integrated back.