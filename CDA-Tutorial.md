<div class="wikidoc">
<h1>&nbsp;</h1>
<h1>Everest CDA Tutorial &ndash; Part 1 &ndash; The Header</h1>
<p>We&rsquo;ve been getting a lot of requests from our user community regarding the creation of CDA documents in Everest lately. This has been a tutorial that I&rsquo;ve been meaning to write for quite some time however never seemed to get a chance to sit down
 and put pen to paper (err keyboard to screen).</p>
<p>This tutorial will be a multi-part tutorial where we&rsquo;ll create a CDA document with some clinical data. I&rsquo;ll be using the Antepartum Summary (APS) profile from IHE&rsquo;s PCC technical framework to illustrate some of the basics of creating a
 CDA with sections. Note that the tutorial won&rsquo;t encapsulate the entire APS creation process, just the highlights.</p>
<h2>Scaffolding</h2>
<p>The first thing that I always do to make creating CDA&rsquo;s a little easier to some scaffolding code. For this project, we&rsquo;ll create a new Visual Studio console application and add references to:</p>
<ul>
<li>MARC.Everest.dll </li><li>MARC.Everest.RMIM.UV.CDAr2.dll </li><li>MARC.Everest.Formatters.XML.ITS1.dll </li><li>MARC.Everest.Formatters.XML.DT.R1.dll </li></ul>
<p>&nbsp;</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=everest&DownloadId=1522110"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=everest&DownloadId=1522111" alt="image" width="905" height="623" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border-width:0px"></a></p>
<h3>&nbsp;</h3>
<h3>Write a CDA Print Function</h3>
<p>One of the things we&rsquo;ll want to do is print, or save our CDA to the console or file. To do this, we&rsquo;ll create a static class called EverestUtils which contains some helper functions, I&rsquo;ve called my function PrintStructure:</p>
<p>&nbsp;</p>
<pre>/// &lt;summary&gt;
/// Print a structure to the console
/// &lt;/summary&gt;
public static void PrintStructure(IGraphable structure)
{
    // Create a formatter, this takes a model in memory and outputs it in XML
    using (XmlIts1Formatter fmtr = new XmlIts1Formatter())
    {
	fmtr.Settings = SettingsType.DefaultUniProcessor;
        // We want to use CDA data types
        using (ClinicalDocumentDatatypeFormatter dtfmtr = new ClinicalDocumentDatatypeFormatter())
        {
            // This is a good idea to prevent validation errors
            fmtr.ValidateConformance = false;
            // This instructs the XML ITS1 Formatter we want to use CDA datatypes
            fmtr.GraphAides.Add(dtfmtr);

            // Output in a nice indented manner
            using (XmlWriter xw = XmlWriter.Create(Console.Out, new XmlWriterSettings() { Indent = true }))
            {
                fmtr.Graph(xw, structure);
            }
        }
    }
}
</pre>
<p>&nbsp;</p>
<p>This function takes an IGraphable (known as a structure in Everest) and writes it to the console.</p>
<p>&nbsp;</p>
<h3>Model Classes</h3>
<p>One of the things we&rsquo;ll also need to do in our program is to pass complex data around such as information about people, locations, identifiers, etc. If we were doing a real integration, these would be your model classes from your internal data sources.
 I&rsquo;m just going to create a simple set of classes to store this data.</p>
<pre>public class PatientData
{
    public String GivenName { get; set; }
    public String FamilyName { get; set; }
    public DateTime DateOfBirth { get; set; }
    public String Address { get; set; }
    public String Gender { get; set; }
    public String Id { get; set; }
    public String MothersId { get; set; }
    public String MothersName { get; set; }
    public string City { get; set; }
    public string State { get; set; }
    public List&lt;keyvaluepair&gt;&lt;string   , string&gt;&gt; OtherIds { get; set; }
}

public class PhysicianData
{
    public string Name { get; set; }
    public string AddressLine { get; set; }
    public string City { get; set; }
    public string Postal { get; set; }
    public string Id { get; set; }
    public string PhysicianId { get; set; }
    public string[] PhysicianName { get; set; }
}
</pre>
<p>These classes are in no way complete and merely will be used to illustrate where data goes in the CDA.</p>
<h2>Creating the CDA</h2>
<p>In Everest, documents are constructed and stored in a ClinicalDocument instance. The ClinicalDocument instance represents the HL7 model for a CDA document. In order to make CDA construction a little easier I&rsquo;m going to write a class called CdaUtils
 which will be used throughout the rest of the tutorial to construct the pieces of a CDA.</p>
