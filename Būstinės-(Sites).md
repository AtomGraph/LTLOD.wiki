## Savybės

<table>
  <thead>
    <tr>
      <th>Savybė (LT)</th>
      <th>Savybė (EN)</th>
      <th>Property</th>
      <th>Datatype</th>
      <th>URI type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tipas</td>
      <td>Type</td>
      <td><a href="http://www.w3.org/TR/rdf-schema/#ch_type">rdf:type</a></td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:Site">org:Site</a></td>
      <td></td>
    </tr>
    <tr>
      <td>Pavadinimas</td>
      <td>Title</td>
      <td><a href="http://dublincore.org/documents/dcmi-terms/#terms-title">dct:title</a></td>
      <td>multi-language string</td>
      <td></td>
    </tr>
    <tr>
      <td>Unikalus pastato nr.</td>
      <td>Identifier</td>
      <td><a href="http://dublincore.org/documents/dcmi-terms/#terms-identifier">dct:identifier</a></td>
      <td><a href="http://www.w3.org/TR/xmlschema-2/#string">xsd:string</a></td>
      <td></td>
    </tr>
    <tr>
      <td>Miestas/vieta</td>
      <td>City/location</td>
      <td><a href="http://dbpedia.org/ontology/location">dbpedia-owl:location</a></td>
      <td>URI</td>
      <td><a href="http://dbpedia.org/ontology/Place">dbpedia-owl:Place</a></td>
    </tr>
    <tr>
      <td>Adresas</td>
      <td>Address</td>
      <td><a href="http://dbpedia.org/ontology/address">dbpedia-owl:address</a></td>
      <td><a href="http://www.w3.org/TR/xmlschema-2/#string">xsd:string</a></td>
      <td></td>
    </tr>
    <tr>
      <td>Postal code</td>
      <td>Pašto kodas</td>
      <td><a href="http://dbpedia.org/ontology/postalCode">dbpedia-owl:postalCode</a></td>
      <td><a href="http://www.w3.org/TR/xmlschema-2/#string">xsd:string</a></td>
      <td></td>
    </tr>
    <tr>
      <td>WWW svetainė</td>
      <td>Homepage</td>
      <td><a href="http://xmlns.com/foaf/spec/#term_homepage">foaf:homepage</a></td>
      <td>URI</td>
      <td><a href="http://xmlns.com/foaf/spec/#term_Document">foaf:Document</a></td>
    </tr>
    <tr>
      <td>Atitinkantis puslapis</td>
      <td>Is topic of</td>
      <td><a href="http://xmlns.com/foaf/spec/#term_isPrimaryTopicOf">foaf:isPrimaryTopicOf</a></td>
      <td>URI</td>
      <td><a href="http://xmlns.com/foaf/spec/#term_Document">foaf:Document</a></td>
    </tr>
    <tr>
      <td>Tas pats resursas</td>
      <td>Same resource as</td>
      <td><a href="http://www.w3.org/TR/owl-ref/#sameAs-def">owl:sameAs</a></td>
      <td>URI</td>
      <td></td>
    </tr>
  </tbody>
</table>

## Pavyzdys (Turtle)

<pre><code>&lt;organizations/Lietuvos%20Respublikos%20Vyriausyb%C4%97#this&gt; a org:FormalOrganization ;
	dct:title "Lietuvos Respublikos Vyriausybė"@lt, "Government of Lithuania"@en ;
	foaf:homepage &lt;http://vyriausybe.lt&gt; ;
	foaf:isPrimaryTopicOf &lt;organizations/Lietuvos%20Respublikos%20Vyriausyb%C4%97&gt; ;
	owl:sameAs &lt;http://dbpedia.org/resource/Government_of_Lithuania&gt; .

&lt;organizations/Lietuvos%20Respublikos%20Seimas#this&gt; a org:FormalOrganization ;
	dct:title "Lietuvos Respublikos Seimas"@lt, "Seimas of the Republic of Lithuania"@en ;
	org:identifier "188605295"^^xsd:string ;
	org:hasRegisteredSite &lt;site/44%2F132016#this&gt; ;
	foaf:homepage &lt;http://www.lrs.lt&gt; ;
	foaf:isPrimaryTopicOf &lt;organizations/Lietuvos%20Respublikos%20Seimas&gt; ;
	owl:sameAs &lt;http://dbpedia.org/resource/Seimas&gt; .

&lt;organizations/Lietuvos%20Bankas#this&gt; a org:FormalOrganization ;
	dct:title "Lietuvos Bankas"@lt, "Bank of Lithuania"@en ;
	org:identifier "188607684"^^xsd:string ;
	org:subOrganizationOf &lt;organizations/Lietuvos%20Respublikos%20Seimas#this&gt; ;
	org:hasRegisteredSite &lt;site/10%2F122434#this&gt; ;
	foaf:homepage &lt;http://www.lb.lt&gt; ;
	foaf:isPrimaryTopicOf &lt;organizations/Lietuvos%20Bankas&gt; ;
	owl:sameAs &lt;http://dbpedia.org/resource/Bank_of_Lithuania&gt; .</pre></code>