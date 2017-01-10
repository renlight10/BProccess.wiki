### Example

 **Start Process** 
``` php
$proccess = new renlight10\BProccess($command,$logfile);
```

-   **$command** (require)
-  **$log** (optional) location file to save output

**Get Process Id** 
``` php
echo $proccess->getPid();
```
 **Set Process Id** 
``` php
$proccess = new renlight10\BProccess;
$proccess->setPid(123);
```
-  **123** is proccess id change it!
 

 **Check Process status** 
```
if($proccess->status())
```
- return true/false
 

**Start & Stop Process** 
```
$proccess->start();
$proccess->stop();
```

 **Read log** 
```
echo $proccess->read("location/file.log");
```

- file name with location (require)
- you can convert new line from output to html break tag with nl2br() or convert to array with explode("\n",$proccess-read('location/file.log'));