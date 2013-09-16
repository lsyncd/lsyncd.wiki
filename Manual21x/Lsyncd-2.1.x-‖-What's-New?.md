&nbsp;
<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.1.x ‖ Examples)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd 2.1.x ‖ Developer Manual)
</center>

* Most notably Lsyncd 2.1 has the rsync parameter to configure default.rsync instead of rsyncOp(t)s like Lsyncd 2.0.*. rsyncOpts has often enough been for one a source of confusion, since the String lists it takes do not work like shell commands users are used to and a source of misconfiguration, since many specified -a which implies recursive which will hurt optimal perfomance. Lsyncd caters for recursive behaviour by default by itself.

* ```settings``` is now to be used without the equal sign. For one this makes a coherent view of the config file, since normal users should need to care about what is a variable and what is a function to Lua, secondly this is in preparation to allow multiple config files in the future.

* ```ssh``` is now a parameter for further customization just like rsync. Currently it only allows binary, port.

* Lsyncd's default syncs now implement a ```checkgauge```. This means that any parameters to ```sync{}``` not known to the respective default implementation will now raise an error (instead of being ignored).

* Lsyncd 2.1 will exit with exitcode 143 after it received a SIGTERM and all child processes finished.

* By users' request, Lsyncd default implementations now accept 'running' and 'startup' as additional options to ```delete```.

* Lsyncd 2.1 is compatible with Lua 5.2 as well as 5.1, as long as the Lua 5.2 has been compiled with ```LUA_COMPAT_ALL```. Future Lsyncd versions might drop compatibility with 5.1

* Dennis Schridde provided some nice improvements to the Lsyncd's autoconf building system.

<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.1.x ‖ Examples)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd 2.1.x ‖ Developer Manual)
</center>
