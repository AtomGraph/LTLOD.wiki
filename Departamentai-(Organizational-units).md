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
      <td><a href="http://www.w3.org/TR/vocab-org/#org:OrganizationalUnit">org:OrganizationalUnit</a></td>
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
      <td>Priklauso organizacijai</td>
      <td>Unit of organization</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:unitOf">org:unitOf</a></td>
      <td>URI</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:Organization">org:Organization</a></td>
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

<pre><code>&lt;org-units/LR%20Seimo%20Teis%C4%97s%20departamentas#this&gt; a org:OrganizationalUnit ;
	dct:title "Lietuvos Respublikos Seimo Teisės departamentas"@lt, "Legal department of the Seimas of the Republic of Lithuania"@en ;
	org:unitOf &lt;organization/Lietuvos%20Respublikos%20Seimas#this&gt; ;
	foaf:homepage &lt;http://www3.lrs.lt/pls/inter/w5_show?p_r=3997&p_k=1&p_a=6&p_pad_id=16&p_kade_id=7&gt; ,
		&lt;http://www3.lrs.lt/pls/inter/w5_show?p_r=3997&p_k=2&p_a=6&p_pad_id=16&p_kade_id=7&gt; ;
	foaf:isPrimaryTopicOf &lt;unit/LR%20Seimo%20Teis%C4%97s%20departamentas&gt; .</pre></code>