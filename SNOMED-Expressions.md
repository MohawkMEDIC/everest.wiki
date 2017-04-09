<div class="wikidoc">
<p>First, I will provide a little bit of an overview. In HL7v3 clinical concepts within messages are represented using one of four different data types (two in the Data Types R2 specification). These are:</p>
<table border="0" width="597" cellspacing="0" cellpadding="2">
<tbody>
<tr>
<td valign="top" width="41"><strong>R1</strong></td>
<td valign="top" width="36"><strong>R2</strong></td>
<td valign="top" width="518"><strong>Summary</strong></td>
</tr>
<tr>
<td valign="top" width="41">CS</td>
<td valign="top" width="36">CS</td>
<td valign="top" width="518">Coded Simple - A simple code where only the code mnemonic is unknown</td>
</tr>
<tr>
<td valign="top" width="41">CV</td>
<td valign="top" width="36">CD.CV</td>
<td valign="top" width="518">Coded Value &ndash; A more complex code structure whereby the code system from which the mnemonic is taken is unknown at design time.</td>
</tr>
<tr>
<td valign="top" width="41">CE</td>
<td valign="top" width="36">CD.CE</td>
<td valign="top" width="518">Code with Equivalents &ndash; A CV instance where translations (or equivalents) can optionally be specified.</td>
</tr>
<tr>
<td valign="top" width="41">CD</td>
<td valign="top" width="36">CD</td>
<td valign="top" width="518">Concept Descriptor &ndash; A code mnemonic taken from a code system, optionally with one or more concept roles which qualify the primary code. For example, the code LEFT qualifies FOOT to mean LEFT FOOT.</td>
</tr>
<tr>
<td valign="top" width="41">CR</td>
<td valign="top" width="36">N/A</td>
<td valign="top" width="518">Concept Role - A name/value pair where the value concept qualifies the semantic meaning of the primary mnemonic by way of the named concept.</td>
</tr>
</tbody>
</table>
<p>Wait a minute! Notice some differences? Well, for starters CV and CE are no longer &quot;proper&quot; types according to the data types, they are flavors of CD. This is an appropriate change as they remain structurally identical to the R1 structures.</p>
<p><br>
The big change comes in the concept descriptor. Notice how the CR data type is not present in data types R2. When I first saw this I thought nothing of it, however when looking at how each are represented on the wire the difference is very pronounced.</p>
<p><br>
I'm a code kind of guy, so I thought I would explain this using code. First off, Everest uses a hybrid of DT R1 and R2, so the codified data types in Everest resemble those found in R1 (and are mapped to appropriate R2 flavors on formatting). With that in mind,
 let's represent the following example: &quot;severe burn on the skin between the fourth and fifth toes on the left side&quot;, in Everest.</p>
