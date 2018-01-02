_This is a rough draft of the proposal and review process for FAQs and exemplars, to be updated as we develop the process alongside our first set of FAQs and exemplars. Feedback and suggestions for refining this process are welcome!_

We welcome contribution at _all_ levels. To make it easy to "dive in", we have organized this document in increasing order of workload from the contributor's perspective. This document describes the mechanics of *how* to contribute to the guidelines. See the [[Style Guide]] for a description of *what* the guidelines should look like.

The Transparent Statistics Guidelines are organized into *topics* (e.g., "Effect Size"). Each *topic* contains an *FAQ* on that topic and one or more *exemplars*.


# Commenting on or suggesting changes to an existing topic

We welcome any sort of feedback on the existing topics. The easiest way to "dive in" is to open an [issue](https://github.com/transparentstats/guidelines/issues) on Github, comment on an existing issue, or [comment on a pull request](https://help.github.com/articles/commenting-on-a-pull-request/). We value feedback, so if you are not sure where to send your feedback, open an issue!


# Proposing minor changes to an existing topic

Minor changes are those that do not need broader review. These might be minor changes to style or formatting for clarity, but should not be substantial changes to content. They may also include adding a citation to an existing statement that does not change the content of the statement (merely gives it more support).

To propose minor changes to an existing topic:

1. Make those changes on your own branch or fork.

2. Make a pull request to merge those changes onto `master`.

3. Pull request is accepted by a core member (this may be the same person who is making the minor change).


# Proposing major changes to an existing topic

Major changes are any that change meaning or add new content (e.g. a new exemplar in an existing topic).

1. **Create initial changes in RMarkdown/git.** New content/modifications should be created on your own branch or fork.

2. **Open pull request to track review.** Authors create a pull request to merge their changes onto the `master` branch. The pull request should be titled something like *Changes to [topic] topic: [X, Y, Z]* and have the **review** label, and should have two reviewers with subject matter expertise who were not involved in the creation of the new content assigned to it. This checklist should be the contents of the first comment in the pull request:

    ```
    - [ ] First review by another community member *with* subject matter expertise
        - [ ] Testing not necessary
    - [ ] Second review by another community member *with* subject matter expertise
        - [ ] Testing not necessary
    - [ ] Check & fix coding style
    - [ ] First test by another community member *without* subject matter expertise
    - [ ] Second test by another community member *without* subject matter expertise
    ```

    Coding style: see [[Style-Guide]]

4. **Update pull request as review proceeds.** As the above checklist is completed, the initial comment should be edited to tick those boxes like so:

    ```
    - [x] First review by another community member *with* subject matter expertise
        - [ ] Testing not necessary
    - [ ] Second review by another community member *with* subject matter expertise
        - [ ] Testing not necessary
    - [ ] Check & fix coding style
    - [ ] First test by another community member *without* subject matter expertise
    - [ ] Second test by another community member *without* subject matter expertise
    ```

    If the new content is of a type that does not require testing, during the first two steps of review, a reviewer can check their corresponding "Testing not necessary" box. If both such boxes are checked, the last two steps (testing) can be skipped. In general, all new exemplars should be tested, but other types of changes (e.g. new FAQ content) may not require testing. This is indicated by checking those boxes and striking out the test steps:

    ```
    - [x] First review by another community member *with* subject matter expertise
        - [x] Testing not necessary
    - [x] Second review by another community member *with* subject matter expertise
        - [x] Testing not necessary
    - [ ] Check & fix coding style
    - [ ] ~~First test by another community member *without* subject matter expertise~~
    - [ ] ~~Second test by another community member *without* subject matter expertise~~
    ```

    All comments and discussion about the topic should be made on this pull request so that everyone involved in the review is notified and so that relevant comments and changes are documented.

5. **Accept request to merge new content onto master.** Once the above reviews are complete and all boxes checked (or struck out), the pull request is accepted by a [guidelines-core](https://github.com/orgs/transparentstats/teams/guidelines-core/members) member who is *not* one of the primary topic authors.


# Developing a new topic

To develop a new topic:

1. **Create Google docs initial version.** FAQ started in Google docs and developed among initial authors.
Place each FAQ as one file in the [FAQ folder on the shared Google Drive](https://drive.google.com/drive/folders/0B8SF-zy_7oe9aGd3LUNQNnlOUUE)

2. **Port to markdown/git.** Once developed to a point where broader feedback is desired or once there are no more edits and comments for 5 days, FAQ is ported to Markdown in a separate branch or fork of the main github repo (see the [[Style Guide]] for how to name related FAQ and exemplar files). All work on that topic will be conducted on that branch (*not* master) until it has passed initial review. If all initial authors of the topic have access to the main repo, one suggested approach is to create a branch on the main repo named after the topic. Otherwise, it may be necessary to either request access to the main repo or create a fork on a separate repo and give all desired authors access there.

3. **Open pull request to track review.** Authors create a pull request to merge the topic branch onto the master branch. The pull request should be titled *First version of [topic] topic* and have the **review** label, and should have two reviewers with subject matter expertise who were not involved in the creation of the topic assigned to it. This checklist should be the contents of the first comment in the pull request:

    ```
    - [ ] First review by another community member *with* subject matter expertise
    - [ ] Second review by another community member *with* subject matter expertise
    - [ ] Check & fix coding style
    - [ ] First test by another community member *without* subject matter expertise
    - [ ] Second test by another community member *without* subject matter expertise
    ```

4. **Update pull request as review proceeds.** As the above checklist is completed, the initial comment should be edited to tick those boxes like so:

    ```
    - [x] First review by another community member *with* subject matter expertise
    - [ ] Second review by another community member *with* subject matter expertise
    - [ ] Check & fix coding style
    - [ ] First test by another community member *without* subject matter expertise
    - [ ] Second test by another community member *without* subject matter expertise
    ```

    Coding style: see [[Style-Guide]]

    All comments and discussion about the topic should be made on this pull request so that everyone involved in the review is notified and so that relevant comments and changes are documented.

5. **Accept request to merge topic onto master.** Once the above reviews are complete and all boxes checked, the pull request is accepted by a [guidelines-core](https://github.com/orgs/transparentstats/teams/guidelines-core/members) member who is *not* one of the primary topic authors.


# Releasing a new version of the guidelines

_N.B. This section is going to need fleshing out._

To make a "release" version of the guidelines:

1. **Open pull request to track review.** A pull request is created by a [guidelines-core](https://github.com/orgs/transparentstats/teams/guidelines-core/members) member to merge `master` onto `release`. This checklist should be the contents of the first comment in the pull request:

    ```
    - [ ] Version number bumped
    - [ ] DOI reserved
    - [ ] DOI updated
    - [ ] Endorsements solicited
    - [ ] Endorsements updated
    - [ ] Release tagged
    ```

1. **Bump the version number.** *TODO: list places to bump it in checklist.*

1. **Reserve a DOI on Zenodo.** Reserve a DOI on Zenodo for this release. This should be a new version of the previous document using Zenodo's DOI versioning. We do this manually rather than use Zenodo's auto-generate-on-Github-release feature so that we can include the DOI in the document itself.

1. **Update DOI.** Update the DOI tag in the README and any uses of the DOI in the document to use the new DOI specific to this version. *TODO: put a list of places to change in the checklist.*

1. **Solicit endorsements.** An announcement is made that a new version of the guidelines is to be released soon and to solicit endorsements of chapters / the guidelines from people. *TODO: make an email template for this that links to the compiled docs and the relevant pull request, and maybe also a google form for people to submit endorsements.*

1. **Wait 3 weeks for endorsements.**

1. **Update endorsements.** Update the endorsements in the repo based on the submissions.

1. **Tag a release.** Tag a release in Github with the version number and a brief list of changes.

Following the last step (tagging a release), Travis-CI will automatically push the release version to the guidelines-release repository.
