## Who is a collaborator?

Collaborators are those who have been granted write access to the main repository of a project, in this case CoolProp/CoolProp. This repository will be referred to as **upstream** in this document.

You might want to know [[how a collaborator is different from a contributor|Contributors-vs-Collaborators]]. The **Collaborator Workflow** is used primarily for the following:

* Merging **contributor** branches into **upstream/master** and/or **upstream/release** branches.
* Creating **upstream/development** branches.
* Tagging released versions within **master** and **release** branches.

If you are not a CoolProp Collaborator, you will want to use the [[Contributor|Contributing:-git-development-workflow]] workflow.

## Branching Model
### Merging topic branches
* Topic branches **must** merge into the **master** branch.
* Merging a topic branch puts it into the _next_ release, that is the next release created from **master** and/or the next patch release created from a specific **release** branch.

### Steps
Add remote repo for contributor/collaborator, if necessary (only needs to be done once per collaborator):

```bash
$ git remote add _bobuser_ https://github.com/_bobuser_/CoolProp.git
```

`Fetch` remote:

```bash
$ git fetch _bobuser_
```

Merge **topic branch** into **master**:

```bash
$ git checkout master
Switched to branch 'master'
$ git merge --no-ff _bobuser_/topic-13
Updating ea1b82a..05e9557
(Summary of changes)
$ git push upstream master
```

The `--no-ff` flag causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward. This avoids losing information about the historical existence of a topic branch and groups together all commits that together added the topic.

## Release branches

Releases are coordinated among the core development team and come in three flavors:
* Major
* Minor
* Patch

