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
      <td><a href="http://www.w3.org/TR/vocab-org/#org:Post">org:Post</a><br/>
        <a href="http://www.w3.org/TR/skos-reference/#Concept">skos:Concept</a></td>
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
      <td>Priklauso klasifikacijai</td>
      <td>In concept scheme</td>
      <td><a href="http://www.w3.org/TR/skos-reference/#inScheme">skos:inScheme</a></td>
      <td>URI</td>
      <td><a href="http://www.w3.org/TR/skos-reference/#ConceptScheme">skos:ConceptScheme</a></td>
    </tr>
    <tr>
      <td>Pareigos organizacijoje</td>
      <td>Post in</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:postIn">org:postIn</a></td>
      <td>URI</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:Organization">org:Organization</a></td>
    </tr>
    <tr>
      <td>Rolė</td>
      <td>Role</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:role">org:role</a></td>
      <td>blank node</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:Role">org:Role</a></td>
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

<pre><code>&lt;posts/Lietuvos%20Respublikos%20Ministras%20Pirmininkas#this&gt; a org:Post ;
	dct:title "Lietuvos Respublikos Ministras Pirmininkas"@lt , "Prime Minister of Lithuania"@en ;
	dct:identifier "505"^^xsd:string ;
	org:postIn &lt;organization/Lietuvos%20Respublikos%20Vyriausyb%C4%97#this&gt; ;
	org:role [ org:roleProperty org:headOf ] ;
	foaf:homepage &lt;http://ministraspirmininkas.lt&gt; ;
	foaf:isPrimaryTopicOf &lt;posts/Lietuvos%20Respublikos%20Ministras%20Pirmininkas&gt; ;
	owl:sameAs &lt;http://dbpedia.org/resource/Prime_Minister_of_Lithuania&gt; .</pre></code>