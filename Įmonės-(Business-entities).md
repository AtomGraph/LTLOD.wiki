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
      <td><a href="http://www.heppnetz.de/ontologies/goodrelations/v1.html#BusinessEntity">gr:BusinessEntity</a></td>
      <td></td>
    </tr>
    <tr>
      <td>Pavadinimas</td>
      <td>Title</td>
      <td><a href="http://www.heppnetz.de/ontologies/goodrelations/v1.html#name">gr:name</a></td>
      <td>string</td>
      <td></td>
    </tr>
    <tr>
      <td>Įmonės (mokesčių mokėtojo) kodas</td>
      <td>Tax ID</td>
      <td><a href="http://www.heppnetz.de/ontologies/goodrelations/v1.html#taxID">gr:taxID</a></td>
      <td><a href="http://www.w3.org/TR/xmlschema-2/#string">xsd:string</a></td>
      <td></td>
    </tr>
    <tr>
      <td>PVM mokėtojo kodas</td>
      <td>VAT ID</td>
      <td><a href="http://www.heppnetz.de/ontologies/goodrelations/v1.html#vatID">gr:vatID</a></td>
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

<pre><code>&lt;business-entity/Lietuvos%20Respublikos%20Ministras%20Pirmininkas#this&gt; a org:Post ;
	dct:title "Lietuvos Respublikos Ministras Pirmininkas"@lt , "Prime Minister of Lithuania"@en ;
	org:postIn &lt;organization/Lietuvos%20Respublikos%20Vyriausyb%C4%97#this&gt; ;
	org:role [ org:roleProperty org:headOf ] ;
	foaf:homepage &lt;http://ministraspirmininkas.lt&gt; ;
	foaf:isPrimaryTopicOf &lt;org-posts/Lietuvos%20Respublikos%20Ministras%20Pirmininkas&gt; ;
	owl:sameAs &lt;http://dbpedia.org/resource/Prime_Minister_of_Lithuania&gt; .</pre></code>