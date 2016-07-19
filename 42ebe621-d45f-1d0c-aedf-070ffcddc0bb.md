# TCPPublisher.SendPack Method (BasePack, IPEndPoint)
 

Sends the packet through the TCP stream.

**Namespace:**&nbsp;<a href="35caf411-c8ed-37d7-23cd-a18c72b30f8c">NETLIB.TCP</a><br />**Assembly:**&nbsp;NETLIB (in NETLIB.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public override void SendPack(
	BasePack pack,
	IPEndPoint ip = null
)
```

**VB**<br />
``` VB
Public Overrides Sub SendPack ( 
	pack As BasePack,
	Optional ip As IPEndPoint = Nothing
)
```

**C++**<br />
``` C++
public:
virtual void SendPack(
	BasePack^ pack, 
	IPEndPoint^ ip = nullptr
) override
```

**F#**<br />
``` F#
abstract SendPack : 
        pack : BasePack * 
        ?ip : IPEndPoint 
(* Defaults:
        let _ip = defaultArg ip null
*)
-> unit 
override SendPack : 
        pack : BasePack * 
        ?ip : IPEndPoint 
(* Defaults:
        let _ip = defaultArg ip null
*)
-> unit 
```


#### Parameters
&nbsp;<dl><dt>pack</dt><dd>Type: <a href="bf693aca-19e1-55db-1b2d-6bee6d5279c0">NETLIB.BasePack</a><br />Pack to be sent by the stream.</dd><dt>ip (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">System.Net.IPEndPoint</a><br />Optional parameter used by protocols not based connection, such as UDP.</dd></dl>

## See Also


#### Reference
<a href="501f2cde-1d49-c096-44c2-528e3a568622">TCPPublisher Class</a><br /><a href="f2ee4203-2906-a808-369b-6dfaec0e86db">SendPack Overload</a><br /><a href="35caf411-c8ed-37d7-23cd-a18c72b30f8c">NETLIB.TCP Namespace</a><br /><a href="bf693aca-19e1-55db-1b2d-6bee6d5279c0">NETLIB.BasePack</a><br />