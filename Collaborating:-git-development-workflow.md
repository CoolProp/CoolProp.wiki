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

The `–no-ff` flag causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward. This avoids losing information about the historical existence of a topic branch and groups together all commits that together added the topic.

## Release branches

Releases are coordinated among the core development team and come in three flavors:
* Major
* Minor
* Patch

The release process involves creating an official Github Release (including tags, change summaries, etc.) as well as tagging a new release version on the binary repository on SourceForge.  This process is documented in the [Release Checklist](https://www.coolprop.org/develop/release.html)

## Tagging a Release  

Releases are tagged with a version according to the standard convention of **Major.Minor.Patch**.  Depending on the release changelog, the release will be tagged appropriately with all qualifiers (alpha, dev, ...) from the version number.

## Any Other Branches Worth Mentioning

**coverity_scan**: New merges are automatically added to the coverity_scan branch so that code changes can be tested automatically against a number of standard compilers.  This should be an automatic process at this point.

## Testing a User's Pull Request

It may be necessary to fetch another user's pull request branch locally for testing purposes before merging.  There are great instructions for this located in the ProjectPorcupine Wiki in [How to Test a Pull Request](https://github.com/TeamPorcupine/ProjectPorcupine/wiki/How-to-Test-a-Pull-Request) (rather than reproducing the instructions here).

## Beads

Need a section here on Beads for collaborators (Core Team):
- What are Beads?
- How to create issues as Beads?
- How to attach a Bead to an existing (user created) Issue?
- How to keep them in sync with the main repository?
- How to address Beads with AI agents and create pull requests to close them?

