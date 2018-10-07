Notes on the file watcher service:

## Mozilla's Event Handling System
WatchedErrorEvent
* aOnError - nsMainThreadPtrHandle<nsINativeFileWatcherErrorCallback>&
* aError - const nsresult&
* osError - const dword&

WatchedSuccessEvent
* aOnSuccess - nsMainThreadPtrHandle<nsINativeFileWatcherSuccessCallback>&
* aResourcePath - nsAString&

WatchedChangeEvent
* aOnChange - nsMainThreadPtrHandle<nsINativeFileWatcherCallback>&
* aChangedResource - nsAString&

## Linux inotify Functions of Interest
* inotify_init - Create an inotify instance 
* inotify_add_watch - Manipulates the "watch list" associated with an inotify instance. Each item in the watch list specifies the pathname of a file or directory, and a set of events to be monitored. 
* inotify_rm_watch - removes an item from an inotify watch list.

Once an item (file or directory) has been added to a watch list, many types of actions will trigger inotify_events indicating the type of action performed on that item. It appears as though we are going to want to catch these inotify_events and based on the event type and the function call which initiated the action taken which resulted in the inotify_event occurring, we will want to initiate an interaction with the Mozilla side Watched<type>Event. Interacting with the appropriate Mozilla WatchedEvent will 

be the main way in which the browser tracks and uses the filesystem updates.