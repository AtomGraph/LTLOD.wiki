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
      <td><a href="http://www.w3.org/TR/vocab-org/#org:Membership">org:Membership</a></td>
      <td></td>
    </tr>
    <tr>
      <td>Narys</td>
      <td>Member</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:member">org:member</a></td>
      <td>URI</td>
      <td><a href="http://xmlns.com/foaf/spec/#term_Person">foaf:Person</a></td>
    </tr>
    <tr>
      <td>Organizacija</td>
      <td>Organization</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:organization">org:organization</a></td>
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
      <td>Periodas</td>
      <td>Member during</td>
      <td><a href="http://www.w3.org/TR/vocab-org/#org:memberDuring">org:memberDuring</a></td>
      <td>blank node</td>
      <td><a href="http://www.w3.org/TR/owl-time/">time:Interval</a></td>
    </tr>
  </tbody>
</table>

## Pavyzdys (Turtle)

<pre><code>[] a org:Membership;
    org:member &lt;persons/Algirdas%20Butkevi%C4%8Dius#this&gt; ;
    org:organization &lt;organizations/Lietuvos%20Respublikos%20Seimas#this&gt; ;
    org:role [ org:roleProperty org:memberOf ];
    org:memberDuring [ a time:Interval;
	time:hasBeginning [ time:inXSDDateTime "2008-11-17T00:00:00+02:00"^^xsd:dateTime ] ;
	time:hasEnd [ time:inXSDDateTime "2012-11-16T00:00:00+02:00"^^xsd:dateTime ]
	] .

[] a org:Membership;
    org:member &lt;persons/Algirdas%20Butkevi%C4%8Dius#this&gt; ;
    org:organization &lt;organizations/Lietuvos%20Respublikos%20Vyriausyb%C4%97#this&gt; ;
    org:role [ org:roleProperty org:headOf ] ;
    org:memberDuring [ a time:Interval;
	time:hasBeginning [ time:inXSDDateTime "2012-12-07T00:00:00+02:00"^^xsd:dateTime ]
	] .</pre></code>