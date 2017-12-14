# `make-drs-batch.sh` Building the batch objects

Before the image files are copied into the project, `make-drs-batch.sh` has:
1. Copied the `project.conf`into the project directory

2. Called the command line BatchBuilder to create the project structure (see [DRS Make BatchBuilder Structure][1e619f3d] ). It uses the action `templatedirs` to create the directory structure defined in the `OBJECT TEMPLATE`  directory.

## `buildtemplate`
The `buildtemplate` action in `batchbuildercli.sh`:
* Creates a new batch in the project, which moves the files from the template folder into the batch, creating a PDS object for each file.
* Creates an entry (`object.xml`) for the batch object in the project's `_aux` folder:
  ![Batch object.xml](images/2017/11/batch-object-xml.png)

## build
This action creates the metadata for each batch. When it's complete, you have a BatchBuilder project folder structure which you can upload to DRS:
![BatchBuilder folder](images/2017/12/batchbuilder-folder.png)

Under `_aux` you have all the object descriptors (under a folder for each batch):
![Built Object descriptor](images/2017/12/built-object-descriptor.png)
Under the project folder, you have each batch, with the renamed image files:
![Batch directory](images/2017/12/batch-directory.png)

The console log is in the main directory (in this example, `td32017-11-30.01.09/bb-console.txt`)


  [1e619f3d]: Make-DRS-BatchBuilder-structure "Structure"
  [2e3821c0]: Make-DRS-Batch-File-Copies "DRS File Copies"
