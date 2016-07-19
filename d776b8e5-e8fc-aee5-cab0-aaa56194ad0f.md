# BasePack.PutPackable(*CustomType*) Method 
 

Converts a *CustomType* class that implemets Ipackable to a byte buffet and put in the inner <a href="9f33d26f-2cfa-b107-ccef-5d92fe50e952">buffer</a>, started in <a href="8afd8428-9b4e-fb56-b68d-53ccbcdf892f">writePosition</a>

**Namespace:**&nbsp;<a href="d37abcff-60a7-bdc1-a8c4-ebf96dce2d5f">NETLIB</a><br />**Assembly:**&nbsp;NETLIB (in NETLIB.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public virtual void PutPackable<CustomType>(
	CustomType packable
)
where CustomType : IPackable

```

**VB**<br />
``` VB
Public Overridable Sub PutPackable(Of CustomType As IPackable) ( 
	packable As CustomType
)
```

**C++**<br />
``` C++
public:
generic<typename CustomType>
where CustomType : IPackable
virtual void PutPackable(
	CustomType packable
)
```

**F#**<br />
``` F#
abstract PutPackable : 
        packable : 'CustomType -> unit  when 'CustomType : IPackable
override PutPackable : 
        packable : 'CustomType -> unit  when 'CustomType : IPackable
```


#### Parameters
&nbsp;<dl><dt>packable</dt><dd>Type: *CustomType*<br />\[Missing <param name="packable"/> documentation for "M:NETLIB.BasePack.PutPackable``1(``0)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>CustomType</dt><dd>Any class that implements <a href="15f7a6a9-0743-339d-3c06-5e6950e88b3a">IPackable</a>. This method call <a href="08b3cf9d-dfe5-c28d-305d-640e5a2832fb">Pack(BasePack)</a>, so that the class can package your data in this <a href="bf693aca-19e1-55db-1b2d-6bee6d5279c0">BasePack</a>.</dd></dl>

## See Also


#### Reference
<a href="bf693aca-19e1-55db-1b2d-6bee6d5279c0">BasePack Class</a><br /><a href="d37abcff-60a7-bdc1-a8c4-ebf96dce2d5f">NETLIB Namespace</a><br /><a href="15f7a6a9-0743-339d-3c06-5e6950e88b3a">NETLIB.IPackable</a><br />