# Publisher.SendPack Method (BasePack, IPEndPoint)
 

Sends the packet through the same stream that is receiving packets.

**Namespace:**&nbsp;<a href="d37abcff-60a7-bdc1-a8c4-ebf96dce2d5f">NETLIB</a><br />**Assembly:**&nbsp;NETLIB (in NETLIB.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public abstract void SendPack(
	BasePack pack,
	IPEndPoint ip = null
)
```

**VB**<br />
``` VB
Public MustOverride Sub SendPack ( 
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
) abstract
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

```


#### Parameters
&nbsp;<dl><dt>pack</dt><dd>Type: <a href="bf693aca-19e1-55db-1b2d-6bee6d5279c0">NETLIB.BasePack</a><br />Pack to be sent by the stream.</dd><dt>ip (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/fzszfbba" target="_blank">System.Net.IPEndPoint</a><br />Optional parameter used by protocols not based connection, such as UDP.</dd></dl>

## See Also


#### Reference
<a href="b26056c7-12c6-1dd1-27b8-be08f2dd18eb">Publisher Class</a><br /><a href="4ddb5448-7964-15ad-3123-3b8602e07f8c">SendPack Overload</a><br /><a href="d37abcff-60a7-bdc1-a8c4-ebf96dce2d5f">NETLIB Namespace</a><br /><a href="bf693aca-19e1-55db-1b2d-6bee6d5279c0">NETLIB.BasePack</a><br />