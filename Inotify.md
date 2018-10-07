# Test program
* The source code for this test program can be found [here](http://man7.org/linux/man-pages/man7/inotify.7.html)

# Troubleshooting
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