# 8327 Offisiell personidentifikasjon - v0.6.0

## CodeSystem: 8327 Offisiell personidentifikasjon 

This Code system is referenced in the definition of the following value sets:

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "no-kodeverk-8327.codesystem",
  "url" : "http://helsedir.no/fhir/CodeSystem/no-kodeverk-8327",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.578.1.12.4.1.1.8327"
  }],
  "version" : "0.6.0",
  "name" : "NoKodeverk8327",
  "title" : "8327 Offisiell personidentifikasjon",
  "status" : "active",
  "date" : "2026-12-21T13:36:04+00:00",
  "description" : "Angir type identifikator for person",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "NO",
      "display" : "Norway"
    }]
  }],
  "content" : "complete",
  "count" : 4,
  "concept" : [{
    "code" : "DNR",
    "display" : "D-nummer"
  },
  {
    "code" : "FHN",
    "display" : "Felles hjelpenummer (FH-nummer)"
  },
  {
    "code" : "FNR",
    "display" : "Fødselsnummer"
  },
  {
    "code" : "HNR",
    "display" : "Virksomhetsinternt hjelpenummer"
  }]
}

```
