# Protocol(*TPack*).SetTriggers Method 
 

Set a new dictionary of methods.

**Namespace:**&nbsp;<a href="d37abcff-60a7-bdc1-a8c4-ebf96dce2d5f">NETLIB</a><br />**Assembly:**&nbsp;NETLIB (in NETLIB.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void SetTriggers(
	ThrowPackEventHandler<TPack>[] eventDict
)
```

**VB**<br />
``` VB
Public Sub SetTriggers ( 
	eventDict As ThrowPackEventHandler(Of TPack)()
)
```

**C++**<br />
``` C++
public:
void SetTriggers(
	array<ThrowPackEventHandler<TPack>^>^ eventDict
)
```

**F#**<br />
``` F#
member SetTriggers : 
        eventDict : ThrowPackEventHandler<'TPack>[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>eventDict</dt><dd>Type: <a href="eeb66b82-3024-c680-1064-3ce94d5f1629">NETLIB.ThrowPackEventHandler</a>(<a href="cccda63c-a26d-7de9-42e0-634381b5a99d">*TPack*</a>)[]<br />New dictionary of methods.</dd></dl>

## See Also


#### Reference
<a href="cccda63c-a26d-7de9-42e0-634381b5a99d">Protocol(TPack) Class</a><br /><a href="d37abcff-60a7-bdc1-a8c4-ebf96dce2d5f">NETLIB Namespace</a><br />Protocol.triggers<br />