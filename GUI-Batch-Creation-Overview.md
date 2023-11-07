# Overview
This document explains the drs batch builder, which is located at
[TBRC GitHub make-drs-batch](https://github.com/BuddhistDigitalResourceCenter/drs-deposit/blob/master/DRS-BATCH-PROCESSING/make-drs-batch.sh)
It is included because the GUI shows us how the project structure, project configuration, and template interact to create the batch objects. This is required to understand why the batch builder shell script does what it does.
## Harvard's DRS File Structure
make-drs-batch works with the internal structure of a DRS project.
Overview of the DRS system can be found at [Harvard DRS Documentation](http://library.harvard.edu/lts/systems/drs). Detailed documentation on Batch Builder can be found starting at [Batch Builder](https://wiki.harvard.edu/confluence/pages/viewpage.action?pageId=200934621)].
Batch Builder detailed usage is on [Batch Builder User Guide](https://wiki.harvard.edu/confluence/display/LibraryStaffDoc/Batch+Builder+User+Guide).

If you have never used batch builder, these video tutorials are very helpful: [Introduction to the New DRS](https://wiki.harvard.edu/confluence/display/LibraryStaffDoc/Introduction+to+the+new+DRS)

 This documentation doesn't completely explain how drs-make-batch uses the command line options to create batches. To understand this, we need to explore the relationship between:
 * The project's configuration, `project.conf`
 * The underlying file system structure
 * How they represent in the Batch builder Guide

### Batch Builder structure
#### Empty project
If you open the Batch Builder GUI, and create a new project, you'll see a logical tree: ![](images/EmptyBB.png)

This corresponds to an empty project file. (note that all the attributes in the GUI's **Project Panel** are defined in the `project.conf`  )
+ projectName - VidaLoco
+ directory name=OBJECT TEMPLATE

```
<?xml version="1.0" encoding="UTF-8"?>
<Projectconfig genre="....LATER...">
    <metadataCategory name="projectMetadata">
        <property name="batchName" value="{owner}_{batchDir}_{yyyy}{mo}{dd}_{hh24}{mm}{ss}"/>
        <property name="successMethod" value=""/>
        <property name="projectName" value="VidaLoco"/>
        <property name="projectDescription" value=""/>
    </metadataCategory>
    <directory name="OBJECT TEMPLATE">
        <metadataCategory name="objectMetadata"/>
        <metadataCategory name="nrsPDSMetadata">
            <property name="objectResourceNamePattern" value="{n}"/>
        </metadataCategory>
    </directory>
</Projectconfig>
```
The resulting file structure is shown here: ![](images/EmptyFile.png)

#### Adding a directory
There are many ways to add batches and objects to a BatchBuilder project; we just focus on the way in which `make-drs-batch.sh` uses the folder structure. It creates a subdirectory `image` under `OBJECT TEMPLATE`
This results in ![](images/AddImage.png)

With the resulting project file (extraneity removed) All that changed in the `project.conf` is adding a child `directory` node under the `OBJECT TEMPLATE` directory.
```
<?xml version="1.0" encoding="UTF-8"?>
<Projectconfig genre="pds document">
    <snip.../>

    <directory name="OBJECT TEMPLATE">
        <snip..../>
        <directory name="image"/>
    </directory>
</Projectconfig>
```
Note that the file structure is needed by the *GUI* batch builder, which is why you can't simply drop a `project.conf` file into a directory and have the GUI batch builder create the project. That subject is covered in [DRS Make Batch Builder Structure][e2f9b31b].
### Injecting HOLLIS Id into metadata
HUL requires the HOLLIS Id for each work before it can be uploaded into DRS. These have already been assigned, and are paired with the Work Id in the Worklist parameter (the worklist is a comma separated list of 2-tuples, which associate a BDRC Work Id with a HOLLIS number.)
the base `project.conf` contains a couple of XML nodes which contain the literal 'hollis-id', which has to have the WorkList's 2nd tuple item injected into it. Those nodes are both under the OBJECT TEMPLATE directory.
```
<directory name="OBJECT TEMPLATE">
    <metadataCategory name="objectMetadata">
        ...
        <property name="harvardMetadataLinks" value="Type=Aleph --- Identifier=hollis-id"/>

        ...

    <metadataCategory name="importMetadata">
        <property name="alephID" value="hollis-id"/>
    </metadataCategory>
```
`make-drs-batch.sh`  uses an XSLT transform to substitute the HOLLIS id for the literal string "`hollis-id`" in these two nodes.



  [e2f9b31b]: Make-DRS-BatchBuilder-structure "DRS Make Batch Builder Structure"
