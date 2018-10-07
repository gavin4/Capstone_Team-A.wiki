Notes on the file watcher service:

# Mozilla's Event Handling System
* WatchedErrorEvent
* **aOnError nsMainThreadPtrHandle<nsINativeFileWatcherErrorCallback>&
* **aError const nsresult&
* **osError const dword&

* WatchedSuccessEvent
* **aOnSuccess nsMainThreadPtrHandle<nsINativeFileWatcherSuccessCallback>&
* **aResourcePath nsAString&

* WatchedChangeEvent
* **aOnChange nsMainThreadPtrHandle<nsINativeFileWatcherCallback>&
* **aChangedResource nsAString&