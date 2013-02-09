## Savybės

<table>
  <thead>
    <tr>
      <th>Savybė (LT)</th>
      <th>Savybė (EN)</th>
      <th>Property</th>
      <th>Object type</th>
      <th>Object URI type</th>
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

<pre><code>&lt;org-sites/44%2F132016#this&gt; a org:Site ;
	dct:title "Seimo rūmai"@lt, "Seimas Palace"@en ;
	dct:identifier "44/132016" ;
	dbpedia-owl:location &lt;http://dbpedia.org/resource/Vilnius&gt; ;
	dbpedia-owl:address "Gedimino pr. 53"^^xsd:string ;
	dbpedia-owl:postalCode "LT-01109"^^xsd:string ;
	foaf:homepage &lt;http://www3.lrs.lt/pls/inter/w5_show?p_r=4056&p_d=49134&p_k=1&gt; ;
	foaf:isPrimaryTopicOf &lt;site/44%2F132016&gt; ;
	owl:sameAs &lt;http://dbpedia.org/resource/Seimas_Palace&gt; .

&lt;org-sites/10%2F122434#this&gt; a org:Site ;
	dct:identifier "10/122434" ;
	dbpedia-owl:location &lt;http://dbpedia.org/resource/Vilnius&gt; ;
	dbpedia-owl:address "Gedimino pr. 6"^^xsd:string ;
	dbpedia-owl:postalCode "LT-01103"^^xsd:string ;
	foaf:isPrimaryTopicOf &lt;site/10%2F122434&gt; .</pre></code>