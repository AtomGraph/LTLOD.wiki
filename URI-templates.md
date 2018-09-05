## URI pagal duomenų tipą

### Hash-URIs

<table>
  <thead>
    <tr>
      <th>Tipas</th>
      <th>Objekto URI template</th>
      <th>Puslapio URI template</th>
      <th>Pavyzdys</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="Asmenys-%28Persons%29">Asmenys</a></td>
      <td><code>/persons/{givenName}%20{familyName}#this</code></td>
      <td><code>/persons/{givenName}%20{familyName}</code></td>
      <td><a href="http://linkeddata.lt/persons/Algirdas%20Butkevi%C4%8Dius#this">http://linkeddata.lt/persons/Algirdas%20Butkevi%C4%8Dius#this</a></td>
    </tr>
    <tr>
      <td><a href="B%C5%ABstin%C4%97s-%28Sites%29">Būstinės</a></td>
      <td><code>/org-sites/{id}#this</code></td>
      <td><code>/org-sites/{id}</code></td>
      <td><a href="http://linkeddata.lt/org-sites/44%2F132016#this">http://linkeddata.lt/org-sites/44%2F132016#this</a></td>
    </tr>
    <tr>
      <td><a href="Departamentai-%28Organizational-units%29">Departamentai</a></td>
      <td><code>/org-units/{title}#this</code></td>
      <td><code>/org-units/{title}</code></td>
      <td><a href="http://linkeddata.lt/org-units/LR%20Seimo%20Teis%C4%97s%20departamentas#this">http://linkeddata.lt/org-units/LR%20Seimo%20Teis%C4%97s%20departamentas#this</a></td>
    </tr>
    <tr>
      <td><a href="%C4%AEmon%C4%97s-%28Business-entities%29">Įmonės</a></td>
      <td><code>/business-entities/{id}#this</code></td>
      <td><code>/business-entities/{id}</code></td>
      <td><a href="http://linkeddata.lt/business-entities/112021238#this">http://linkeddata.lt/business-entities/112021238#this</a></td>
    </tr>
    <tr>
      <td><a href="Klasifikacijos-%28Concept-schemes%29">Klasifikacijos</a></td>
      <td><code>/concept-schemes/{title}#this</code></td>
      <td><code>/concept-schemes/{title}</code></td>
      <td><a href="http://linkeddata.lt/concept-schemes/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as#this">http://linkeddata.lt/concept-schemes/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as#this</a></td>
    </tr>
    <tr>
      <td><a href="Klasifikacijos-%28Concept-schemes%29">Konceptai</a></td>
      <td><code>/concepts/{scheme}/{id}#this</code></td>
      <td><code>/concepts/{scheme}/{id}</code></td>
      <td><a href="http://linkeddata.lt/concepts/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as/505#this">http://linkeddata.lt/concepts/Turto%20deklaravimo%20pareigybi%C5%B3%20(prie%C5%BEas%C4%8Di%C5%B3)%20s%C4%85ra%C5%A1as/505#this</a></td>
    </tr>
    <tr>
      <td><a href="Organizacijos-%28Organizations%29">Organizacijos</a></td>
      <td><code>/organizations/{title}#this</code></td>
      <td><code>/organizations/{title}</code></td>
      <td><a href="http://linkeddata.lt/organizations/Lietuvos%20Respublikos%20Vyriausyb%C4%97#this">http://linkeddata.lt/organizations/Lietuvos%20Respublikos%20Vyriausyb%C4%97#this</a></td>
    </tr>
    <tr>
      <td><a href="Pareigos-%28Posts%29">Pareigos</a></td>
      <td><code>/org-posts/{title}#this</code></td>
      <td><code>/org-posts/{title}<code></td>
      <td><a href="http://linkeddata.lt/org-posts/Lietuvos%20Respublikos%20Ministras%20Pirmininkas#this">http://linkeddata.lt/org-posts/Lietuvos%20Respublikos%20Ministras%20Pirmininkas#this</a></td>
    </tr>
    <tr>
      <td><a href="">Viešieji pirkimai</a></td>
      <td><code>/public-contracts/{id}#this</code></td>
      <td><code>/public-contracts/{id}</code></td>
      <td><a href="http://linkeddata.lt/public-contracts/#this">http://linkeddata.lt/public-contracts/#this</a></td>
    </tr>
  </tbody>
</table>

_Svarbu_: Reikia skirti informacinius resursus (dokumentus) nuo realių objektų ir konceptų, kurie nėra prieinami internete (ir identifikuojami su `#this` URI gale).

## Nuorodos

* [Cool URIs for the Semantic Web](http://www.w3.org/TR/cooluris/)
* [Creating URIs](http://data.gov.uk/resources/uris)
* [Designing URI Sets for 
the UK Public Sector](http://www.cabinetoffice.gov.uk/sites/default/files/resources/designing-URI-sets-uk-public-sector.pdf)
* [Best Practices URI Construction](http://www.w3.org/2011/gld/wiki/223_Best_Practices_URI_Construction)
