# Consumer(*TPack*) Methods
 

The <a href="ad2435fb-b776-6a2f-4e05-257d143d1edb">Consumer(TPack)</a> generic type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="0a1579e5-f7ad-acda-c0c5-75b0d4b4317a">CloseConnection</a></td><td>
Closes the publisher connection.</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="a33da641-287b-b9ff-bc51-eb568302aa2d">Dispose</a></td><td>
Ends the consumption of paks without changing the status of the publisher.</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="cc855e5e-1e78-5de4-11af-12492c6e8518">EndConsume</a></td><td>
Stops the pack consumption thread.</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="b5808995-a05f-24fa-e5f7-18480b036fc1">EndPublishConsume</a></td><td>
Stops the publisher and the pack consumption thread.</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/protmethod.gif "Protected method")</td><td><a href="e4679e6d-d7b1-8532-c529-5653a34dfe69">Finalize</a></td><td>
Ends the consumption of paks without changing the status of the publisher, in the death of the object, if the Dispose method was not used properly.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/protmethod.gif "Protected method")</td><td><a href="59360776-ab04-8e90-c397-fa731d274403">OnReceivedPackCall</a></td><td>
Calls <a href="9f0334e3-8e74-f9c3-052b-35a17a8016b8">ReceivedPack</a> for treatment and consumption of a incoming package.</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="4b311301-c919-7694-6c79-401592e7da62">PackFactory()</a></td><td>
Used by the Consume() to obtain an instance of the *TPack* through <a href="4d332040-cce0-b209-e20f-b21fda9bcc53">BasePack()</a> constructor.</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="27ff428f-0262-ce33-d64e-37a73c55fcfc">PackFactory(Byte[])</a></td><td>
Used by the Consume() to obtain an instance of the *TPack* through <a href="3c28cb93-9c11-6e02-4c9b-756c3e40a103">BasePack(Byte[])</a> constructor.</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="f500ea97-8680-491b-04a5-56f6d4f5c07e">PackFactory(BasePack)</a></td><td>
Used by the Consume() to obtain an instance of the *TPack* through <a href="ba52b588-9b25-7913-c999-a580f4dbc3c7">BasePack(BasePack)</a> constructor.</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="371135e2-ec4b-5b60-2a1d-bb4ca4bf5f9c">SendPack(Byte[], IPEndPoint)</a></td><td>
Sends the packet through the publisher</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="6401dff6-3d92-9a60-613f-0f707f076138">SendPack(TPack, IPEndPoint)</a></td><td>
Sends the packet through the publisher</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="8e43b4b8-6687-0b80-d165-1072c2b8e733">Start</a></td><td>
Starts the publisher and the thread of consumption of packs.</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="85d8ad41-393b-f07c-659d-bd78b0a56ac5">StartConsume</a></td><td>
Starts the thread of consumption of packs.</td></tr><tr><td>![Public method](https://raw.githubusercontent.com/wiki/SharkSharp/NETLIB/media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#consumer(*tpack*)-methods">Back to Top</a>

## See Also


#### Reference
<a href="ad2435fb-b776-6a2f-4e05-257d143d1edb">Consumer(TPack) Class</a><br /><a href="d37abcff-60a7-bdc1-a8c4-ebf96dce2d5f">NETLIB Namespace</a><br />