# `make-drs-batch.sh` File copies

## Decompose a Work into Volumes
### Calculate volumes per batch
`make-drs-batch.sh` takes as input a list of works.
After it prepares the DRS project, it creates one **batch builder project**. This project contains one or more batch objects for each work:  1 batch object for every 30 volumes in the batch. A batch is a single unit of transmission to HUL.
BDRC structures a Work as a collection of Volumes (which contains the Work name as a prefix, and the volume name as a suffix.)

![Work Source file structure](images/2017/11/work-source-file-structure.png).

Under each volume's "images" folder is a set of directories which represent the **volumes** of a work.
Only a finite set of volumes can be contained in one batch, since HUL or DRS may have some limits on upload size and time. At this writing, the number of volumes per batch is set to 30, based on the average volume containing 500 - 600 pages, each of which averages  16kB, which makes for a batch size of around 250Mb.

For example, Work W1KG14 contains 64 volumes. `make-drs-batch.sh` will create three batches, for volumes
* 1 - 30,
* 31 - 60,
* 61 - 64.

## Restructure input file names
### Architecture
The original BDRC structure of a work directory is
![BDRC Work structure](images/2017/11/bdrc-work-structure.png)


`make-drs-batch.sh` transforms that structure into:

![DRS PDS structure](images/2017/11/drs-pds-structure.png)

This structure follows the naming convention of:
* Each Work is in a sequentially ordered folder `batchWxxxx-1, batchWxxxx-2...Wxxx-n`  element, which represents a batch  contains the portion of the work which BDRC will transmit in one batch. Each of these  contains a folder named _Work-Volume_.
* Each folder contains files which have been renamed to show the full path: Work, Volume, File name, and a sequence number that the PDS format understands to deliver pages through a UI.

### Parameters

  |Parameter|Position|meaning|Example|
  |---|---|---|--|
|archiveDir   |$4   |is the path to the image archive from which this batch retrieves imagegroups|Contains folders, designated by Work \# (Wxxxx). Each directory may contain volume Ids.|
|worksList   |$2   |is a text file each line of which is a pair of TBRC RID,Hollis ID | Sample line: W12827,009463829. The first number is a the name of a subfolder under `$archiveDir` which contains the material to upload.|
|targetProject  |$3   |non-existing directory which will contain the DRS project.   |  


### Processing
In the above article, the **File Name Rule** topic defines the naming convention.
After the variables are set up, this block of code defines the rename and performs the copy action:
```
for f in $v/* ; do
# do the cp and rename of each image
  fullNm=$(basename $f)
  ext="${fullNm##*.}"
  fnm="${fullNm%.$ext}"
  suffix=$(printf %04d $seq)
  destNm="$pdsName--${fnm}__${suffix}.$ext"
  cp $f $templateDir/$destNm
done
```
