<!-- markdownlint-disable MD041 -->
<!-- DERIVED:bridge source=MIIIGModulBiobank/TechnischeImplementierung/Terminologien.page.md gate=B -->

The value sets of this module predominantly bind SNOMED CT codes (specimen type, container type, additives, body site, laboratory procedures) as well as Cell Line Ontology codes (growth type, modifications). The complete, automatically generated list of all value sets can be found in the [artifact overview](artifacts.html); the domain notes on SNOMED CT, SPREC and CLO are on the [Code Systems](code-systems.html) page.

{% sql {
  "query" : "SELECT DISTINCT COALESCE(v.Title, v.Name) AS Title, v.Url AS Canonical, v.Version AS Version, COALESCE(r.Web, v.Url) AS Link FROM ValueSetList v LEFT JOIN Resources r ON r.Key = v.ResourceKey WHERE v.ViewType IN (1, 2) ORDER BY v.Name, v.Url",
  "class" : "lines",
  "columns" : [
    { "name" : "Title", "type" : "link", "source" : "Title", "target" : "Link" },
    { "name" : "Canonical", "type" : "link", "source" : "Canonical", "target" : "Link" },
    { "name" : "Version", "type" : "markdown", "source" : "Version" }
  ]
} %}
