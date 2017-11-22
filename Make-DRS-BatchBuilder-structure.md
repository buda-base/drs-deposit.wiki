
# `drs-make-batch.sh` Project Creation
This blog focuses only on `drs-make-batch.sh` usage of the the BatchBuilder command line interface to build projects. The authors initially created a project, customized it, and used the resulting `project.conf` as a template for creating DRS batches.

Recalling from [GUI Batch Building](GUI-Batch-Creation) that there needs to be a file structure in place for a project to exist, the shell script has to create that.
These lines perform that function (logging removed for simplicity):
```
cp -Rp $projectMaster/* $targetProject  

# Fill in the template
$bb -a templatedirs -p $projectDir
```
where:
+ `$projectMaster` is the directory which contains the seed `project.conf.` **Note this directory need not contain anything else.**
+ `$targetProject` is the directory which will contain the resulting project. `drs-make-batch.sh` creates this directory, and doesn't put anything  (other than what's in `$projectMaster`) into it.
+ `$bb` is the path to the **batchbuildercli** script.


BatchBuildercli (see [HUL LTS Creating Batches Using Command Line Interface](https://wiki.harvard.edu/confluence/display/LibraryStaffDoc/Creating+Batches+Using+Command+Line+Interface)) has only three operations. The first one (`-a templatedirs`) creates the directory structure that the rest of the script requires.
To see this in action, we see the result after the `cp -Rp` command (`bbconsole.txt` is a running log, not a process input)
![After File Copy](images/2017/11/just-file-configuration.png)

And then after the `$bb -a templatedirs -p $projectDir` command:

![After templatedir action](images/2017/11/after-templatedir-action.png)
Notice the create of the
* `_aux` and `_aux/template`
* `template, template/image and template/image/image-deliverable`

folders. (except where noted, all the created folders are empty.)

These folders are created from the `project.conf` nodes:

```
<directory name="OBJECT TEMPLATE">
  <!-- ... -->
    <directory name="image">
<!-- -->
        <directory name="image-deliverable"/>
    </directory>
</directory>
```
[^5a7b34a8]
The image-deliverable subfolder is an artifact of earlier development, and plays no role

[^5a7b34a8]: The image-deliverable subfolder is an artifact of earlier development, and has no function.
