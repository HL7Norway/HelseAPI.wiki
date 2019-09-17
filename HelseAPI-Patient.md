<p>Denne profilen identifiserer ett sett med minimum forventninger&nbsp;til en <a href="http://hl7.org/fhir/R4/patient.html">Patient</a> ressurs, ved registrering, s&oslash;k og uthenting av demografi og annen administrativ informasjon om en enkelt pasient. Den definerer hvilke kjerneelementer, utvidelser, vokabularer og kodeverk som SKAL v&aelig;re tilstede n&aring;r man benytter denne profilen.</p>
<p><strong>Eksempelscenarioer:</strong></p>
<ul>
<li>Foresp&oslash;rsel om pasientens demografiske data ved hjelp av f&oslash;dselsnummer (FNR). FNR er identifiserbar ved identifier.system.</li>
<li><ac:inline-comment-marker ac:ref="b2276478-28b5-481e-806f-1a9f9f08d6ab">Foresp&oslash;rsel om pasientens demografiske data ved hjelp av etternavn og f&oslash;dselsdato</ac:inline-comment-marker></li>
<li>Referere fra andre ressurser<ac:inline-comment-marker ac:ref="b2276478-28b5-481e-806f-1a9f9f08d6ab"><br /></ac:inline-comment-marker></li></ul>
<h1>Obligatoriske elementer og terminologi</h1>
<p>F&oslash;lgende dataelementer er obligatoriske.</p>
<p><strong>Hver enkelt Patient m&aring; ha:</strong></p>
<ol>
<li>Identifikator, eksempelvis f&oslash;dselsnummer</li>
<li>Navn</li></ol>
<p>I tillegg, f&oslash;lgende dataelementer &quot;m&aring; st&oslash;ttes&quot; (<a href="http://www.hl7.org/fhir/us/core/guidance.html#must-support">Must Support</a>)</p>
<p><strong>Dersom data er tilgjengelig skal Patient inkludere:</strong></p>
<ol>
<li>F&oslash;dselsdato</li>
<li>Kj&oslash;nn</li></ol>
<p><strong>Profilspesifikk&nbsp;implementeringsveiledning</strong></p>
<ul>
<li>I henhold til&nbsp;<a href="https://lovdata.no/dokument/NL/lov/2002-06-07-19" class="external-link" rel="nofollow" style="letter-spacing: 0.0px;">lov om personnavn</a>&nbsp;er f&oslash;lgende kombinasjoner av HumanName.family lovlig:<br />
<ul>
<li>Hansen</li>
<li>Olsen-Hansen</li></ul></li></ul>
<h2>Eksempler</h2>
<ul>
<li><em>Legg inn link til eksempel</em></li></ul>
<h1>Formelle detaljer om profilen og profilinnhold</h1>
<p>Den offisielle URL-en for profilen er:&nbsp;<span class="nolink">http://hl7.no/fhir/StructureDefinition/no-helseapi-Patient</span></p>
<p>Publisert den (<em>en-eller-annen-dato</em>) (ev. <em>som et utkast</em>) av HL7 Norge teknisk styringskomite.</p>
<p>Denne profilen bygger p&aring; den norske basisprofilen <a href="https://simplifier.net/hl7norwayno-basis/no-basis-patient">no-basis-Patient</a>.</p>
<table class="wrapped"><colgroup><col /></colgroup>
<tbody>
<tr>
<th><span>Detaljert sammendrag</span></th></tr>
<tr>
<td>
<h2>Sammendrag av obligatoriske krav</h2>
<ol>
<li>&Eacute;n eller flere personidentifikatorer i Patient.identifier
<ul>
<li>Hver Patient.identifier m&aring; ha:
<ul>
<li>En identifier.system der f&oslash;lgende identifikatorserier er lovlig:
<ul>
<li>2.16.578.1.12.4.1.4.1 (f&oslash;dselsnummer)</li>
<li>2.16.578.1.12.4.1.4.2 (d-nummer)</li>
<li>2.16.578.1.12.4.1.4.3 (felles hjelpenummer)</li></ul></li>
<li>En identifier.value som er unik innenfor systemet</li></ul></li></ul></li>
<li>Ett eller flere navn i Patient.name
<ul>
<li>Hver Patient.name m&aring; ha:
<ul>
<li>En name.family</li>
<li>En name.given</li></ul></li></ul></li></ol>
<h2>Sammendrag av &quot;m&aring; st&oslash;ttes&quot; krav</h2>
<ol>
<li>En f&oslash;dselsdato i Patient.birthDate</li>
<li>Ett kj&oslash;nn i Patient.gender
<ul>
<li>Patient.gender er bundet til kodeverket <a href="http://hl7.org/fhir/R4/valueset-administrative-gender.html">AdministrativeGender</a></li></ul></li></ol></td></tr></tbody></table>
<h1 class="auto-cursor-target">Obligatoriske og anbefalte RESTful-interaksjoner</h1>
<p>Nedenfor finner du en oversikt over de RESTful FHIR-interaksjonene som er p&aring;krevet - for eksempel s&oslash;k, og les operasjoner - for denne profilen. Se samsvarkrav for en komplett liste av st&oslash;ttede RESTful-interaksjoner.</p>
<p>GET&nbsp;[base]/Patient/[id]</p>
<p><strong>Eksempel:</strong> GET&nbsp;[base]/Patient/504202</p>
<p><em>St&oslash;tte:</em> Obligatorisk</p>
<p><em>Implementeringsnotater:</em> Henter en enkelt Patient.</p>
<p>-----------------------------</p>
<p>POST [base]/Patient/_search{identifier=[system]|[code]}</p>
<p><strong>Eksempel:</strong></p>
<p>POST [base]/Patient/_search{identifier=urn:oid:2.16.578.1.12.4.1.4.1|13116900216}<br />Content-Type:&nbsp;application/x-www-form-urlencoded</p>
<p><em>St&oslash;tte:</em>&nbsp;Obligatorisk</p>
<p><em>Implementeringsnotater:</em>&nbsp;Henter en enkelt Patient ved hjelp av en identifikator som for eksempel f&oslash;dselsnummer, identifier (<a href="http://hl7.org/fhir/R4/search.html#token">hvordan utf&oslash;re et token-s&oslash;k</a>). S&oslash;ket utf&oslash;res ved bruk av HTTP-verbet POST og parameterne url-kodes p&aring; body i henhold til <span style="color: rgb(51,153,102);">application/x-www-form-urlencoded</span></p>
<p>-----------------------------</p>
<p>GET&nbsp;[base]/Patient?name=[string]&amp;birthdate=[date]</p>
<p><strong>Eksempel:</strong>&nbsp;GET&nbsp;[base]/Patient?name=Danser&amp;birthdate=1969-11-13</p>
<p><em>St&oslash;tte:</em>&nbsp;Obligatorisk</p>
<p><em>Implementeringsnotater:</em>&nbsp;S&oslash;k basert p&aring; minimum 2 pasientelementer, name (<a href="http://hl7.org/fhir/R4/search.html#string">hvordan utf&oslash;re et strengs&oslash;k</a>)&nbsp;og&nbsp;birthdate (<a href="http://hl7.org/fhir/R4/search.html#date">hvordan utf&oslash;re et datos&oslash;k</a>).</p>
<p>-----------------------------</p>
<p>GET&nbsp;[base]/Patient?name=[string]&amp;gender=[code]</p>
<p><strong>Eksempel:</strong>&nbsp;GET&nbsp;[base]/Patient?family=Danser&amp;gender=female</p>
<p><em>St&oslash;tte:</em>&nbsp;Obligatorisk</p>
<p><em>Implementeringsnotater:</em>&nbsp;S&oslash;k basert p&aring; minimum 2 pasientelementer, name (<a href="http://hl7.org/fhir/R4/search.html#string">hvordan utf&oslash;re et strengs&oslash;k</a>) og gender&nbsp;(<a href="http://hl7.org/fhir/R4/search.html#token">hvordan utf&oslash;re et token-s&oslash;k</a>).</p>
<p>-----------------------------</p>
<p>GET&nbsp;[base]/Patient?family=[string]&amp;gender=[code]</p>
<p><strong>Eksempel:</strong>&nbsp;GET&nbsp;[base]/Patient?family=Danser&amp;gender=female</p>
<p><em>St&oslash;tte:</em>&nbsp;B&oslash;r st&oslash;tte Patient-s&oslash;k p&aring; etternavn og kj&oslash;nn</p>
<p><em>Implementeringsnotater:</em>&nbsp;S&oslash;k basert p&aring; minimum 2 pasientelementer, family (<a href="http://hl7.org/fhir/R4/search.html#string">hvordan utf&oslash;re et strengs&oslash;k</a>)&nbsp;og&nbsp;gender&nbsp;(<a href="http://hl7.org/fhir/R4/search.html#token">hvordan utf&oslash;re et token-s&oslash;k</a>).</p>
<p>-----------------------------</p>
<p>GET&nbsp;[base]/Patient?given=[string]&amp;gender=[code]</p>
<p><strong>Eksempel:</strong>&nbsp;GET&nbsp;[base]/Patient?given=Line&amp;gender=female</p>
<p><em>St&oslash;tte:</em>&nbsp;B&oslash;r st&oslash;tte Patient-s&oslash;k p&aring; fornavn og kj&oslash;nn</p>
<p><em>Implementeringsnotater:</em>&nbsp;S&oslash;k basert p&aring; minimum 2 pasientelementer, given (<a href="http://hl7.org/fhir/R4/search.html#string">hvordan utf&oslash;re et strengs&oslash;k</a>) og gender&nbsp;(<a href="http://hl7.org/fhir/R4/search.html#token">hvordan utf&oslash;re et token-s&oslash;k</a>).</p>
<p><br /></p>
