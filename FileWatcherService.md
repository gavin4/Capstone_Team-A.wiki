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
