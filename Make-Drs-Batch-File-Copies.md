# `make-drs-batch.sh` File copies
After make-drs-batch prepares the DRS project,
(see
  [Make Batch Builder File Structure]( DRS-Make-BatchBuilder-structure.md  "make-drs-batch file structures") ), it flattens the directory structure of the files it will be adding to the project.

  Parameter|Position|meaning|Example
  ----|----|----
archiveDir   |$4   |is the path to the image archive from which this batch retrieves imagegroups|Contains folders, designated by Work \# (Wxxxx). Each directory may contain volume Ids.
worksList   |$2   |is a text file each line of which is a pair of TBRC RID,Hollis ID | Sample line: W12827,009463829. The first number is a the name of a subfolder under `$archiveDir` which contains the material to upload.
targetProject  |$3   |non-existing directory which will contain the DRS project.   |  

`make-drs-batch.sh` iterates over the lines of `$worksList` and copies each subdirectory of `$archiveDir` into `$targetProject\template\images`. Along the way, it renames the files into a sequence scheme that Batch Builder can use to build a PDS (Paged Display Service paged objects) archive. (See HUL LTS [Creating PDS Object Batches](https://wiki.harvard.edu/confluence/display/LibraryStaffDoc/Creating+PDS+Object+Batches))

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
