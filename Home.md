# Welcome to the Capstone_Team-A wiki. 
 
A place to store team notes and progress on our capstone project: Adding APIs into Firefox's [Gecko toolkit](https://developer.mozilla.org/en-US/docs/Mozilla/Gecko) to aid in the development of plugins and tools that allow the [decentralized web](https://dci.mit.edu/decentralizedweb/) to properly function.

## Current meetings:
* **Weekly Sprint Planning and Work Session:** Wednesday's 6:40 - 8:30(ish) @ Capstone Lab.
* **Weekly Retrospective/Review:** Mondays 6:30 - 7:30 @ FAB 130 (Fishbowl)
* **Daily Standups:** Thursday-Monday mornings from 9am - 9:15am via Google Hangouts. 
 
## Meeting Minutes / Sprint Notes:
* [[Sprint 1 Review|Sprint-1-2-Retro-Review]] 

## Development Notes / Important Links: 
* [SCRUM Backlog (GitKraken Glo Board)](https://app.gitkraken.com/glo/board/W6b4XoWGZA4AVnQl)  
* [The mozilla-central online code browser.](https://dxr.mozilla.org/mozilla-central/source/)).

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
