&nbsp;
<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.0.x ‖ Examples)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd 2.0.x ‖ Developer Manual)
</center>

  * Lsyncd 2.x allows you to specify different actions for different kinds of events. In particular, moves can now be implemented to be moved locally at the target instead of deletion of the origin and retransfer of the destination.

  * Multiple events on one file or directory are still collapsed as in Lsyncd 1.33+. But Lsyncd 2 tracks the kind of event and collapses events logically. E.g. A _Create_ and a _Modify_ will be collapsed into a _Create_; a _Modify_ and a _Delete_ into a _Delete_; etc.

  * Multiple targets now each have their own waiting list of events. A slow responding target server no longer delays other targets.

  * Lsyncd can be configured to run multiple processes at once for one child. It will resolve any conflicts and only run processes in parallel for files and directories that don't interfere with eachother.

  * Lsyncd 2.x does no longer halt and wait for a return of its child processes. The kernel's inotify queue will thus continuously being drained making _Overflows_ less likely.

  * The format of the config file has changed completely. Instead of XML, the configuration file has to be valid [Lua syntax](http://www.lua.org/).

  * Consequently Lsyncd 2 has no binding to libxml2 anymore, but instead liblua5.1

  * Users can create short scripts right within the config file.

  * Effort has been made while making the most common application of Lsyncd using rsync easy with default settings to keep lsyncd tidy as a general purpose file watching and action tool.

  * Retry on network error is now an integral part of Lsyncd.

  * Has improved exclude patterns.

  * The new setting "statusFile" will instruct Lsyncd to periodically write a report of its status in this file. E.g. amount of directories being watched, events in queue, actions in process etc.

  * A good part of the Lsyncd daemon itself is now coded in Lua. 


<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.0.x ‖ Examples)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd 2.0.x ‖ Developer Manual)
</center>
