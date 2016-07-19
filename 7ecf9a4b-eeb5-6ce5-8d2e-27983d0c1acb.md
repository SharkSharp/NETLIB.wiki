# TCPListenerHandler.BeginListen Method 
 

Begins listening for connections on a particular port.

**Namespace:**&nbsp;<a href="fad5b1bc-a856-fd5f-936f-bc8942a271e4">NETLIB.TCP.Server</a><br />**Assembly:**&nbsp;NETLIB (in NETLIB.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void BeginListen(
	int port
)
```

**VB**<br />
``` VB
Public Sub BeginListen ( 
	port As Integer
)
```

**C++**<br />
``` C++
public:
void BeginListen(
	int port
)
```

**F#**<br />
``` F#
member BeginListen : 
        port : int -> unit 

```


#### Parameters
&nbsp;<dl><dt>port</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Port to listen.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="b7f8f848-07cd-e9c4-c6ed-62e3087fda37">ListenerRunnigException</a></td><td>Throws when the Listener is already listening.</td></tr></table>

## See Also


#### Reference
<a href="9572cb83-0032-eeb3-b55d-b8e1d8e83948">TCPListenerHandler Class</a><br /><a href="fad5b1bc-a856-fd5f-936f-bc8942a271e4">NETLIB.TCP.Server Namespace</a><br />