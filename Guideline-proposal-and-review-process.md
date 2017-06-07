_This is a rough draft of the proposal and review process for FAQs and exemplars, to be updated as we develop the process alongside our first set of FAQs and exemplars._

Herein a single document on a topic (containing an FAQ on that topic and one or more exemplars) is referred to as a *guideline*.


# Steps to develop a new guideline

1. **Create Google docs initial version.** FAQ started in Google docs and developed among initial authors.
Place each FAQ as one file in the [FAQ folder on the shared Google Drive](https://drive.google.com/drive/folders/0B8SF-zy_7oe9aGd3LUNQNnlOUUE)

2. **Port to markdown/git.** Once developed to a point where broader feedback is desired or once there are no more edits and comments for 5 days, FAQ is ported to Markdown in a separate branch on the main github repo named after the topic (henceforth the "topic branch"). Exemplar content is written into the same markdown file. All work on that topic will be conducted on that branch (*not* master) until it has passed review. Work on this guideline can also proceed on other branches and/or other repos, but all such work must eventually end up back on the topic branch in the main repo before review.

3. **Create issue to track review.** Authors create a github issue called *First review of [topic] guideline complete* with the **review** tag and this checklist as its contents:

    ```
    - [ ] First review by another community member *with* subject matter expertise
    - [ ] Second review by another community member *with* subject matter expertise
    - [ ] Check & fix coding style
    - [ ] First test by another community member *without* subject matter expertise
    - [ ] Second test by another community member *without* subject matter expertise
    ```

4. **Update issue as review proceeds.** As the above checklist is completed, the issue description should be updated to tick those boxes like so:

    ```
    - [x] First review by another community member *with* subject matter expertise
    - [ ] Second review by another community member *with* subject matter expertise
    - [ ] Check & fix coding style
    - [ ] First test by another community member *without* subject matter expertise
    - [ ] Second test by another community member *without* subject matter expertise
    ```

    Coding style: see [[Exemplar-Style-Guide]]

5. **Pull request to merge topic.** Once the above reviews are complete and all boxes checked, a pull request is made by the authors to merge the topic branch into the master branch of the repo.

6. Pull request is accepted by a core member who is *not* one of the primary topic authors.


# Steps to make minor changes to an existing guideline

Minor changes are those that do not need broader review. These might be minor changes to style or formatting for clarity, but should not be substantial changes to content. They may also include adding a citation to an existing statement that does not change the content of the statement (merely gives it more support).

1. Make changes on the corresponding topic branch.

2. Make a pull request to merge those changes onto master.

3. Pull request is accepted by a core member (this may be the same person who is making the minor change).


# Steps to make major changes to an existing guideline

Major changes are any that change meaning or add new content (e.g. a new exemplar in an existing guideline).

1. **Create initial version in RMarkdown/git.** New content is created on the topic branch, or some branch/fork of the corresponding topic branch. If you are contributing to the topic and do not have write access to the main repo, you can create a pull request to have your content merged onto the topic branch in the main repo when you are ready.

2. **Create issue to track review.** Author(s) create a github issue called *Review of new version of [topic] guideline complete* with the **review** tag and this checklist as its contents:

   ```
   - [ ] First review by another community member *with* subject matter expertise
      - [ ] Testing not necessary
   - [ ] Second review by another community member *with* subject matter expertise
      - [ ] Testing not necessary
   - [ ] Check & fix coding style
   - [ ] First test by another community member *without* subject matter expertise
   - [ ] Second test by another community member *without* subject matter expertise
   ```

3. **Update issue as review proceeds.** As the above checklist is completed, the issue description should be updated to tick those boxes like so:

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

4. **Pull request to merge topic.** Once the above reviews are complete and all boxes checked (or struck out), a pull request is made by the authors to merge the topic into the master branch of the repo.

6. Pull request is accepted by a core member who is *not* one of the primary topic authors.
