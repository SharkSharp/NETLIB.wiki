# BasePack.GetChar Method (Int32)
 

Converts a part of the inner <a href="9f33d26f-2cfa-b107-ccef-5d92fe50e952">buffer</a>, started in <a href="2d553e95-d048-7ea9-c186-009de2419ae3">readPosition</a>, to a char.

**Namespace:**&nbsp;<a href="d37abcff-60a7-bdc1-a8c4-ebf96dce2d5f">NETLIB</a><br />**Assembly:**&nbsp;NETLIB (in NETLIB.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
protected virtual char GetChar(
	int offset
)
```

**VB**<br />
``` VB
Protected Overridable Function GetChar ( 
	offset As Integer
) As Char
```

**C++**<br />
``` C++
protected:
virtual wchar_t GetChar(
	int offset
)
```

**F#**<br />
``` F#
abstract GetChar : 
        offset : int -> char 
override GetChar : 
        offset : int -> char 
```


#### Parameters
&nbsp;<dl><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start position for the char conversion.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a><br />Char converted from the inner <a href="9f33d26f-2cfa-b107-ccef-5d92fe50e952">buffer</a> started in *offset*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Throws when *offset* is larger than the inner <a href="9f33d26f-2cfa-b107-ccef-5d92fe50e952">buffer</a> length minus 1.</td></tr></table>

## See Also


#### Reference
<a href="bf693aca-19e1-55db-1b2d-6bee6d5279c0">BasePack Class</a><br /><a href="7990a1d7-5e80-d731-2028-5c25e84b3786">GetChar Overload</a><br /><a href="d37abcff-60a7-bdc1-a8c4-ebf96dce2d5f">NETLIB Namespace</a><br />