<p>Denne seksjonen beskriver konformitetskravene HelseAPI tjenere og HelseAPI klienter. Identifiserer hvilke profiler, RESTful operasjoner og s&oslash;keparametere som M&Aring; st&oslash;ttes. NB: De individuelle HelseAPI profilene setter krav til strukturelle begrensninger og terminologibindinger.</p>
<h1>Konformitetskrav for HelseAPI tjenere</h1>
<ul>
<li>FHIR versjon: 4.0.0</li>
<li>St&oslash;ttede formater: xml, json</li>
<li>Publisert: (<em>en-eller-annen-dato</em>)</li>
<li>Publisert av: HL7 Norge - Teknisk styringskommit&eacute;</li></ul>
<p>Denne seksjonen beskriver de forventede kapabilitetene til en HelseAPI tjener som skal s&oslash;rge for &aring; svare p&aring; foresp&oslash;rsler fra HelseAPI klienter.</p>
<h2>Oppf&oslash;rsel</h2>
<p>Beskrivelse:</p>
<p>HelseAPI tjenere SKAL:</p>
<ul>
<li>St&oslash;tte ressursprofilen HelseAPI Patient.</li>
<li>Implementere RESTful-oppf&oslash;rsel slik den er beskrevet i FHIR spesifikasjonen.</li>
<li>Kunne returnere f&oslash;lgende HTTP-statuskoder
<ul>
<li>200 - OK: Operasjonen var en suksess</li>
<li>400 - Bad Request: Ressursen kan ikke parses eller feilet en eller flere valideringsregler</li>
<li>401 - Unauthorized: Foresp&oslash;rselen manglet n&oslash;dvendig autorisasjon</li>
<li>404 - Not Found: Ressurstypen st&oslash;ttes ikke / endepunktet eksisterer ikke</li>
<li>410 - Gone: Ressursen er slettet</li></ul></li>
<li>St&oslash;tte ressursformatet <em>json</em> for alle HelseAPI interaksjoner.</li>
<li>Deklarere en CapabilityStatement som identifiserer profiler, operasjoner og s&oslash;keparametere som HelseAPI tjeneren st&oslash;tter.</li></ul>
<p>HelseAPI tjenere BURDE:</p>
<ul>
<li>St&oslash;tte ressursformatet <em>xml</em> for alle HelseAPI interaksjoner.</li>
<li>Angi hvilken HelseAPI profil tjeneren konformer til ved &aring; angi FHIR meta.profile attributtet for hver instans.</li></ul>
<h2>Sikkerhet</h2>
<p>HelseAPI tjenere SKAL:</p>
<ul>
<li>Implementere sikkerhetskravene slik de er dokumentert i seksjonen <ac:link><ri:page ri:content-title="Sikkerhet" /></ac:link>.</li>
<li>Sikre at hver API-foresp&oslash;rsel inkluderer en gyldig Authorization token:&nbsp;<span>Authorization: Bearer {server-specific-token-here}</span></li>
<li>Avvise uautoriserte foresp&oslash;rsler ved &aring; returnere en HTTP 401 Unauthorized eller 404 Not Found statuskode i henhold til seksjonen som omhandler responsh&aring;ndtering ved tilgangsnekt.</li></ul>
<h2>Profilinteraksjon</h2>
<ul>
<li>HelseAPI tjenere SKAL&nbsp;tilgjengeliggj&oslash;re&nbsp;interaksjonene <a href="http://hl7.org/fhir/R4/http.html#read">read</a> og <a href="http://hl7.org/fhir/R4/http.html#search">search</a>.</li>
<li>HelseAPI tjenere BURDE&nbsp;tilgjengeliggj&oslash;re interaksjonene <a href="http://hl7.org/fhir/R4/http.html#vread">vread</a> og <a href="http://hl7.org/fhir/R4/http.html#history">history-instance</a>.</li></ul>
<h3>S&oslash;keparametere</h3>
<table><colgroup><col /><col /><col /></colgroup>
<tbody>
<tr>
<th>Ressurstype</th>
<th>St&oslash;ttede profiler</th>
<th>St&oslash;ttede s&oslash;k</th></tr>
<tr>
<td>Patient</td>
<td><ac:link><ri:page ri:content-title="HelseAPI Patient" /></ac:link></td>
<td><span>identifier, </span>name, family, given, gender, birthdate, name + gender, name + birthdate, family + gender, given + gender</td></tr>
<tr>
<td colspan="1">Practitioner</td>
<td colspan="1"><ac:link><ri:page ri:content-title="HelseAPI Practitioner" /></ac:link></td>
<td colspan="1"><span>identifier, </span><span>name</span></td></tr>
<tr>
<td colspan="1">Organization</td>
<td colspan="1"><ac:link><ri:page ri:content-title="HelseAPI Organization" /></ac:link></td>
<td colspan="1">identifier, name, address</td></tr></tbody></table>
<h2>Patient</h2>
<p>Profiler:&nbsp;<ac:link><ri:page ri:content-title="HelseAPI Patient" /></ac:link></p>
<p>Interaksjoner og s&oslash;kekriterier:</p>
<ol>
<li>En HelseAPI tjener SKAL kunne returnere en pasient&nbsp;ved hjelp av f&oslash;lgende interaksjon:<br />GET&nbsp;[base]/Patient/[id]</li>
<li>En HelseAPI tjener SKAL kunne returnere en pasient ved hjelp av en identifikator:<br />POST&nbsp;[base]/Patient?identifier=[system]|[code]</li>
<li>En HelseAPI tjener SKAL kunne returnere en pasient n&aring;r et minimum av 2 av f&oslash;lgende s&oslash;keparametere er samtidig tilstede:<br />
<ul>
<li>name</li>
<li>gender</li>
<li>birthdate
<ul>
<li>F.eks:<br />GET&nbsp;[base]/Patient?name=[string]&amp;gender=[token]</li></ul></li></ul></li></ol>
<p>S&oslash;keparametere:</p>
<table><colgroup><col /><col /><col /></colgroup>
<tbody>
<tr>
<th>Konformitet</th>
<th>Parameter</th>
<th>Type</th></tr>
<tr>
<td colspan="1">SKAL</td>
<td colspan="1">identifier</td>
<td colspan="1">token</td></tr>
<tr>
<td>SKAL</td>
<td>name</td>
<td>string</td></tr>
<tr>
<td colspan="1">SKAL</td>
<td colspan="1">family + gender</td>
<td colspan="1">string + token</td></tr>
<tr>
<td colspan="1">SKAL</td>
<td colspan="1">given + gender</td>
<td colspan="1"><span>string + token</span></td></tr>
<tr>
<td colspan="1">SKAL</td>
<td colspan="1">name + gender</td>
<td colspan="1"><span>string + token</span></td></tr>
<tr>
<td colspan="1">SKAL</td>
<td colspan="1">name + birthdate</td>
<td colspan="1">string + date</td></tr></tbody></table>
<h2>Practitioner</h2>
<p>Profiler:&nbsp;<ac:link><ri:page ri:content-title="HelseAPI Practitioner" /></ac:link></p>
<p>Interaksjoner og s&oslash;kekriterier:</p>
<ol>
<li>En HelseAPI tjener SKAL kunne returnere et helsepersonell ved hjelp av f&oslash;lgende interaksjon:<br />GET&nbsp;[base]/Practitioner/[id]</li>
<li>En HelseAPI tjener SKAL kunne returnere et helsepersonell ved hjelp av en identifikator:<br />POST&nbsp;[base]/Practitioner?identifier=[system]|[code]</li>
<li>En HelseAPI tjener SKAL kunne returnere et helsepersonell ved hjelp av et navn:<br />GET&nbsp;[base]/Practitioner?family=[string]&amp;given=[string]</li></ol>
<p>S&oslash;keparametere:</p>
<table><colgroup><col /><col /><col /></colgroup>
<tbody>
<tr>
<th>Konformitet</th>
<th>Parameter</th>
<th>Type</th></tr>
<tr>
<td>SKAL</td>
<td>identifier</td>
<td>token</td></tr>
<tr>
<td colspan="1">SKAL</td>
<td colspan="1">name</td>
<td colspan="1">string</td></tr></tbody></table>
<h2>Organization</h2>
<p>Profiler:&nbsp;<ac:link><ri:page ri:content-title="HelseAPI Organization" /></ac:link></p>
<p>Interaksjoner og s&oslash;kekriterier:</p>
<ol>
<li>En HelseAPI tjener SKAL kunne returnere en organisasjon ved hjelp av f&oslash;lgende interaksjon:<br />GET&nbsp;[base]/Organization/[id]</li>
<li>En HelseAPI tjener SKAL kunne returnere en organisasjon&nbsp;ved hjelp av en identifikator:<br />GET&nbsp;[base]/Organization?identifier=[system]|[code]</li>
<li>En HelseAPI tjener SKAL kunne returnere&nbsp;en organisasjon&nbsp;ved hjelp av et navn:<br />GET&nbsp;[base]/Organization?name=[string]</li>
<li>En HelseAPI tjener BURDE kunne returnere&nbsp;en organisasjon&nbsp;ved hjelp av en adresse:<br />GET&nbsp;[base]/Organization?address=[string]</li></ol>
<p>S&oslash;keparametere:</p>
<table><colgroup><col /><col /><col /></colgroup>
<tbody>
<tr>
<th>Konformitet</th>
<th>Parameter</th>
<th>Type</th></tr>
<tr>
<td>SKAL</td>
<td>identifier</td>
<td>token</td></tr>
<tr>
<td colspan="1">SKAL</td>
<td colspan="1">name</td>
<td colspan="1">string</td></tr>
<tr>
<td colspan="1">BURDE</td>
<td colspan="1">address</td>
<td colspan="1">string</td></tr></tbody></table>
<h1>Konformitetskrav for HelseAPI klienter</h1>
<ul>
<li>FHIR versjon: 4.0.0</li>
<li>St&oslash;ttede formater: xml, json</li>
<li>Publisert: (<em>en-eller-annen-dato</em>)</li>
<li>Publisert av:&nbsp;HL7 Norge - Teknisk styringskommit&eacute;</li></ul>
<p>Denne seksjonen beskriver de forventede kapabilitetene til en HelseAPI klient som er ansvarlig for &aring; opprette og initiere foresp&oslash;rsler om informasjon for en gitt pasient. Den komplette listen av FHIR profiler, RESTful interaksjoner og s&oslash;keparametre st&oslash;ttet av HelseAPI tjenere er beskrevet i seksjonen Konformitetskrav for HelseAPI tjenere.</p>
<h2>Oppf&oslash;rsel</h2>
<p>Beskrivelse:</p>
<p>HelseAPI klienten BURDE:</p>
<ul>
<li>St&oslash;tte uthenting og foresp&oslash;rsler av en eller flere av HelseAPI profilene ved &aring; bruke RESTful interaksjoner og s&oslash;keparametere beskrevet i HelseAPI tjenerens CapabilityStatement.</li></ul>
<p>Sikkerhet:</p>
<p>HelseAPI klienten SKAL:</p>
<ul>
<li>Implementere de sikkerhetskrav som er beskrevet i seksjonen <ac:link><ri:page ri:content-title="Sikkerhet" /></ac:link>.</li></ul>
<h2>Patient</h2>
<p>Profiler:&nbsp;<ac:link><ri:page ri:content-title="HelseAPI Patient" /></ac:link></p>
<p>Interaksjoner og s&oslash;kekriterier:</p>
<ol>
<li>En klient BURDE kunne utf&oslash;re en foresp&oslash;rsel om en pasient ved hjelp av f&oslash;lgende interaksjon:<br />GET&nbsp;[base]/Patient/[id]</li>
<li>En klient BURDE kunne utf&oslash;re en foresp&oslash;rsel om en pasient ved hjelp av en identifikator:<br />POST:&nbsp;[base]/Patient?identifier=[system]|[code]</li>
<li>En klient BURDE kunne utf&oslash;re en foresp&oslash;rsel om en pasient ved &aring; benytte ett minimum av 2 s&oslash;keparametere. For &aring; unng&aring; for brede s&oslash;k, BURDE f.eks. et s&oslash;k p&aring; kj&oslash;nn inkludere etternavn og fornavn.
<ul>
<li>name</li>
<li>gender</li>
<li>birthdate
<ul>
<li>F.eks:<br />GET&nbsp;[base]/Patient=family=[string]&amp;given=[string]&amp;gender=[token]</li></ul></li></ul></li></ol>
<h2>Practitioner</h2>
<p>Profiler:&nbsp;<ac:link><ri:page ri:content-title="HelseAPI Practitioner" /></ac:link></p>
<p>Interaksjoner og s&oslash;kekriterier:</p>
<ol>
<li>En klient BURDE kunne utf&oslash;re en foresp&oslash;rsel om et helsepersonell ved hjelp av f&oslash;lgende interaksjon:<br />GET&nbsp;[base]/Practitioner/[id]</li>
<li>En klient BURDE kunne utf&oslash;re en foresp&oslash;rsel om et helsepersonell ved hjelp av en identifikator:<br />POST&nbsp;[base]/Practitioner?identifier=[system]|[code]</li>
<li>En klient BURDE kunne utf&oslash;re en foresp&oslash;rsel om et helsepersonell ved hjelp av et navn:<br />POST&nbsp;[base]/Practitioner?family=[string]&amp;given=[string]</li></ol>
<h2>Organization</h2>
<p>Profiler:&nbsp;<ac:link><ri:page ri:content-title="HelseAPI Organization" /></ac:link></p>
<p>Interaksjoner og s&oslash;kekriterier:</p>
<ol>
<li>En klient BURDE kunne utf&oslash;re en foresp&oslash;rsel om en organisasjon ved hjelp av f&oslash;lgende interaksjon:<br />GET&nbsp;[base]/Organization/[id]</li>
<li>En klient BURDE kunne utf&oslash;re en foresp&oslash;rsel om en organisasjon ved hjelp av en identifikator:<br />GET&nbsp;[base]/Organization?identifier=[system]|[code]</li>
<li>En klient BURDE kunne utf&oslash;re en foresp&oslash;rsel om en organisasjon&nbsp;ved hjelp av et navn:<br />GET&nbsp;[base]/Organization?name=[string]</li>
<li>En klient BURDE kunne utf&oslash;re en foresp&oslash;rsel om&nbsp;en organisasjon&nbsp;ved hjelp av adresse:<br />GET&nbsp;[base]/Organization?address=[string]</li></ol>
