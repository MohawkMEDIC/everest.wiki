<div class="wikidoc">
<p>For this example, I'll show you how to read/write the WS-Addressing headers in a received message from the WCF connectors. First, to access the SOAP headers from a message received from a WcfServerConnector, you can simply access the Headers property on
 the WcfReceiveResult. The following code is written in the MessageAvailable event handler for a WcfServerConnector:</p>
<pre><br>static void conn_MessageAvailable(object sender, MARC.Everest.Connectors.UnsolicitedDataEventArgs e)<br>{<br>// Get the sending connector that raised the event<br>var connector = sender as WcfServerConnector;<br>if (connector == null)<br>throw new ArgumentException(&quot;Must be called from a WcfServerConnector&quot;, &quot;sender&quot;);<br>// Receive the message<br>var receiveResult = connector.Receive() as WcfReceiveResult;<br>Pretty standard Everest stuff, next we'll emit the value of the WS-Addressing headers:<br>if (receiveResult.Headers != null){<br>&nbsp;&nbsp;&nbsp;&nbsp; Console.WriteLine(receiveResult.Headers.To);<br>Console.WriteLine(receiveResult.Headers.Action);<br>}</pre>
<p><br>
We can access the Headers array just like any other WCF Header, this applies to constructing the response as well. To construct the response, populate the ResponseHeaders on the receiveResult prior to call &quot;Send()&quot; on the server connector.</p>
<pre><br>receiveResult.ResponseHeaders = new System.ServiceModel.Channels.MessageHeaders<br>(receiveResult.Headers.MessageVersion);<br>receiveResult.ResponseHeaders.Add(MessageHeader.CreateHeader(&quot;myHeader&quot;, &quot;urn:my-ns:com&quot;, &quot;Value&quot;));<br>connector.Send(new MCCI_IN000002CA(), receiveResult);</pre>
<p><br>
This code will return the following soap header:</p>
<pre><br>&lt; tns:myHeader xmlns:tns=&quot;urn:my-ns:com&quot;&gt;Value&lt;/tns:myHeader&gt;</pre>
<p><br>
More complex headers can be added the same way you would add standard System.ServiceModel.Channel.MessageHeader objects. It is also possible to send message headers using the overridden Send() method on the WcfClientConnector:</p>
<pre><br>var conn = new WcfClientConnector();<br>// trimmed<br>MessageHeaders messageHeaders = new System.ServiceModel.Channels.MessageHeaders(MessageVersion.Soap12);messageHeaders.Add(MessageHeader.CreateHeader(&quot;myHeader&quot;, &quot;urn:my-ns:com&quot;, &quot;Value&quot;));<br>conn.Send(instance, messageHeaders);</pre>
</div><div class="ClearBoth"></div>