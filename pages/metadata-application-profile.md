---
title: METADATA APPLICATION PROFILE
layout: page
permalink: /metadata-application-profile.html
---

<style>
#maincontent *:not(a) {
  color: #000 !important;
}
</style>

This application profile describes the fields and entry rules used for the military challenge coin collection. Each metadata record describes one coin and its digital file. Required fields are completed for every record. Recommended fields are added when the information is available.

<div class="table-responsive">
<table class="table table-striped table-bordered align-middle">
<thead>
<tr>
<th scope="col">Element</th>
<th scope="col">Dublin Core mapping</th>
<th scope="col">Value scheme</th>
<th scope="col">Obligation</th>
<th scope="col">Cardinality</th>
<th scope="col">Input guidelines</th>
<th scope="col">Example</th>
</tr>
</thead>
<tbody>
<tr>
<th scope="row"><code>objectid</code></th>
<td>Identifier</td><td><code>collXXX</code></td><td>Required</td><td>1</td>
<td>Assign a unique, sequential identifier using the prefix <code>coll</code> and a zero-padded three-digit number.</td>
<td><code>coll001</code>, <code>coll002</code>, <code>coll003</code></td>
</tr>
<tr>
<th scope="row"><code>filename</code></th>
<td>Identifier</td><td>Filename should be identical to objectID followed by the filename extension</td><td>Required</td><td>1</td>
<td>Use the matching object ID as the filename stem, followed by the file extension used by the digital image.</td>
<td><code>coll001.jpg</code>, <code>coll002.png</code>, <code>coll003.tiff</code>, etc.</td>
</tr>
<tr>
<th scope="row"><code>title</code></th>
<td>Title</td><td>Free text</td><td>Required</td><td>1</td>
<td>Construct the title from the military branch, unit, rank of the person issuing the coin, operation when known, and “Challenge Coin.”</td>
<td>Army–38th Division–Colonel–Operation Enduring Freedom–Challenge Coin</td>
</tr>
<tr>
<th scope="row"><code>format</code></th>
<td>Format</td><td>Digital file type</td><td>Required</td><td>1</td>
<td>Record the format of the digital surrogate. For CollectionBuilder-GH, use the file's MIME type.</td>
<td><code>image/jpeg</code>, <code>image/png</code>, <code>application/pdf</code></td>
</tr>
<tr>
<th scope="row"><code>date</code></th>
<td>Date</td><td><a href="https://www.iso.org/iso-8601-date-and-time-format.html">ISO 8601</a></td><td>Recommended</td><td>1</td>
<td>Record the year or date the coin was awarded.</td>
<td><code>1989</code>, <code>1995-01-02</code>, <code>2001-10-10</code></td>
</tr>
<tr>
<th scope="row"><code>subject</code></th>
<td>Subject</td><td><a href="https://authorities.loc.gov/">Library of Congress Subject Headings (LCSH)</a></td><td>Recommended</td><td>0 to many</td>
<td>Record operations, events, and themes associated with the coin. Separate multiple subjects with semicolons.</td>
<td><code>sh2009009638</code> — Operation Enduring Freedom, 2001–2014</td>
</tr>
<tr>
<th scope="row"><code>creator</code></th>
<td>Creator</td><td>National Archives organization naming guidance</td><td>Recommended</td><td>1</td>
<td>Record the military branch, unit, or organization that issued the coin. Follow the National Archives guidance for organization names.</td>
<td>Department of Defense. U.S. Pacific Command. U.S. Army; U.S. Navy</td>
</tr>
<tr>
<th scope="row"><code>description</code></th>
<td>Description</td><td>Free text</td><td>Required</td><td>1</td>
<td>Briefly describe notable imagery, inscriptions, symbols, and design. Include a veteran’s account of why the coin was issued when available.</td>
<td>Depicts a colonial-era minuteman with the Army motto in Latin. Awarded to the state’s top recruiter.</td>
</tr>
<tr>
<th scope="row"><code>rights</code></th>
<td>Rights</td><td><a href="https://rightsstatements.org/">RightsStatements.org</a></td><td>Required</td><td>1</td>
<td>Record the copyright, licensing, or other rights information using the applicable RightsStatements.org URI.</td>
<td><code>https://rightsstatements.org/vocab/NoC-NC/1.0/</code></td>
</tr>
<tr>
<th scope="row"><code>source</code></th>
<td>Source</td><td>Free Text</td><td>Recommended</td><td>1</td>
<td>The described resource may be derived from the related resource in whole or in part. Best practice is to identify the related resource by means of a string conforming to a formal identification system.</td>
<td>Private Collection</td>
</tr>
<tr>
<th scope="row"><code>rank</code></th>
<td>Subject</td><td>Local controlled vocabulary (E-1–E-9, O-1–O-11, CW-1–CW-5)</td><td>Recommended</td><td>0 to many</td>
<td>Record the military rank of the individual(s) who issued the coin.</td>
<td><code>E-8</code>, <code>O-4</code>, <code>CW-2</code></td>
</tr>
<tr>
<th scope="row"><code>measurements</code></th>
<td>Format</td><td>VRA Core measurement types and standard units</td><td>Recommended</td><td>0 to many</td>
<td>Record each dimension with its measurement type, unit, and extent. Measurements in this collection are in inches. For non-circular coins, record height and length as separate measurements.</td>
<td><code>Diameter: 1.5 in</code>; <code>Height: 2.5 in; Length: 1.5 in</code></td>
</tr>
<tr>
<th scope="row"><code>shape</code></th>
<td>Format</td><td><a href="https://www.wikidata.org/wiki/Wikidata:Main_Page">Wikidata</a></td><td>Recommended</td><td>1</td>
<td>Record the coin’s shape using the corresponding Wikidata identifier and label.</td>
<td><code>Q164</code> (square), <code>Q17278</code> (circle), <code>Q209</code> (rectangle)</td>
</tr>
<tr>
<th scope="row"><code>inscriptionlanguage</code></th>
<td>Language</td><td>ISO 639-3</td><td>Recommended</td><td>0 to many</td>
<td>Record each language appearing in the coin’s inscription with its three-letter ISO 639-3 code. The site may display the corresponding language names for readers.</td>
<td><code>eng</code> (English), <code>ara</code> (Arabic), <code>bos</code> (Bosnian)</td>
</tr>
</tbody>
</table>
</div>

## Authority files and standards

- [Library of Congress Name Authority File (LCNAF)](https://authorities.loc.gov/)
- [Art & Architecture Thesaurus (AAT)](https://www.getty.edu/research/tools/vocabularies/aat/)
- [Getty Thesaurus of Geographic Names (TGN)](https://www.getty.edu/research/tools/vocabularies/tgn/index.html)
- [VRA Core measurement types](https://www.loc.gov/standards/vracore/VRA_Core4_Element_Description.pdf)
- [National Archives organization name guidance](https://www.archives.gov/research/catalog/lcdrg/elements/organization-name)
- [Library of Congress Subject Headings (LCSH)](https://authorities.loc.gov/)
- [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page)
- [ISO 8601 date and time format](https://www.iso.org/iso-8601-date-and-time-format.html)
- [ISO 639 language codes](https://www.iso.org/iso-639-language-code)