<p><br>
First, we create the primary code of &quot;burn&quot;:</p>
<pre><br>var burnCode = new CD&lt;string&gt;(&quot;284196006&quot;, &quot;2.16.840.1.113883.6.96&quot;) {<br>&nbsp;&nbsp;&nbsp; DisplayName = &quot;Burn of Skin&quot;,<br>&nbsp;&nbsp;&nbsp; CodeSystemName = &quot;SNOMED-CT&quot;,<br>&nbsp;&nbsp;&nbsp; CodeSystemVersion = &quot;2009&quot;<br>};</pre>
<p>Next, the we want to qualify &quot;Burn of Skin&quot; with a severity of &quot;Severe&quot;. This is accomplished by creating a CR instance:</p>
<pre><br>// Severity<br>var severityQualifier = new CR&lt;string&gt;(<br>new CV&lt;String&gt;(&quot;246112005&quot;, &quot;2.16.840.1.113883.6.96&quot;) <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; { DisplayName = &quot;Severity&quot; },<br>&nbsp;&nbsp; new CD&lt;String&gt;(&quot;24484000&quot;, &quot;2.16.840.1.113883.6.96&quot;) <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; { DisplayName = &quot;Severe&quot; }<br>);</pre>
<p><br>
Next, our code has a finding site. The burn was located on the skin between the fourth and fifth toes, so once again it is another CR instance:</p>
<pre><br>// Finding Site <br>var findingSiteQualifier = new CR&lt;String&gt;(<br>&nbsp;&nbsp;&nbsp; new CV&lt;String&gt;(&quot;363698007&quot;, &quot;2.16.840.1.113883.6.96&quot;) <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; { DisplayName = &quot;Finding Site&quot; },<br>&nbsp;&nbsp;&nbsp; new CD&lt;String&gt;(&quot;113185004&quot;, &quot;2.16.840.1.113883.6.96&quot;) <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; { DisplayName = &quot;Skin Between fourth and fifth toes&quot; }<br>);</pre>
<p><br>
Next, we want to describe the fact that the the burn was found on the skin between the fourth and fifth toes &quot;on the left hand side&quot;. Obviously we want to create another qualifier for this:</p>
<pre><br>// Laterality<br>var lateralityQualifier = new CR&lt;String&gt;(<br>new CV&lt;String&gt;(&quot;272741003&quot;, &quot;2.16.840.1.113883.6.96&quot;) <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; { DisplayName = &quot;Laterality&quot; },<br>new CD&lt;string&gt;(&quot;7771000&quot;, &quot;2.16.840.1.113883.6.96&quot;) <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; { DisplayName = &quot;Left Side&quot; }<br>);</pre>
<p><br>
But how would we structure these concept roles to describe the situation? First we have to look at each term and ask the question, &quot;What does this qualify&quot;. So, for example, does &quot;Laterality of Left Side&quot; qualify the burn? Technically no, the laterality qualifies
 the finding site (i.e.: We found the burn on the toes on the left hand side). So we want to add the lateralityQualifier to the findingSiteQualifier's value:</p>
<pre><br>// Laterality applies to the finding site<br>findingSiteQualifier.Value.Qualifier = new LIST&lt;CR&lt;string&gt;&gt;() { lateralityQualifier };</pre>
<p><br>
What does finding site qualify? Technically finding doesn't qualify the severity it qualifies the primary code (i.e.: The burn was &quot;found on&quot; the skin&hellip;), and the same with applies to the severity (i.e.: We didn't find a severe skin between toes, we found
 a severe burn). So we add these two qualifiers to the primary code:</p>
<pre><br>// Finding site and severity apply to primary code<br>burnCode.Qualifier = new LIST&lt;CR&lt;string&gt;&gt;() {<br>severityQualifier,<br>findingSiteQualifier<br>};</pre>
<p><br>
Now comes the easy part, when we format the data type using data types R1 formatter:</p>
<pre><br>var formatter = new MARC.Everest.Formatters.XML.ITS1.Formatter();<br>formatter.ValidateConformance = false;<br>formatter.GraphAides.Add(<br>&nbsp;&nbsp;&nbsp; typeof(MARC.Everest.Formatters.XML.Datatypes.R1.DatatypeFormatter)<br>);<br>// Setup the writer<br>StreamWriter sw = new StreamWriter(&quot;C:\\temp\\temp.xml&quot;);<br>XmlWriter xw = XmlWriter.Create(sw, new XmlWriterSettings() { Indent = true });<br>XmlStateWriter xsw = new XmlStateWriter(xw);<br>// Format and produce the XML file<br>try<br>{<br>&nbsp;&nbsp;&nbsp; xsw.WriteStartElement(&quot;code&quot;, &quot;urn:hl7-org:v3&quot;);&nbsp;&nbsp; xsw.WriteAttributeString(&quot;xmlns&quot;, &quot;xsi&quot;, null, <a href="http://www.w3.org/2001/XMLSchema-instance">http://www.w3.org/2001/XMLSchema-instance</a>);<br>&nbsp;&nbsp;&nbsp; var p = formatter.Graph(xsw, burnCode);&nbsp;&nbsp; sw.WriteEndElement();<br>}<br>finally<br>{&nbsp;&nbsp;&nbsp; xw.Close();&nbsp;&nbsp;&nbsp; sw.Flush();<br>&nbsp;&nbsp;&nbsp; formatter.Dispose();<br>}</pre>
<p><br>
The output of this is the following XML:</p>
<pre>&lt;code code=&quot;284196006&quot; codeSystem=&quot;2.16.840.1.113883.6.96&quot; codeSystemName=&quot;SNOMED-CT&quot; codeSystemVersion=&quot;2009&quot; displayName=&quot;Burn of Skin&quot;&gt;<br>&lt;qualifier inverted=&quot;false&quot;&gt;<br>&lt;name code=&quot;246112005&quot; codeSystem=&quot;2.16.840.1.113883.6.96&quot;<br>displayName=&quot;Severity&quot; /&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;value code=&quot;24484000&quot; codeSystem=&quot;2.16.840.1.113883.6.96&quot; <br>displayName=&quot;Severe&quot; /&gt;<br>&nbsp;&nbsp; &lt;/qualifier&gt;<br>&nbsp;&nbsp; &lt;qualifier inverted=&quot;false&quot;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;name code=&quot;363698007&quot; codeSystem=&quot;2.16.840.1.113883.6.96&quot; <br>displayName=&quot;Finding Site&quot; /&gt;<br>&lt;value code=&quot;113185004&quot; codeSystem=&quot;2.16.840.1.113883.6.96&quot; <br>displayName=&quot;Skin Between fourth and fifth toes&quot;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;qualifier inverted=&quot;false&quot;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;name code=&quot;272741003&quot; codeSystem=&quot;2.16.840.1.113883.6.96&quot; <br>displayName=&quot;Laterality&quot; /&gt;<br>&lt;value code=&quot;7771000&quot; codeSystem=&quot;2.16.840.1.113883.6.96&quot; <br>displayName=&quot;Left Side&quot; /&gt;<br>&lt;/qualifier&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;/value&gt;<br>&lt;/qualifier&gt;<br>&lt;/code&gt;</pre>
<p><br>
But as I mentioned previously, CR is not supported in DT R2. So the question arises, &quot;How do I qualify a code in HL7v3 DT R2?&quot;. Well, the answer is not so simple. In DT R2, the concepts for SNOMED terms are described using an expression language defined by
 IHTSDO. The SNOMED expression for our scenario is:</p>
