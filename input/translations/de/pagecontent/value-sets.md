<!-- markdownlint-disable MD041 -->

Die ValueSets dieses Moduls binden überwiegend SNOMED-CT-Codes (Probenart, Containertyp, Additive, Body Site, Laborverfahren) sowie Codes der Cell Line Ontology (Wachstumstyp, Modifikationen). Die vollständige, automatisch generierte Liste aller ValueSets findet sich in der [Artefakt-Übersicht](artifacts.html); die fachlichen Hinweise zu SNOMED CT, SPREC und CLO stehen auf der Seite [CodeSystems](code-systems.html).

{% sql {
  "query" : "SELECT DISTINCT COALESCE(v.Title, v.Name) AS Title, v.Url AS Canonical, v.Version AS Version, COALESCE(r.Web, v.Url) AS Link FROM ValueSetList v LEFT JOIN Resources r ON r.Key = v.ResourceKey WHERE v.ViewType IN (1, 2) ORDER BY v.Name, v.Url",
  "class" : "lines",
  "columns" : [
    { "name" : "Title", "type" : "link", "source" : "Title", "target" : "Link" },
    { "name" : "Canonical", "type" : "link", "source" : "Canonical", "target" : "Link" },
    { "name" : "Version", "type" : "markdown", "source" : "Version" }
  ]
} %}
