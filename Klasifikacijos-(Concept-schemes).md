## Savybės

### Klasifikacijos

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
      <td><a href="http://www.w3.org/TR/skos-reference/#ConceptScheme">skos:ConceptScheme</a></td>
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

### Konceptai

<table>
  <thead>
    <tr>
      <th>Savybė (LT)</th>
      <th>Savybė (EN)</th>
      <th>Property</th>
      <th>Object</th>
      <th>Object URI type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tipas</td>
      <td>Type</td>
      <td><a href="http://www.w3.org/TR/rdf-schema/#ch_type">rdf:type</a></td>
      <td><a href="http://www.w3.org/TR/skos-reference/#Concept">skos:Concept</a></td>
      <td></td>
    </tr>
    <tr>
      <td>Pavadinimas</td>
      <td>Title</td>
      <td><a href="http://www.w3.org/TR/skos-reference/#prefLabel">skos:prefLabel</a></td>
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
      <td>Pirmo lygio konceptas klasifikacijoje</td>
      <td>Top concept of</td>
      <td><a href="http://www.w3.org/TR/skos-reference/#topConceptOf">skos:topConceptOf</a></td>
      <td>URI</td>
      <td><a href="http://www.w3.org/TR/skos-reference/#ConceptScheme">skos:ConceptScheme</a></td>
    </tr>
    <tr>
      <td>Platesnis konceptas</td>
      <td>Broader concept</td>
      <td><a href="http://www.w3.org/TR/skos-reference/#broader">skos:broader</a></td>
      <td>URI</td>
      <td><a href="http://www.w3.org/TR/skos-reference/#Concept">skos:Concept</a></td>
    </tr>
    <tr>
      <td>Siauresnis konceptas</td>
      <td>Narrower concept</td>
      <td><a href="http://www.w3.org/TR/skos-reference/#narrower">skos:narrower</a></td>
      <td>URI</td>
      <td><a href="http://www.w3.org/TR/skos-reference/#Concept">skos:Concept</a></td>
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

<pre><code>&lt;concept-schemes/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as#this&gt; a skos:ConceptScheme ;
	dct:title "Turto deklaravimo pareigybių (priežasčių) sąrašas"@lt ;
	foaf:homepage &lt;http://nauja.vmi.lt/cms/web/kmdb/1.5.2.4/-/asset_publisher/0OhS/content/1000118226/10174&gt; ;
	foaf:isPrimaryTopicOf &lt;concept-schemes/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as&gt; .

&lt;concepts/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as/505#this&gt; a skos:Concept ;
	skos:prefLabel "Lietuvos Respublikos Ministras Pirmininkas ir ministrai, viceministrai, ministerijų kancleriai"@lt ;
	skos:inScheme &lt;concept-schemes/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as#this&gt; ;
	skos:topConceptOf &lt;concept-schemes/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as#this&gt; ;
	dct:identifier "505"^^xsd:string .

&lt;posts/Lietuvos%20Respublikos%20Ministras%20Pirmininkas#this&gt; a skos:Concept ;
	skos:prefLabel "Lietuvos Respublikos Ministras Pirmininkas"@lt , "Prime Minister of Lithuania"@en ;
	skos:inScheme &lt;concept-schemes/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as#this&gt; ;
	skos:broader &lt;concepts/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as/505#this&gt; .</pre></code>