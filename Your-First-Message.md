<div class="wikidoc">
<p>Everest contains a 1:1 mapping of .NET/Java classes to the underlying HL7v3 message structure. This decision makes debugging easier and more intuitive (i.e.: if a remote system tells you something is wrong with X, it is called X in the class model).</p>
<h2><a name="_Toc307767008"></a>What&rsquo;s in an Instance?</h2>
<p>An instance is the term used to describe an instantiation of an RMIM class in memory. RMIM classes are generated from MIF files provided by various standards development organizations. RMIM classes in Everest are more than just empty class structures; they
 contain vital meta-data about how the instance &ldquo;looks&rdquo; in the wire.</p>
<p>Your RMIM instance contains the data that will ultimately be serialized and sent somewhere, be it a file, remote system or another function. HL7v3 instances contain all the necessary data for a remote system to process the message in a reliable manner.</p>
<p>Complex structures in Everest are comprised of simple data types, .NET/Java collections (such as
<em>List</em>/<em>ArrayList</em> respectively) and other complex structures. The following properties are pre-populated for you whenever you create a structure with Everest:</p>
<p>&middot; Any .NET/Java collection is pre-initialized so you can simply call the
<em>Add</em> method on the property. You can also overwrite this property with your own instance of a collection.</p>
<p>&middot; Any fixed values in the message instance are populated to their fixed value and getters are provided (they are hidden in Everest .NET as to not confuse developers). Fixed values can be reset (i.e.: the
<em>Code</em> property can be set to something different); however, these are usually not interpretable by remote systems.</p>
<p>&middot; Any properties that have a default value assigned in the MIF will be populated with the default value. Developers can override the default by setting a new value.</p>
<p>RMIM structures also contain a variety of constructors, creator methods and utility functions that make your life easier. Each of these concepts is covered in the &ldquo;Everything about RMIM Structures&rdquo; section (page 127) of this chapter.</p>
<h2><a name="_Toc307767009"></a>Choose a Structure</h2>
<p>Any structure in Everest can be the &ldquo;root&rdquo; of serialization. What does that mean? Well any class in the MARC.Everest.RMIM.X namespace can be graphed to the wire and parsed by the Everest Framework. However, not that doesn&rsquo;t mean that all
 structures should be serialized in this manner.</p>
<p>There are two types of classes that should be used as the root of graphing:</p>
<p>&middot; <strong>HL7v3 Interactions</strong> &ndash; These are messages that are triggered in reaction to an event that has occurred. These classes can be found in the RMIM.XX.YYYY.Interaction namespace and have names like REPC_IN000000UV (..rmim.xx.yyyy.interaction
 package in Java).</p>
<p>&middot; <strong>Entry Point Structures </strong>&ndash; These are special RMIM structures that have been marked as appropriate for the start of serialization. An example of this is the
<em>ClinicalDocument</em> class in the MARC.Everest.RMIM.UV.CDAr2 assembly (org.marc.everest.rmim.uv.cdar2.jar for Java). These are identified by the
<em>IsEntryPoint</em> property on the Structure attribute attached to the class definition.</p>
<p>Of course, choosing a structure depends entirely on the task at hand. If serializing some data for future reference, then any class may be selected. If the application is attempting to send a CCD, Referral or other clinical document, the
<em>ClinicalDocument</em> class from the CDA assembly might be appropriate.</p>
<p>This chapter will use the PRPA_IN201305UV02 message (find candidates) to illustrate the construction of an instance.</p>
<p>This guide doesn&rsquo;t make an assumption about the development environment being used, so all examples provided will simply assume a program with one class named Program in .NET or Java.</p>
<h2><a name="_Toc307767010"></a>Code the Instance</h2>
<h3>Add References</h3>
<p>Using any development environment, create a new project. The first step to creating an instance in Everest is to let your program know where the Everest code is located on your hard drive.</p>
<p>In most programming environments this is known as a reference. Everest libraries are installed in the &ldquo;lib&rdquo; folder of your Everest installation. In order to use Everest, the libraries listed below will need to be referenced by your project.</p>
<p><a name="_Ref352570401"></a></p>
<table border="1" width="369" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td valign="top" width="120">
<p><strong>Component</strong></p>
</td>
<td valign="top" width="247">
<p><strong>Assembly (.NET)</strong></p>
</td>
</tr>
<tr>
<td valign="top" width="122">
<p>Everest Core</p>
</td>
<td valign="top" width="249">
<p>MARC.Everest.dll</p>
</td>
</tr>
<tr>
<td valign="top" width="124">
<p>HL7v3 Structures</p>
</td>
<td valign="top" width="251">
<p>MARC&hellip;RMIM.UV.NE2008.dll</p>
</td>
</tr>
<tr>
<td valign="top" width="126">
<p>Data Types R1 Formatter</p>
</td>
<td valign="top" width="253">
<p>MARC...ters.XML.DataTypes.R1.dll</p>
</td>
</tr>
<tr>
<td valign="top" width="128">
<p>XML ITS 1.0 Formatter</p>
</td>
<td valign="top" width="255">
<p>MARC...Formatters.XML.ITS1.dll</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>Once these references are created for your project, you&rsquo;ll need to import the necessary namespaces into your program file. The example below illustrates the necessary code for referencing namespaces.</p>
<blockquote>
<pre>using MARC.Everest.DataTypes; // Everest Data Types <br>using MARC.Everest.RMIM.UV.NE2008; // Normative Ed. 2008 <br><br>using MARC.Everest.RMIM.UV.NE2008.Interactions; // Interactions <br><br>using MARC.Everest.RMIM.UV.NE2008.Vocabulary; // Vocabulary <br><br>using MARC.Everest.Connectors.File; // File Connector <br><br>using MARC.Everest; // Everest Namespace <br><br>using MARC.Everest.Formatters.XML.Datatypes.R1; // DT R1 formatter <br><br>using MARC.Everest.Formatters.XML.ITS1; // XML ITS1 Formatter</pre>
</blockquote>
<h3>Visual Studio Wizards</h3>
<p>When creating a new project in Microsoft Visual Studio 2008, 2010 or 2012, the manual adding of references and namespaces can be skipped. The Everest Framework contains several project templates that can greatly simplify the creation of an Everest project.</p>
<p>To create a new Everest project in Visual Studio, start a new project and select the Everest template parameters.</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=everest&DownloadId=1464780"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=everest&DownloadId=1464781" alt="image" width="489" height="204" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border:0px"></a></p>
<p>Select the &ldquo;Everest Console Application Wizard&rdquo; option and name your project. After clicking the &ldquo;create&rdquo; button, an Everest Wizard will appear which will let you select the release and supporting assemblies to reference.</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=everest&DownloadId=1464782"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=everest&DownloadId=1464783" alt="image" width="495" height="360" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border:0px"></a></p>
<p>After selecting the message type assembly and supporting libraries, click finish. You&rsquo;ll notice that Everest&rsquo;s wizard has automatically selected the most appropriate assemblies and added them to your project.</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=everest&DownloadId=1464784"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=everest&DownloadId=1464785" alt="image" width="402" height="351" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border:0px"></a></p>
<p>&nbsp;</p>
<h3>Create the Instance</h3>
<p>After the references and imports are completed the instance needs to be constructed. The interaction that is being created is a PRPA_IN201305UV02 interaction which should be shown in the help window as a find candidate query.</p>
<p>To create an instance of the interaction, a simple call to the constructor can be used. The &ldquo;Everything About RMIM Structures&rdquo; chapter (page 127) discusses more advanced methods of creating RMIM structures). The example below illustrates using
 the full constructor to create the instance.</p>
