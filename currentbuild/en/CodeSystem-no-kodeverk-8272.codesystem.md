# 8272 Anbefaling om ny undersøkelse - v0.6.0

## CodeSystem: 8272 Anbefaling om ny undersøkelse 

This Code system is referenced in the definition of the following value sets:

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "no-kodeverk-8272.codesystem",
  "url" : "http://helsedir.no/fhir/CodeSystem/no-kodeverk-8272",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.578.1.12.4.1.1.8272"
  }],
  "version" : "0.6.0",
  "name" : "NoKodeverk8272",
  "title" : "8272 Anbefaling om ny undersøkelse",
  "status" : "active",
  "date" : "2026-12-21T14:12:08+00:00",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "NO",
      "display" : "Norway"
    }]
  }],
  "content" : "complete",
  "count" : 3,
  "concept" : [{
    "code" : "CYT",
    "display" : "Cytologiprøve",
    "definition" : "Ny cytologiprøve anbefales"
  },
  {
    "code" : "HIST",
    "display" : "Histologisk undersøkelse",
    "definition" : "Histologisk undersøkelse anbefales"
  },
  {
    "code" : "HPV",
    "display" : "HPV-test",
    "definition" : "HPV-test anbefales"
  }]
}

```
