# Welcome to the Capstone_Team-A wiki. 
 
A place to store team notes and progress on our capstone project: Adding APIs into Firefox's [Gecko toolkit](https://developer.mozilla.org/en-US/docs/Mozilla/Gecko) to aid in the development of plugins and tools that allow the [decentralized web](https://dci.mit.edu/decentralizedweb/) to properly function.

## Current meetings:
* **Weekly Sprint Planning and Work Session:** Wednesday's 6:40 - 8:30(ish) @ Capstone Lab.
* **Weekly Retrospective/Review:** Mondays 6:30 - 7:30 @ FAB 130 (Fishbowl)
* **Daily Standups:** Thursday-Monday mornings from 9am - 9:15am via Google Hangouts. 
 
## Meeting Minutes / Sprint Notes:
* [[Sprint 1 Review|Sprint-1-Review]] 

## Development Notes / Important Links: 
* [SCRUM Backlog (GitKraken Glo Board)](https://app.gitkraken.com/glo/board/W6b4XoWGZA4AVnQl)  
* [The mozilla-central online code browser.](https://dxr.mozilla.org/mozilla-central/source/)).

## A guide to use Linux inotify (edited by Baiwei):
* **Step 1, find the example code from INOTIFY(7) Introduction Page.**
* --- For convenience, I extract the code to my cecs page. (http://web.cecs.pdx.edu/~baiwei/file/inotify.txt)
* **Step 2, Create a C file on your linux machine** 
* --- Create new directory (eg. ~/baiwei/Capstone) , and a C File (eg. ~/baiwei/Casptone/example.c). Copy the inotify example code to your C file. 
* **Step 3, Comply the code (gcc -g example.c)** 
* --- Run the code and provide the directory you would like inotify to monitor. (eg. ./a.out  ~/baiwei/Casptone)
* **Step 4, Stay there. Now open a new terminal and cd to the dir as you like to monitor**
* --- (eg.  cd ~/baiwei/Capstone)
* **Look at both terminals.** 
* --- Each time you modify sth under the monitored directory (create/delete/copy..), the other terminal with prompt the message (eg. IN_OPEN: /u/baiwei/Capstone [directory], IN_CLOSE_WRITE: /u/baiwei/Capstone [directory])
