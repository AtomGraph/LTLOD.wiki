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
      <td><a href="http://xmlns.com/foaf/spec/#term_Person">foaf:Person</a></td>
      <td></td>
    </tr>
    <tr>
      <td>Vardas</td>
      <td>Given name</td>
      <td><a href="http://xmlns.com/foaf/spec/#term_givenName">foaf:givenName</a></td>
      <td>string</td>
      <td></td>
    </tr>
    <tr>
      <td>Pavardė</td>
      <td>Family name</td>
      <td><a href="http://xmlns.com/foaf/spec/#term_familyName">foaf:familyName</a></td>
      <td>string</td>
      <td></td>
    </tr>
    <tr>
      <td>Gimimo data</td>
      <td>Birth date</td>
      <td><a href="http://dbpedia.org/ontology/birthDate">dbpedia-owl:birthDate</a></td>
      <td><a href="http://www.w3.org/TR/xmlschema-2/#date">xsd:date</a></td>
      <td></td>
    </tr>
    <tr>
      <td>Gimimo vieta</td>
      <td>Birth place</td>
      <td><a href="http://dbpedia.org/ontology/birthPlace">dbpedia-owl:birthPlace</a></td>
      <td>URI</td>
      <td><a href="http://dbpedia.org/ontology/Place">dbpedia-owl:Place</a></td>
    </tr>
    <tr>
      <td>Nuotrauka</td>
      <td>Image</td>
      <td><a href="http://xmlns.com/foaf/spec/#term_img">foaf:img</a></td>
      <td>URI</td>
      <td><a href="http://xmlns.com/foaf/spec/#term_Image">foaf:Image</a></td>
    </tr>
    <tr>
      <td>Dabartinės pareigos</td>
      <td>Holds post</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:holds">org:holds</a></td>
      <td>URI</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:Post">org:Post</a></td>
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

<pre><code>&lt;persons/Algirdas%20Butkevi%C4%8Dius#this&gt; a foaf:Person ;
	foaf:givenName "Algirdas" ;
	foaf:familyName "Butkevičius" ;
	dbpedia-owl:birthDate "1958-11-19"^^xsd:date ;
	dbpedia-owl:birthPlace &lt;http://dbpedia.org/resource/Radvili%C5%A1kis_district_municipality&gt; ;
	foaf:img &lt;http://www.algirdasbutkevicius.lt/images/biografija_00.jpg&gt; ;
	org:holds &lt;posts/Lietuvos%20Respublikos%20Ministras%20Pirmininkas#this&gt; ;
	foaf:homepage &lt;http://www.algirdasbutkevicius.lt&gt; ;
	foaf:isPrimaryTopicOf &lt;persons/Algirdas%20Butkevi%C4%8Dius&gt; ;
	owl:sameAs &lt;http://dbpedia.org/resource/Algirdas_Butkevi%C4%8Dius&gt; .</pre></code>