<pre><br>284196006|Burn of Skin|:{246112005|Severity|=24484000|Severe|,363698007|Finding Site|=(113185004|Skin Between fourth and fifth toes|:272741003|Laterality|=7771000|Left|)}</pre>
<p><br>
Intuitive right? Not really. So how do I represent this in a CD instance? Well, the answer is really ugly, and in my opinion violates first normal form (I will post an opinion post later about my thoughts of using 1NF in XML and how I think standards bodies
 seem to have forgotten it). <br>
Anyways, so what is this supposed to look like in DT R2? The answer is below:</p>
<pre><br>&lt;code code=&quot;284196006:{246112005=24484000,363698007=(113185004:272741003=7771000)}&quot; <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; codeSystem=&quot;2.16.840.1.113883.6.96&quot; <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; codeSystemName=&quot;SNOMED-CT&quot; <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; codeSystemVersion=&quot;2009&quot;&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &lt;displayName value=&quot;Burn of Skin&quot;/&gt;<br>&lt;/code&gt;</pre>
<p><br>
I warned you it wasn't pretty. So how do you get Everest to format a concept descriptor like this? Well, the answer is simple, change this line of code:</p>
<pre><br>// Old Line: formatter.GraphAides.Add(typeof(MARC.Everest.Formatters.XML.Datatypes.R1.DatatypeFormatter));<br>formatter.GraphAides.Add(typeof(MARC.Everest.Formatters.XML.Datatypes.R2.DatatypeR2Formatter));</pre>
<p><br>
And Everest will automatically handle the generation of these expressions for SNOMED concepts. Parsing? It is the same. Everest 1.0's data types R2 formatter has been developed so that you are shielded from having to understand the complexities of SNOMED expressions.</p>
<p><br>
As a matter of fact, when parsing a SNOMED concept with an SNOMED expression, Everest will construct the appropriate hierarchy of concept roles for you.<br>
What do I think of this change in HL7? I think it was pointless, and simply over-complicates processing of XML instances. In my opinion, there is no need to mix the hierarchical language of SNOMED expressions as an attribute within the hierarcal container of
 XML. At least a framework like Everest has enough logic in the formatting of codes to shield the developer from changes like this.<br>
Next time, I'm going to blog about a good change in R2, changes in the continuous set expression data types (SXPR).</p>
</div><div class="ClearBoth"></div>