<h3>Identifiers</h3>
<p>Identifiers in CDA consist of two parts: a domain identifier in the form of an OID which identifies the organization or authority of an identity, and the identifier. These are represented in an Instance Identifier (II) as root and extension properties respectively.
 My data model uses a KeyValuePair&lt;String,String&gt; to hold this data, so we need to map it.</p>
<pre>/// &lt;summary&gt;
/// Translates a dictionary of oid/ids to a set of II
/// &lt;/summary&gt;
public static SET&lt;II&gt; CreateIdList(List&lt;KeyValuePair&lt;string, string&gt;&gt; identifiers)
{
    SET&lt;II&gt; retVal = new SET&lt;II&gt;();
    foreach (var id in identifiers)
        retVal.Add(new II(id.Key, id.Value));
    return retVal;

}</pre>
<h3>Create the CDA Header</h3>
<p>All CDA&rsquo;s (regardless of the template) will use the same model ClinicalDocument. In order to increase reuse, I&rsquo;m going to write a method called CreateCDAHeader which will be responsible for creating a CDA header in a generic way.</p>
<p>The first part of this function will create the ClinicalDocument object, and set some key properties. In a CDA these are title, template identifiers, confidentiality code, and date/time of creation.</p>
<pre>private static ClinicalDocument CreateCDA(LIST&lt;II&gt; templateIds, CE&lt;String&gt; code, ST title, TS docDate, PatientData recordTarget, PatientData motherOfRCT, PatientData fatherOfRCT, PhysicianData author, params Section[] sections)
{
    // First, we need to create a clinical document
    ClinicalDocument doc = new ClinicalDocument()
    {
        TemplateId = templateIds, // Identifiers
        Id = Guid.NewGuid(), // A unique id for the document
        Code = code, // The code for the document
        Title = title, // 
        TypeId = new II(&quot;2.16.840.1.113883.1.3&quot;, &quot;POCD_HD000040&quot;), // This value is static and identifies the HL7 type
        RealmCode = SET&lt;CS&lt;BindingRealm&gt;&gt;.CreateSET(BindingRealm.UniversalRealmOrContextUsedInEveryInstance), // This is UV some profiles require US
        EffectiveTime = docDate,
        ConfidentialityCode = x_BasicConfidentialityKind.Normal, // Confidentiality of data within the CDA
        LanguageCode = &quot;en-US&quot;, // Language of the CDA
    };
</pre>
<pre>&nbsp;</pre>
<p>&nbsp;</p>
<p>Next, the CDA will need to be assigned a patient. In HL7v3 speak this is the RecordTarget. The data for RecordTarget is passed as my PatientData object in my model. I will map this to the CDA RecordTarget</p>
<pre>// Next we need to append the RecordTarget to the CDA
RecordTarget rctPatient = new RecordTarget() {
    ContextControlCode = ContextControl.OverridingPropagating,
    PatientRole = new PatientRole() {
        Id = CreateIdList(recordTarget.OtherIds), // These are &quot;other MRNs&quot; we know about in the CDA
        Addr = SET&lt;AD&gt;.CreateSET(AD.FromSimpleAddress(PostalAddressUse.HomeAddress, recordTarget.Address, null, recordTarget.City, recordTarget.State, &quot;CA&quot;, null)), // We create the address from parts
        Patient = new Patient() {
            Name = SET&lt;PN&gt;.CreateSET(PN.FromFamilyGiven(EntityNameUse.Legal, recordTarget.FamilyName, recordTarget.GivenName)), // PAtient name
            AdministrativeGenderCode = recordTarget.Gender, // GEnder
            BirthTime = new TS(recordTarget.DateOfBirth, DatePrecision.Day) // Day of birth
        }
    }
};
// WE also need to add our local identifier (example: from our database/MRN) to the CDA
// You will need to use your own OID
rctPatient.PatientRole.Id.Add(new II(&quot;1.2.3.4.5.6&quot;, recordTarget.Id));

doc.RecordTarget.Add(rctPatient);</pre>
<pre>&nbsp;</pre>
<p>Next, we need to attach the Author data to the CDA, this is done via the Author property:</p>
<pre>// We now want to create an author
Author docAuthor = new Author() {
    ContextControlCode = ContextControl.AdditivePropagating,
    Time = docDate, // When the document was created
    AssignedAuthor = new AssignedAuthor() {
        Id = SET&lt;II&gt;.CreateSET(new II(&quot;1.2.3.4.5.6.1&quot;, author.PhysicianId)), // Physician's identifiers (or how we know the physician)
        Addr = new SET&lt;AD&gt;() { AD.FromSimpleAddress(PostalAddressUse.PhysicalVisit, author.AddressLine, null, author.City, &quot;ON&quot;, &quot;CA&quot;, author.Postal) }, // The author's address
        AssignedAuthorChoice = AuthorChoice.CreatePerson(
                    SET&lt;PN&gt;.CreateSET(PN.FromFamilyGiven(EntityNameUse.Legal, author.PhysicianName[0], author.PhysicianName[1])) // The author's name
                ),
        RepresentedOrganization = new Organization() {
            Id = new SET&lt;II&gt;(new II(&quot;1.2.3.4.5.6.2&quot;, author.OrgId)), // Organization the physician represents
            Name = SET&lt;ON&gt;.CreateSET(new ON(null, new ENXP[] { new ENXP(author.OrgName) })) // The name of the organization
        }
    }
};
doc.Author.Add(docAuthor);
</pre>
<pre>&nbsp;</pre>
<p>The next step is to assign a custodian. A custodian in CDA speak (paraphrasing) is the organization that is responsible for maintaining the document.</p>
<pre>// The document custodian is the source of truth for the document, i.e. the organization 
// that is responsible for storing/maintaining the document.
Custodian docCustodian = new Custodian(
        new AssignedCustodian(
            new CustodianOrganization(
                SET&lt;ii&gt;.CreateSET(new II(&quot;2.3.4.5.6.7&quot;, &quot;304930-3&quot;)),
                new ON(null, new ENXP[] { new ENXP(&quot;ACME Medical Centres&quot;) }),
                null,
                AD.FromSimpleAddress(PostalAddressUse.PhysicalVisit, &quot;123 Main St.&quot;, null, &quot;Hamilton&quot;, &quot;ON&quot;, &quot;CA&quot;, &quot;L0R2A0&quot;)
            )
        )
    );
doc.Custodian = docCustodian;
</pre>
<p>Next, the function will assign the Mother and Father of the patient if they&rsquo;re available, this process is similar to the record target and is done via the Participation property.</p>
<pre>// If the &quot;mother&quot; of the patient is provided, let's add the mother's data
if (motherOfRCT != null)
{
    doc.Participant.Add(new Participant1(ParticipationType.IND, ContextControl.OverridingNonpropagating, null, new IVL&lt;TS&gt;(new TS(recordTarget.DateOfBirth, DatePrecision.Year)), null)
    {
        AssociatedEntity = new AssociatedEntity(RoleClassAssociative.NextOfKin,
                CreateIdList(motherOfRCT.OtherIds),
                new CE&lt;string&gt;(&quot;MTH&quot;, &quot;2.16.840.1.113883.5.111&quot;, null, null, &quot;Mother&quot;, null),
                SET&lt;AD&gt;.CreateSET(AD.FromSimpleAddress(PostalAddressUse.HomeAddress, motherOfRCT.Address, null, motherOfRCT.City, motherOfRCT.State, &quot;CA&quot;, null)),
                SET&lt;TEL&gt;.CreateSET(new TEL() { NullFlavor = NullFlavor.NoInformation }),
                new Person(SET&lt;PN&gt;.CreateSET(PN.FromFamilyGiven(EntityNameUse.Legal, motherOfRCT.FamilyName, motherOfRCT.GivenName))),
                null)
    });
}

if (fatherOfRCT != null)
{
    doc.Participant.Add(new Participant1(ParticipationType.IND, ContextControl.OverridingNonpropagating, null, new IVL&lt;TS&gt;(new TS(recordTarget.DateOfBirth, DatePrecision.Year)), null)
    {
        AssociatedEntity = new AssociatedEntity(RoleClassAssociative.NextOfKin,
                CreateIdList(fatherOfRCT.OtherIds),
                new CE&lt;string&gt;(&quot;FTH&quot;, &quot;2.16.840.1.113883.5.111&quot;, null, null, &quot;Father&quot;, null),
                SET&lt;AD&gt;.CreateSET(AD.FromSimpleAddress(PostalAddressUse.HomeAddress, fatherOfRCT.Address, null, fatherOfRCT.City, fatherOfRCT.State, &quot;CA&quot;, null)),
                SET&lt;TEL&gt;.CreateSET(new TEL() { NullFlavor = NullFlavor.NoInformation }),
                new Person(SET&lt;PN&gt;.CreateSET(PN.FromFamilyGiven(EntityNameUse.Legal, fatherOfRCT.FamilyName, fatherOfRCT.GivenName))),
                null)
    });
}
</pre>
<p>Finally, the sections are added to the document (the ones that were passed in).</p>
<pre>    // Next we want to setup the body of the document
    doc.Component = new Component2(
        ActRelationshipHasComponent.HasComponent,
        true,
        new StructuredBody() // This document will be structured document
    );

    // Now we add the sections passed to us
    foreach (var sct in sections)
        doc.Component.GetBodyChoiceIfStructuredBody().Component.Add(new Component3(
            ActRelationshipHasComponent.HasComponent,
            true,
            sct));

    return doc;
}
</pre>
<h3>Create the APS Instance</h3>
<p>The next function in our CDA utility class will call the CreateCDA function to construct a CDA header which claims it is an Antepartum Summary (APS) document. It is possible to adapt this function to create any type of CDA template. This function understands
 &ldquo;father&rdquo; to mean father of the fetus (if applied). This is a special requirement of the IHE PCC APS profile.</p>
