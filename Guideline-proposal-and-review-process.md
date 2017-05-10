_This is a rough draft of the proposal and review process for FAQs and exemplars, to be updated as we develop the process alongside our first set of FAQs and exemplars._


## Steps to develop an FAQ

1. **Create Google docs initial version.** FAQ started in Google docs and developed among initial authors

2. **Port to markdown/git.** Once developed to a point where broader feedback is desired, FAQ is ported to Markdown in a separate branch of the github repo named after the topic. All work on that topic will be conducted on that branch (*not* master) until it has passed review.

3. **Create issue to track review.** Authors create a github issue called *First review of [topic] FAQ complete* with the **FAQs** tag and this checklist as its contents:

    ```
    - [ ] First review by another community member *with* subject matter expertise
    - [ ] Second review by another community member *with* subject matter expertise
    - [ ] First test by another community member *without* subject matter expertise
    - [ ] Second test by another community member *without* subject matter expertise
    ```

4. **Update issue as review proceeds.** As the above checklist is completed, the issue description should be updated to tick those boxes like so:

    ```
    - [x] First review by another community member *with* subject matter expertise
    - [ ] Second review by another community member *with* subject matter expertise
    - [ ] First test by another community member *without* subject matter expertise
    - [ ] Second test by another community member *without* subject matter expertise
    ```

5. **Pull request to merge topic.** Once the above reviews are complete and all boxes checked, a pull request is made by the authors to merge the topic branch into the master branch of the repo.

6. Pull request is accepted by a core member who is *not* one of the primary topic authors.


## Steps to develop an exemplar

1. **Create initial version in RMarkdown/git.** Exemplar started in RMarkdown in a separate branch of the github repo named after the topic (this branch may be the same as the branch for the corresponding FAQ above if both are planned to be developed in parallel and submitted simultaneously in the last step). All work on that topic will be conducted on that branch (*not* master) until it has passed review.

2. **Create issue to track review.** Author(s) create a github issue called *First review of [topic] exemplar complete* with the **exemplars** tag and this checklist as its contents:

   ```
   - [ ] First review by another community member *with* subject matter expertise
   - [ ] Second review by another community member *with* subject matter expertise
   - [ ] First test by another community member *without* subject matter expertise
   - [ ] Second test by another community member *without* subject matter expertise
   ```

3. **Update issue as review proceeds.** As the above checklist is completed, the issue description should be updated to tick those boxes like so:

   ```
   - [x] First review by another community member *with* subject matter expertise
   - [ ] Second review by another community member *with* subject matter expertise
   - [ ] First test by another community member *without* subject matter expertise
   - [ ] Second test by another community member *without* subject matter expertise
   ```

4. **Pull request to merge topic.** Once the above reviews are complete and all boxes checked, a pull request is made by the authors to merge the topic into the master branch of the repo. If this exemplar is being developed in parallel with an FAQ on the same branch, that pull request should only be made if all boxes for both the FAQ and exemplar are ticked.

6. Pull request is accepted by a core member who is *not* one of the primary topic authors.