The release process involves creating an official Github Release (including tags, change summaries, etc.) as well as tagging a new release version on the binary repository on SourceForge.  This process is documented in the [Release Checklist](https://www.coolprop.org/develop/release.html)

## Tagging a Release  

Releases are tagged with a version according to the standard convention of **Major.Minor.Patch**.  Depending on the release changelog, the release will be tagged appropriately with all qualifiers (alpha, dev, ...) from the version number.

## Any Other Branches Worth Mentioning

**coverity_scan**: New code can be added to the coverity_scan branch so that code changes can be tested against a number of standard compilers.  This does not happen automatically but needs a manual trigger.

## Testing a User's Pull Request

It may be necessary to fetch another user's pull request branch locally for testing purposes before merging.  There are great instructions for this located in the ProjectPorcupine Wiki in [How to Test a Pull Request](https://github.com/TeamPorcupine/ProjectPorcupine/wiki/How-to-Test-a-Pull-Request) (rather than reproducing the instructions here).

## Linear

Linear is a Project/Issue management system that collaborators are starting to use to track internal issues, feature projects, and behind the scenes architecture work; keeping these kinds of issues out of the public facing GitHub Issues.

- **Need a Linear account?** Contact Ian and get assigned to the CoolProp Linear Team for CoolProp maintainers.

- **Why Linear?** 
   - Linear can be accessed through the Web interface at https://Linear.com.
   - The app for Windows, OSX, and iOS provide all of the Web functionality and more.  In fact, the app looks very much like the Claude Desktop app.
   - CoolProp issues can be created as independent stand-alone issues, or as part of a "Project" (Several projects are already defined).
   - Referencing CoolProp issues in a PR automatically change the issue's status in Linear based on the status of the PR, very much like the GitHub issue numbers.
      - New issues are unassigned and show up with a status of `Backlog`
      - When a PR is opened to CoolProp/CoolProp, referencing the Issue number (COO-###) it moves to `In Progress`
      - When a PR states that is `Closes COO-###", the issue is `Done` when the PR is merged
   - Issues can be broken down into sub-issues to have Agents work through them one at a time, testing each step before moving on to the next.
   - AI agents, like Claude, interact extremely well with Linear through their built-in Linear MCP connectors.  They can read issues to get the goal and intent of an effort, create issues, and break a task down into component parts as sub-issues. In the process of working on an issue, other out-of-scope issues may be discovered and the agent can create new `backlog` issues to that they are tracked and not forgotten.
   - Issues can be claimed by members of the CoolProp Team so that collaborators know which backlog items are already being worked by another team member, avoiding duplication of effot.
   - Projects can be created that may consist of many issues/tasks that each have their own sub-issues/steps for careful implementation and testing along the way.

- **How to attach a Linear issue to an existing (user created) Issue?**
   - Simply name the GitHub issue number (e.g. #3256) in the Linear issue.  If using an agent, have the agent create the Linear issue tied to a user Issue on GitHub.  The closing PR can then state that it Closes COO_<###> and Closes #3256 to close the Linear issue and the GitHub Issue at the same time.
   > **WARNING:** See Linear account limits section below and weigh the benefits of carrying a mirrored issue in Linear.

- **How to keep them in sync with the main repository?**
   - You don't.  Linear does not have a database that is committed to the repo like Beads did.  It is tied to GitHub only through its references to issue and PR numbers.  This was the source of confusion with Beads and part of the reason to switch to Linear. 
   - If using an Agent, a Linear issue can always be tied to the GitHub issue number.

- **How to address Linear issues with AI agents and create pull requests to close them?**
   - Simply give the agent the Linear COO-<number> to be worked on and let the agent take it from there.

- **So Which Issues go where?  Isn't Linear redundant?**
   - No, there is a segregation of issues between GitHub and Linear.
   - **GitHub Issues:** Users will still post issues on GitHub, since they don't have access to Linear.  These issues are beneficial to users to be able to see other issues that are open or have been addressed before they post their own issue.  Ask the question, `"If a user/contributor is filing an issue, would seeing this existing issue help them?"`   For example:
      - A fluid model is returning strange values for viscosity
      - A specific state property call does not converge for a specific fluid
      - A user is having trouble compiling a wrapper per the docs instructioons
   - **Linear Issues:** Think of Linear issues more as Projects, Tasks, and Task steps to help guide behind the scenes feature implementations, or large refactoring projects, or other infrastructure modifications.  There are projects/tasks that really don't belong on the public GitHub site as "issues", warning the users of a potential problem with the code.  At some point these are efforts that need to be announced to the user community, but they don't need to be drug through the development effort.  Ask the question, `"Does this issue/project (with agent sub-issues/steps) help the user or just add clutter to the GitHub Issues, obscuring real user Issues on GitHub?"` For example:
      - Addition of a new backend or a new feature that doesn't address an issue per se.
      - Refactoring the code to a new C++ standard
      - Changing or fixing CI or CMake behavior to improve automation and efficiency
      - Working on new, more robust two-phase solvers 
   - Segregating issues in this way will keep user encountered issues/problems and their resolutions on GitHub and Collaborator/Maintainer development efforts private and keep them from cluttering up the GitHub Issues list.  GitHub issues should only be duplicated as a Linear Project/Issue if a more involved restructuring effort, solver model, or feature is required to solve the GitHub issue.

<br>

  > **LINEAR ACCOUNT LIMITS**
  > CoolProp uses a free Linear Account.  Paid plans are pricey (~10 per user per month).  This limits the maintainer's team to 250 *active* issues **Total**.  Even issues marked `Done` count against this *active* issues limit.  Exercise discernment before arbitrarily opening a Linear issue.
  > - `Done` issues are archived after they are 30-days old per the team settings, so they will hang around for a while after being completed.
  > - Archived issues do not count against the 250-Issue usage limit.
  > - Archived issues can still be viewed and even restored as an *active* issue if further work needs to be continued.
  > - Linear has removed the ability to *manually* archive (because users were abusing this feature instead of deleting unwanted issues)
  > - If a Linear issue is superseded, overcome by events, or determined not to be real --> Delete it!  Do not mark it as `Done` or `Canceled`. 
  > - Active issues that haven't been completed, canceled, or updated in 6 months will be marked as `Cancelled`.  These will still count against the *active* issue limit and should be cleaned up periodically, making a determination if they are still valid and worth keeping, or just deleting.