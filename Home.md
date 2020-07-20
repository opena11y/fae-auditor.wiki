## Python Scripts for creating groups of URLs

These scripts are in the `faeAuditor/faeData` directory:

| Python Script  | Param 1 | Param 2 | Description  |  
|---|---|---|---|
| adjust-audit-websites.py | none | none | not sure |
| audit-urls-to-csv.py | none | none | not sure |
| test_urllib.py   | none | none | not sure |
| audit-conferences-to-csv.py | none | none | not sure |
| create_csv_from_urls.py | none | none | not sure |
| audit-one-group-urls-to-csv.py | none | none | not sure |
| populate_websites_from_csv.py | JSON formatting files with grouping information | CSV formated file with URL info | Populates Auditor database with urls with up to two grouping labels |

## Populating faeAuditor Database

The `populate_websites_from_csv.py` python script is used to create, update and add URLs to a set of URLs for an Audit.  The first file is a JSON file that contains information about the Audit and any grouping information used to associate a URL with up to two levels of grouping and sub grouping.  The levels of grouping are hierarchical, so a high level group can have sub-groups (e.g. Universities with colleges as a sub group).


## JSON Format Example: No Grouping

```
{ "title"        : "Penn State University",
  "audit_slug"   : "psu",
  "depth"        : 3,
  "max_pages"    : 200,
  "ruleset_id"   : "ARIA_STRICT",
  "wait_time"    : 90000,
  "groups"       : []
}
```

## JSON Format Example: 1 level of Grouping

```
{
  "title"        : "2020 Illinois",
  "audit_slug"   : "2020-illinois",
  "depth"        : 2,
  "ruleset_id"   : "ARIA_STRICT",
  "wait_time"    : 90000,
  "max_pages"    : 200,
  "groups"       : [
  {
    "id"           : "college",
    "title"        : "College",
    "title_plural" : "Colleges",
    "members" : [
      {
        "slug" : "ahs",
        "title": "Applied Health Sciences",
        "abbrev": "AHS"
      },
      {
        "slug" : "cob",
        "title": "Gies College of Business",
        "abbrev": "LAS"
      },
      {
        "slug" : "coe",
        "title": "College of Education",
        "abbrev": "EDUC"
      },
      {
        "slug" : "faa",
        "title": "College of Fine and Applied Arts",
        "abbrev": "FAA"
      },
      {
        "slug" : "las",
        "title": "Liberal Arts and Sciences",
        "abbrev": "LAS"
      },
      {
        "slug" : "engr",
        "title": "Grainger College of Engineering",
        "abbrev": "ENGR"
      },
      {
        "slug" : "aces",
        "title": "Agriculture and Consumer Sciences",
        "abbrev": "ACES"
      }
    ]
  }
  ]
}
```   


