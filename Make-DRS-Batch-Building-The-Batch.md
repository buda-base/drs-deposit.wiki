# `make-drs-batch.sh` Building the batch objects

Before the image files are copied into the project, `make-drs-batch.sh` has:
1. Copied the `project.conf`into the project directory

2. Called the command line BatchBuilder to create the project structure (see [DRS Make BatchBuilder Structure][1e619f3d] ). It uses the action `templatedirs` to create the directory structure defined in the `OBJECT TEMPLATE`  directory.

## `buildtemplate`
The `buildtemplate` action in `batchbuildercli.sh`:
* moves the images under the template folder into that folder
* Creates an entry (`object.xml`) for the batch object in the project's `_aux` folder:
  ![Batch object.xml](images/2017/11/batch-object-xml.png)

## build
This action creates the metatdata for each batch. When it's complete, ** fill this in when we've built a batch **


  [1e619f3d]: DRS-Make-BatchBuilder-structure "Structure"
  [2e3821c0]: Make-DRS-Batch-File-Copies "DRS File Copies"
