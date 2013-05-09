&nbsp;
<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.1.x ‖ Layer 1 Config ‖ Inlets)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd-2.1.x-‖-What's-New%3F)
</center>

Layer 4 Examples
----------------

bash sync:
<pre>
sync{bash, source="/home/lonewolf/teste1", target="/home/lonewolf/teste2"}
</pre>

rsyncssh option:

<pre>
sync{default.rsyncssh,
        source="/var/www/live_site_resources",
        host="192.168.129.90",
        targetdir="/var/www/live_site_resources",
        delete="running",
        exclude={ ".*", "*.tmp" },
        rsync = {
                compress = false,
                checksums = false,
                _extra = {"--bwlimit=50000"},
        }
}
</pre>

Layer 3 Examples
----------------
 * [GForce](Lsyncd 2.1.x ‖ Example ‖ GForce): forces a local directory tree to be read/writable by a group.

Layer 2 Examples
----------------

Layer 1 Examples
----------------
 * [Auto Image Magic](Lsyncd 2.1.x ‖ Example ‖ Auto Image Magic): creates a "magic" directory in which all images placed into will be converted to other file formats

<center>
[![Image|align=left|float](Manual20x/prev.png)](Lsyncd 2.1.x ‖ Layer 1 Config ‖ Inlets)
[![Image|align=right|float](Manual20x/next.png)](Lsyncd-2.1.x-‖-What's-New%3F)
</center>