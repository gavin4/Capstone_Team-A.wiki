## Test program
* The source code for this test program can be found [here](http://man7.org/linux/man-pages/man7/inotify.7.html)
* Repository with signal-driven inotify implementation [can be found here](https://github.com/tegan-lamoureux/inotify-file-watcher).

## A guide to use Linux inotify (created by Baiwei):
* **Step 1, find the example code near 2/3 of INOTIFY(7) Introduction Page (http://man7.org/linux/man-pages/man7/inotify.7.html).**
* --- For convenience, I extract the example code to my CECS page. (http://web.cecs.pdx.edu/~baiwei/file/inotify.txt)
* **Step 2, Copy the code to a `.c file` in your linux machine** 
* --- First, create new directory (eg. `~/baiwei/Capstone`) , and a `.c file` under it (eg. `~/baiwei/Casptone/example.c`). Copy the inotify example code (http://web.cecs.pdx.edu/~baiwei/file/inotify.txt) to your `.c file`. 
* **Step 3, Comply the code (`gcc -g example.c`)** 
* --- Run the code and WITH THE DIRECTORY you want the inotify to monitor. 
* --- The format is:  `./a.out  ~/baiwei/Casptone`
* **Step 4, Stay there. Open A NEW TERMINAL and `cd` to the current directory being monitored.**
* --- (eg.  `cd ~/baiwei/Capstone`)
* **Step 5, Look at both terminals.** 
* --- Each time you modify something (`vim`.. /`rm`.. /`cp`..) under the monitored directory, the other terminal (with inofity running) will prompt the message (eg. `IN_OPEN: /u/baiwei/Capstone [directory]`)

## Troubleshooting
Tips and tricks based on problems we've run into. 

### inotify quits watching and reporting changes to my file!
If you find that inotify quits watching or reporting changes to your file after saving it in an editor, it's possibly because some file editors (like vim) use a "create new and replace" strategy when saving files. 

Something like this every time you save:
````bash
echo 'new content' > watched_file.new
mv -f watched_file.new watched_file
````

This is problematic because inotify watches files [based on inodes](https://www.tldp.org/LDP/tlk/fs/filesystem.html), and the saved file will have a new inode #. So the filewatcher believes the watched file no longer exists. The only immediate solution I see to this is to watch directories instead of files, where these changes are properly reported. It's also possible that we can detect this, haven't found a way yet.

Edit, Possible solution to this:
> To handle both save strategies, watch the directory and filter both `close_write` and `moved_to` events for `watched_file`.

Source: <br>
[1] - https://www.tldp.org/LDP/tlk/fs/filesystem.html <br>
[2] - https://unix.stackexchange.com/questions/188873/using-inotifywait-along-with-vim