<pre>public static ClinicalDocument CreateAPSDocument(PatientData recordTarget, PatientData father, PhysicianData author, DateTime docDate, params Section[] sections)
{
    var doc = CreateCDA(
        LIST&lt;II&gt;.CreateList(new II(&quot;1.3.6.1.4.1.19376.1.5.3.1.1.2&quot;), new II(&quot;1.3.6.1.4.1.19376.1.5.3.1.1.11.2&quot;)),
        new CE&lt;String&gt;(&quot;57055-6&quot;, &quot;2.16.840.1.113883.6.1&quot;, &quot;LOINC&quot;, null, &quot;Antepartum Summary Note&quot;, null),
        &quot;Antepartum Summary&quot;,
        docDate,
        recordTarget,
        null,
        null,
        author,
        sections
        );

    // Father of fetus
    if (father != null)
    {
        SET&lt;II&gt; fatherIds = new SET&lt;II&gt;();
        foreach (var id in father.OtherIds)
            fatherIds.Add(new II(id.Key, id.Value));

        doc.Participant.Add(new Participant1(ParticipationType.IND, ContextControl.OverridingNonpropagating, null, new IVL&lt;TS&gt;(new TS(recordTarget.DateOfBirth, DatePrecision.Year)), null)
        {
            AssociatedEntity = new AssociatedEntity(RoleClassAssociative.NextOfKin,
                fatherIds,
                new CE&lt;string&gt;(&quot;xx-fatherofbaby&quot;, &quot;2.16.840.1.113883.6.96&quot;, null, null, &quot;Father of fetus&quot;, null),
                SET&lt;AD&gt;.CreateSET(AD.FromSimpleAddress(PostalAddressUse.HomeAddress, father.Address, null, father.City, father.State, &quot;CA&quot;, null)),
                SET&lt;TEL&gt;.CreateSET(new TEL() { NullFlavor = NullFlavor.NoInformation }),
                new Person(SET&lt;PN&gt;.CreateSET(PN.FromFamilyGiven(EntityNameUse.Legal, father.FamilyName, father.GivenName))),
                null)
        });
    }

    return doc;

}
</pre>
<h3>Gluing it Together</h3>
<p>The last step is to edit our main() function to actually create this CDA.</p>
<pre>static void Main(string[] args)
{
    PatientData pat = new PatientData()
    {
        Address = &quot;123 Main Street West&quot;,
        City = &quot;Hamilton&quot;,
        DateOfBirth = new DateTime(1995, 04, 03),
        FamilyName = &quot;Smith&quot;,
        Gender = &quot;F&quot;,
        GivenName = &quot;Sarah&quot;,
        Id = &quot;102-30343&quot;,
        OtherIds = new List&lt;keyvaluepair&gt;&lt;string  , string&gt;&gt;()
        {
            new KeyValuePair&lt;string  , string&gt;(&quot;2.16.2.3.2.3.2.4&quot;, &quot;123-231-435&quot;)
        },
        State = &quot;ON&quot;
    };

    PhysicianData aut = new PhysicianData()
    {
        AddressLine = &quot;35 King Street West&quot;,
        City = &quot;Hamilton&quot;,
        OrgId = &quot;123-1221&quot;,
        OrgName = &quot;Good Health Clinics&quot;,
        PhysicianId = &quot;1023433-ON&quot;,
        PhysicianName = new string[] { &quot;Dr.&quot;, &quot;Francis&quot;, &quot;F&quot;, &quot;Family&quot; },
        Postal = &quot;L0R2A0&quot;
    };

    // Create the CDA
    ClinicalDocument doc = CdaUtil.CreateAPSDocument(pat, null, aut, DateTime.Now);
    EverestUtils.PrintStructure(doc);
    Console.ReadKey();
}</pre>
<p>When we run the completed program the output will be shown on the console:</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=everest&DownloadId=1522112"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=everest&DownloadId=1522113" alt="image" width="1010" height="1331" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border:0px"></a></p>
<p>The next tutorial will illustrate how the document can be enriched with sections.</p>
</div><div class="ClearBoth"></div>