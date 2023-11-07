# Uploading
## `ftpScript.sh`

The bash script uploads the batch directories in a project (and only the batch, not the supporting structures, such as _aux and template). It uses a script-enabled ftp client , the standard Linux/MacOSX command sftp. 

The script has to prevent the DRS ingestion process from starting before the upload is complete. DRS ingestion watches each user’s incoming/ folder for the presence of a file named batch.xml. When the file appears, DRS begins the ingestion process, without regard to the presence of all the files in the project.
To prevent this, just before upload, ftpScript.sh renames any file in the batch named batch.xml to batch.xml.wait. After the upload, the sftp script renames that batch’s batch.xml.wait to batch.xml. 

## Environment

_TODO_