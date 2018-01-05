# FTP Upload

## Preconditions

### Batches are complete

FTP Uploading occurs after HUL's BatchBuilder has built batches. Batches are stored in the context of a batch builder project (see [Make DRS Batch Structure][0f46fede] )
Only the folders containing batches are uploaded: the `_aux` and `template` folders are not uploaded.

### Credentials and Security

#### VPN

The computer performing the upload must be manually logged in to the Harvard University VPN, which requires a human being to hold an account with the privileges and credentials (userid and password). The VPN id is separate from the credentials of uploading.

#### Uploading

A person with the enabled HUID can SSH into the SFTP server which is the destination for uploads. **BDRC is working with HUL staff to allow SSH authorized keys for SFTP and SSH login** These keys are required so that SFTP can happen non-interactively. If that is not possible, we will have to some third party hack such as `expect` to scan and process password prompts.[^22ad04b7]

## Operation

```
Usage: ftpScript.sh sourceRoot [opt: batchDirPattern ]  where

         sourceRoot             is the parent directory of batches to be uploaded

         batchDirPattern        overrides the default prefix of subdirectory names
                                of sourceRoot which contain batches.
                                default prefix is 'batchW*'
```
`ftpScript.sh`:
+ Creates the log file
+ For each directory named `batchDirPattern` in `sourceRoot`
    + Renames `batch.xml` to `batch.xml.wait`, to prevent DRS from beginning to ingest the batch before its upload is complete[^d9bc9172]
    + Writes a non-interactive sftp script which:
        - removes and create the target directory (should have the same name)
        - Copies the source directory recursively
        - Renames the `batch.xml.wait` to `batch.xml` (This step signals the HUL DRS process that the batch is ready to ingest.)
    + Invokes SSH to remove any file named `incoming`
    + Invokes SFTP with the SFTP script described above.
    + Logs the result
The SSH and SFTP invocations require the use of SSH private and public keys so that they are not interactive.

  [0f46fede]: Make-DRS-BatchBuilder-structure.md "Make DRS Batch Builder Structure"
[^d9bc9172]: `make-drs-batch.sh` used to do this, but it's more modular here.
[^22ad04b7]: `Expect` is a program which scans network input streams for strings (such as "password") and provides responses. Not only is it awkward, it requires clear text passwords in scripts.