<blockquote>
<pre><a name="OLE_LINK2"></a><a name="OLE_LINK1"></a><font color="#000000">PRPA_IN201305UV02 instance = new PRPA_IN201305UV02(<br></font><br><font color="#000000">&nbsp;&nbsp; Guid.NewGuid(), // Every message needs a unique identifier<br> <br>&nbsp;&nbsp; DateTime.Now, // Identify when the message was created<br> <br>&nbsp;&nbsp; PRPA_IN201305UV02.GetInteractionId(), // Identify the interaction<br> <br>&nbsp;&nbsp; ProcessingID.Training, // Identify the process mode for the receiver<br> <br>&nbsp;&nbsp; &quot;I&quot;, // Identify the receive mode for the interaction<br> <br>&nbsp;&nbsp; AcknowledgementCondition.Always // Identify when we want a response<br> <br>);</font></pre>
</blockquote>
<h3>Setup a Formatter</h3>
<p>The process of formatting in Everest is flexible and permits the mixing of formatters into hosts and graph aides. In short, a host formatter is a stand-alone formatter that is used to graph any type of instance to the wire and has the capability to classify
 a type based on wire format data (i.e.: if root element is X then parse into Y). An example of a stand-alone formatter is the XML ITS 1.0 formatter.</p>
<p>Graph aides are formatters that cannot be used on their own and exist only to help the primary formatter. Graph aides are usually intended for data types or very few types that require special graphing considerations.</p>
<p>Formatters are covered in more depth in Chapter 5 of the Everest Developer&rsquo;s Guide. The example below illustrates the setting up of the XML ITS1 formatter with the Data Types R1 formatter aiding in the graphing process of data types.</p>
<blockquote>
<pre>var xmlIts1 = new XmlIts1Formatter();<br><br>xmlIts1.ValidateConformance = false;<br><br>xmlIts1.GraphAides.Add(new DatatypeFormatter());</pre>
</blockquote>
<h3>Save the Instance</h3>
<p>Everest is flexible in the facilities it provides for saving instances. Formatters can be used directly to save instances using streams, or they can be appended to a connector and instances can be &ldquo;sent&rdquo; via the connector to a file store (connectors
 are covered in more detail in Chapter 6 of the Everest Developer&rsquo;s Guide book).</p>
<p>The example below shows how to use the formatter to graph directly to the console window</p>
<blockquote>
<pre>Stream output = Console.OpenStandardOutput();<br><br>try<br>{<br>&nbsp;&nbsp;&nbsp; <br>     xmlIts1.Graph(output, instance);<br><br>}<br><br>finally<br><br>{<br><br>&nbsp;&nbsp;&nbsp;&nbsp; output.Close();<br><br>&nbsp;&nbsp;&nbsp; xmlIts1.Dispose();<br><br>}</pre>
</blockquote>
</div><div class="ClearBoth"></div>