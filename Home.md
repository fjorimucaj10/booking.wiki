# Semantic Web

## WP1: Selection of the domain and website to be crawled
The website we have choose to be crawled is [Booking.com](booking.com)

## WP2: Crawl identified websites and collect the annotations

## Tools Used

### Scrapy

Scrapy is an open-source and collaborative web crawling framework for Python. It provides a simple and efficient way to extract data from websites, offering features such as built-in support for selecting and extracting data using XPath or CSS selectors, robust error handling, and asynchronous processing.

### JSON

JSON (JavaScript Object Notation) is a lightweight data-interchange format that is easy for humans to read and write, and easy for machines to parse and generate. It is commonly used for representing structured data, making it an ideal format for storing the extracted schema annotations.

## Project Components

### `BookingSpider` Class

The `BookingSpider` class is the main component of the project. It is a Scrapy spider responsible for crawling booking.com pages, extracting schema annotations, and saving the data to a JSON file.


## WP3 – Analysis of the ontology used by the crawled data


| Schema Class | Count | Percentage | Properties |
|--------------|-------|------------|------------|
| Hotel        | 1007  | 100.0%     | url, @context, address, priceRange, description, hasMap, name, @type, image, aggregateRating |

| Schema Property  | Count | Percentage | Classes |
|------------------|-------|------------|---------|
| url              | 1007  | 100%       | Hotel   |
| @context         | 1007  | 100%       | Hotel   |
| address          | 1007  | 100%       | Hotel   |
| priceRange       | 1007  | 100%       | Hotel   |
| description      | 1007  | 100%       | Hotel   |
| hasMap           | 1007  | 100%       | Hotel   |
| name             | 1007  | 100%       | Hotel   |
| @type            | 1007  | 100%       | Hotel   |
| image            | 1007  | 100%       | Hotel   |
| aggregateRating  | 497   | 49.35%     | Hotel   |


Each row in the table represents either a schema class or a schema property. For schema classes, we have columns for the class name, count, and percentage. For schema properties, we have columns for the property name, count, and percentage.

This table provides a concise summary of the ontology used by the data, showing the distribution of schema classes and properties along with their relative frequencies.

## WP4 - Implementation of RDFS Reasoning

Booking.com use RDFS inferencing:

## RDFS Entailment Rules for Booking.com Schema Data



### rdfs2
Rule:If an entity has a property with a specified domain, then the subject must be an instance of that domain.
If an entity of type "Hotel" has an address, then the address should be of type "GeoCoordinates".
 
| Rule Name | If E contains:                                | Then add:                           |
|-----------|-----------------------------------------------|-------------------------------------|
| rdfs2     | `"address": {...}, "@type": "Hotel"`         | `"address": {...}, "@type": "GeoCoordinates"` |

### rdfs3
Rule: If an entity has a property with a specified range, then the object must be an instance of that range.
If an entity of type "Hotel" has a priceRange, then the priceRange should be of type "QuantitativeValue".

| Rule Name | If E contains:                               | Then add:                             |
|-----------|----------------------------------------------|---------------------------------------|
| rdfs3     | `"priceRange": "Prices for upcoming dates..."`, `"@type": "Hotel"` | `"priceRange": "Prices for upcoming dates...", "@type": "QuantitativeValue"` |

### rdfs5 
Rule: If a property is a subproperty of another property, then any subject-object pair related by the subproperty are also related by the superproperty.
 If a hotel has an aggregate rating, it indicates that the rating itself is of type "AggregateRating".


| Rule Name | If E contains:                         | Then add:                          |
|-----------|----------------------------------------|------------------------------------|
| rdfs5     | `"@type": "Hotel"`, `"aggregateRating": {...}` | `"@type": "AggregateRating"`      |

### rdfs6
Rule: Every property is an instance of `rdf:Property`. 
This rule ensures that if something is an "AggregateRating", it is also a "Rating".



| Rule Name | If E contains:                 | Then add:                          |
|-----------|--------------------------------|------------------------------------|
| rdfs6     | `"@type": "AggregateRating"`  | `"@type": "Rating"`               |

### rdfs7
SubProperty Transitivity Rule: If a property is a subproperty of another property, and that property is a subproperty of a third property, then the first property is a subproperty of the third property.
If `schema:aggregateRating` is a subproperty of `schema:rating`, and `schema:rating` is a subproperty of `schema:value`, then `schema:aggregateRating` is a subproperty of `schema:value`. 
| Rule Name | If E contains:                      | Then add:                          |
|-----------|-------------------------------------|------------------------------------|
| rdfs7     | `"@type": "AggregateRating"`       | `"@type": "Rating"`                |

### rdfs9
SubClassOf Rule: If a class is a subclass of another class, then any instance of the subclass is also an instance of the superclass.
If a place has a map, the map itself is of type "Map", and if it has an image, it indicates the presence of an image.

| Rule Name | If E contains:                               | Then add:                              |
|-----------|----------------------------------------------|----------------------------------------|
| rdfs9     | `"@type": "Place"`, `"hasMap": "..."`       | `"@type": "Map"`, `"image": "..."`     |

### rdfs10
Rule: Every class is an instance of `rdfs:Class`.
If `schema:Place` is a class, then it is inferred to be of type `rdfs:Class`. 
This rule applies to classes being subclasses of themselves, reinforcing the type structure.


| Rule Name | If E contains:                                | Then add:                                |
|-----------|-----------------------------------------------|------------------------------------------|
| rdfs10    | `"@type": "Place"`, `"hasMap": "..."`        | `"@type": "ImageObject"`, `"hasMap": "..."` |

## WP5 – Extension with OWL primitives and demonstration of reasoning 
**SubPropertyOf Axiom:**
The property "streetAddress" is a sub-property of "address". This relationship implies that whenever an entity has a street address, it also has an address.
### Query
PREFIX schema: <http://schema.org/>

SELECT ?entity ?streetAddress
WHERE {
  ?entity schema:streetAddress ?streetAddress .
}
<img width="1386" alt="Screenshot 2024-06-05 at 12 09 30" src="https://github.com/fjorimucaj10/booking/assets/152699611/da00831a-6715-4080-8916-5ece0c7396ec">


**Range Axiom:**
The range of the property "address" is "PostalAddress".This means that whenever the property "address" is used to link an individual to another individual, the object of that relationship must be an instance of the class "PostalAddress".

SPARQL Query:
PREFIX schema: <http://schema.org/>

SELECT ?hotel ?address
WHERE {
  ?hotel schema:address ?address .
  ?address a schema:PostalAddress .
}

<img width="1419" alt="Screenshot 2024-06-12 at 13 19 18" src="https://github.com/fjorimucaj10/booking/assets/152699611/95ff6f46-cd3e-40d2-8355-7e1d09566e77">


## WP7: Querying the data with SPARQL
One query should be without a "SELECT" statement, the other two should cover the elements "BIND", "AGGREGATION" and "OPTIONAL".

### Query 1: Using no "SELECT" statement

`PREFIX schema: <http://schema.org/>`

`ASK WHERE {`
  `?hotel a schema:Hotel ;`
         `schema:address ?address .`
  `?address schema:addressRegion "New York State" .`
`}`

![image](https://github.com/fjorimucaj10/booking/assets/75145932/ed1ecbed-61ac-4937-a824-1d27250a3c26)

**Description:** With this query we want to test, whether or not a query pattern has a solution and we get the answer by a returned "TRUE" or "FALSE" value. In this case we ask, if our dataset has any resource of type "schema:Hotel", which has the property "schema:address", which again must have a property "schema:addressRegion" with the value "New York State". 

In other words, this query checks if there is at least one resource in the dataset that:

* Is of type schema:Hotel.
* Has an schema:address property that points to an address resource.
* The address resource has a schema:addressRegion property with the value "New York State".

Interpretation:

* True: There exists at least one hotel in the dataset that has an address in the region "New York State".
* False: There are no hotels in the dataset that have an address in the region "New York State".

### Query 2: Including "OPTIONAL" and "BIND"

`PREFIX schema: <http://schema.org/>`

`SELECT ?hotel ?name ?adjustedRating`
`WHERE {`
  `?hotel a schema:Hotel ;`
         `schema:name ?name .`
  `OPTIONAL {`
    `?hotel schema:aggregateRating ?rating .`
    `?rating schema:ratingValue ?ratingValue .`
  `}`
  `BIND(COALESCE(?ratingValue, 0) AS ?adjustedRating)`
`}`
`GROUP BY ?hotel ?name ?adjustedRating`

![image](https://github.com/fjorimucaj10/booking/assets/75145932/7b0e38b7-4d33-4a1b-b637-b5c9a621e995)

**Description:** With this Query we want to retrieve all resources, which are type of "schema:Hotel" and have the "schema:name" property. In an optional block we check, if the hotel resource has the "schema:aggregateRating" property and if this property has a "schema:ratingValue" property. If there is an existing ratingValue, we bind it to the new created variable adjustedRating, otherwise 0 is assigned.

Summary of what the Query does:

* The query selects hotels, their names, and an adjusted rating.
* It matches hotels with their names and tries to retrieve the rating value.
* If the rating value is not present, it defaults to 0.
* Results are grouped by hotel, name, and adjusted rating.

Interpretation:

* The query retrieves a list of hotels with their names and an adjusted rating.
* The adjusted rating is either the actual rating value if it exists or 0 if it does not.
* Results are grouped by hotel, name, and adjusted rating.

Explanation of COALESCE:

* Evaluates its arguments in order and returns the first non-null value.
* It is useful for providing default values when some data might be missing.
* In the context of the query, it ensures that even if schema:ratingValue is missing, there is a meaningful default value (0 in this case) for ?adjustedRating.

### Query 3: Including "AVG" as "AGGREGATION"

`PREFIX schema: <http://schema.org/>`
`PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>`

`SELECT (AVG(?adjustedRating) AS ?averageRating)`
`WHERE {`
  `?hotel a schema:Hotel .`
  `OPTIONAL {`
    `?hotel schema:aggregateRating ?rating .`
    `?rating schema:ratingValue ?ratingValue .`
  `}`
  `BIND(COALESCE(?ratingValue, 0) AS ?adjustedRating)`
`}`

![image](https://github.com/fjorimucaj10/booking/assets/75145932/6f3015b4-8a16-46a5-bcf5-066539091618)

**Description:** With this query we want to retrieve an averageRating from all resources, which are type of "schema:Hotel" and optionally have a "schema:aggregateRating" property, which again has a "schema:ratingValue" property. We bind the ratingValue to the newly created variable adjustedRating, if the property to ratingValue is given, otherwise we assing the value "0" to it. Based on all the retrieved adjustedRatings we calculate the average and display the result.

Summary of what the query does:

* Identifies all resources of type schema:Hotel.
* Optionally finds the rating value for each hotel.
* Uses 0 as the default rating if no rating is found.
* Computes the average of these ratings.

### Query 4: Including "OPTIONAL", "BIND" and "COUNT"

`PREFIX schema: <http://schema.org/>`

`SELECT ?region (COUNT(?hotel) AS ?hotelCount)`
`WHERE {`
  `?hotel a schema:Hotel .`
  `OPTIONAL {`
    `?hotel schema:address ?address .`
    `?address schema:addressRegion ?region .`
  `}`
  `BIND(COALESCE(?region, "Unknown Region") AS ?adjustedRegion)`
`}`
`GROUP BY ?adjustedRegion ?region`

![image](https://github.com/fjorimucaj10/booking/assets/75145932/760f1678-8c95-458b-9fff-b14c56af9175)

**Description:** With this Query we want to count all resources, which are type of "schema:Hotel" and optionally have the "schema:address" property, which again has the "schema:addressRegion" property. Similar to the examples above, we bind the results of the COUNT statement to a newly created variable adjustedRegion. In case the addressRegion can be identified, we assign this value to the adjustedRegion, otherwise we simply say "Unknown Region". The output is then the counted number of all instances based on their assigned regions.

Summary of what the Query does:

* The query selects all regions of hotel resources
* It tries to retrieve region
* If the region is not present, it defaults to "Unknown Region".
* It counts the number of hotels for each region
* Results are grouped by hotel, name, and adjusted rating.


## WP8: Verifying your data with SHACL

### Shape for type "HOTEL"

    @prefix sh: <http://www.w3.org/ns/shacl#> .
    @prefix schema: <http://schema.org/> .
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

    schema:HotelShape a sh:NodeShape ;
    sh:targetClass schema:Hotel ;
    
    sh:property [
        sh:path schema:name ;
        sh:datatype xsd:string ;
    ] ;
    
    sh:property [
        sh:path schema:aggregateRating ;
        sh:class schema:AggregateRating ;
    ] ;

    sh:property [
        sh:path schema:image ;
        sh:datatype xsd:anyURI ;
    ] ;

    sh:property [
        sh:path schema:hasMap ;
        sh:datatype xsd:anyURI ;
    ] ;

    sh:property [
        sh:path schema:priceRange ;
        sh:datatype xsd:string ;
    ] ;

    sh:property [
        sh:path schema:address ;
        sh:class schema:PostalAddress ;
    ] ;

    sh:property [
        sh:path schema:description ;
        sh:datatype xsd:string ;
    ] ;

    sh:property [
        sh:path schema:url ;
        sh:datatype xsd:anyURI ;
    ] ;
    .

### Validation report:
@prefix dash: <http://datashapes.org/dash#> .

@prefix owl: <http://www.w3.org/2002/07/owl#> .

@prefix rsx: <http://rdf4j.org/shacl-extensions#> .

@prefix rdf4j: <http://rdf4j.org/schema/rdf4j#> .

@prefix sh: <http://www.w3.org/ns/shacl#> .

@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .



_:9289a761478c4cf3b264a2a6de36cc9112813 a sh:ValidationReport;

  sh:conforms false;

  rdf4j:truncated false;

  sh:result _:9289a761478c4cf3b264a2a6de36cc9112814, _:9289a761478c4cf3b264a2a6de36cc9112815,

    _:9289a761478c4cf3b264a2a6de36cc9112816, _:9289a761478c4cf3b264a2a6de36cc9112817,

    _:9289a761478c4cf3b264a2a6de36cc9112818, _:9289a761478c4cf3b264a2a6de36cc9112819,

    _:9289a761478c4cf3b264a2a6de36cc9112820, _:9289a761478c4cf3b264a2a6de36cc9112821,

    _:9289a761478c4cf3b264a2a6de36cc9112822, _:9289a761478c4cf3b264a2a6de36cc9112823,

    _:9289a761478c4cf3b264a2a6de36cc9112824, _:9289a761478c4cf3b264a2a6de36cc9112825,

    _:9289a761478c4cf3b264a2a6de36cc9112826, _:9289a761478c4cf3b264a2a6de36cc9112827,

    _:9289a761478c4cf3b264a2a6de36cc9112828, _:9289a761478c4cf3b264a2a6de36cc9112829,

    _:9289a761478c4cf3b264a2a6de36cc9112830, _:9289a761478c4cf3b264a2a6de36cc9112831,

    _:9289a761478c4cf3b264a2a6de36cc9112832, _:9289a761478c4cf3b264a2a6de36cc9112833,

    _:9289a761478c4cf3b264a2a6de36cc9112834, _:9289a761478c4cf3b264a2a6de36cc9112835,

    _:9289a761478c4cf3b264a2a6de36cc9112836, _:9289a761478c4cf3b264a2a6de36cc9112837,

    _:9289a761478c4cf3b264a2a6de36cc9112838, _:9289a761478c4cf3b264a2a6de36cc9112839,

    _:9289a761478c4cf3b264a2a6de36cc9112840, _:9289a761478c4cf3b264a2a6de36cc9112841,

    _:9289a761478c4cf3b264a2a6de36cc9112842, _:9289a761478c4cf3b264a2a6de36cc9112843,

    _:9289a761478c4cf3b264a2a6de36cc9112844, _:9289a761478c4cf3b264a2a6de36cc9112845,

    _:9289a761478c4cf3b264a2a6de36cc9112846, _:9289a761478c4cf3b264a2a6de36cc9112847,

    _:9289a761478c4cf3b264a2a6de36cc9112848, _:9289a761478c4cf3b264a2a6de36cc9112849,

    _:9289a761478c4cf3b264a2a6de36cc9112850, _:9289a761478c4cf3b264a2a6de36cc9112851,

    _:9289a761478c4cf3b264a2a6de36cc9112852, _:9289a761478c4cf3b264a2a6de36cc9112853,

    _:9289a761478c4cf3b264a2a6de36cc9112854, _:9289a761478c4cf3b264a2a6de36cc9112855,

    _:9289a761478c4cf3b264a2a6de36cc9112856, _:9289a761478c4cf3b264a2a6de36cc9112857,

    _:9289a761478c4cf3b264a2a6de36cc9112858, _:9289a761478c4cf3b264a2a6de36cc9112859,

    _:9289a761478c4cf3b264a2a6de36cc9112860, _:9289a761478c4cf3b264a2a6de36cc9112861,

    _:9289a761478c4cf3b264a2a6de36cc9112862, _:9289a761478c4cf3b264a2a6de36cc9112863,

    _:9289a761478c4cf3b264a2a6de36cc9112864, _:9289a761478c4cf3b264a2a6de36cc9112865,

    _:9289a761478c4cf3b264a2a6de36cc9112866, _:9289a761478c4cf3b264a2a6de36cc9112867,

    _:9289a761478c4cf3b264a2a6de36cc9112868, _:9289a761478c4cf3b264a2a6de36cc9112869,

    _:9289a761478c4cf3b264a2a6de36cc9112870, _:9289a761478c4cf3b264a2a6de36cc9112871,

    _:9289a761478c4cf3b264a2a6de36cc9112872, _:9289a761478c4cf3b264a2a6de36cc9112873,

    _:9289a761478c4cf3b264a2a6de36cc9112874, _:9289a761478c4cf3b264a2a6de36cc9112875,

    _:9289a761478c4cf3b264a2a6de36cc9112876, _:9289a761478c4cf3b264a2a6de36cc9112877,

    _:9289a761478c4cf3b264a2a6de36cc9112878, _:9289a761478c4cf3b264a2a6de36cc9112879,

    _:9289a761478c4cf3b264a2a6de36cc9112880, _:9289a761478c4cf3b264a2a6de36cc9112881,

    _:9289a761478c4cf3b264a2a6de36cc9112882, _:9289a761478c4cf3b264a2a6de36cc9112883,

    _:9289a761478c4cf3b264a2a6de36cc9112884, _:9289a761478c4cf3b264a2a6de36cc9112885,

    _:9289a761478c4cf3b264a2a6de36cc9112886, _:9289a761478c4cf3b264a2a6de36cc9112887,

    _:9289a761478c4cf3b264a2a6de36cc9112888, _:9289a761478c4cf3b264a2a6de36cc9112889,

    _:9289a761478c4cf3b264a2a6de36cc9112890, _:9289a761478c4cf3b264a2a6de36cc9112891,

    _:9289a761478c4cf3b264a2a6de36cc9112892, _:9289a761478c4cf3b264a2a6de36cc9112893,

    _:9289a761478c4cf3b264a2a6de36cc9112894, _:9289a761478c4cf3b264a2a6de36cc9112895,

    _:9289a761478c4cf3b264a2a6de36cc9112896, _:9289a761478c4cf3b264a2a6de36cc9112897,

    _:9289a761478c4cf3b264a2a6de36cc9112898, _:9289a761478c4cf3b264a2a6de36cc9112899,

    _:9289a761478c4cf3b264a2a6de36cc9112900, _:9289a761478c4cf3b264a2a6de36cc9112901,

    _:9289a761478c4cf3b264a2a6de36cc9112902, _:9289a761478c4cf3b264a2a6de36cc9112903,

    _:9289a761478c4cf3b264a2a6de36cc9112904, _:9289a761478c4cf3b264a2a6de36cc9112905,

    _:9289a761478c4cf3b264a2a6de36cc9112906, _:9289a761478c4cf3b264a2a6de36cc9112907,

    _:9289a761478c4cf3b264a2a6de36cc9112908, _:9289a761478c4cf3b264a2a6de36cc9112909,

    _:9289a761478c4cf3b264a2a6de36cc9112910, _:9289a761478c4cf3b264a2a6de36cc9112911,

    _:9289a761478c4cf3b264a2a6de36cc9112912, _:9289a761478c4cf3b264a2a6de36cc9112913,

    _:9289a761478c4cf3b264a2a6de36cc9112914, _:9289a761478c4cf3b264a2a6de36cc9112915,

    _:9289a761478c4cf3b264a2a6de36cc9112916, _:9289a761478c4cf3b264a2a6de36cc9112917,

    _:9289a761478c4cf3b264a2a6de36cc9112918, _:9289a761478c4cf3b264a2a6de36cc9112919,

    _:9289a761478c4cf3b264a2a6de36cc9112920, _:9289a761478c4cf3b264a2a6de36cc9112921,

    _:9289a761478c4cf3b264a2a6de36cc9112922, _:9289a761478c4cf3b264a2a6de36cc9112923 .



_:9289a761478c4cf3b264a2a6de36cc9112814 a sh:ValidationResult;

  sh:focusNode <http://example.com/data/hotel/a36e47d612eee3bfb089bcdf090e4fd8>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5262-b1>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 a sh:PropertyShape;

  sh:path <http://schema.org/aggregateRating>;

  sh:class <http://schema.org/AggregateRating> .



_:9289a761478c4cf3b264a2a6de36cc9112815 a sh:ValidationResult;

  sh:focusNode <http://example.com/data/hotel/f8bfe7037cd0aead0ceca9a0c56bdaf2>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5262-b9>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112816 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5448-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5448-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112817 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5451-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5451-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112818 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5472-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5472-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112819 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5499-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5499-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112820 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5520-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5520-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112821 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5523-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5523-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112822 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5544-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5544-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112823 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112824 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5589-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5589-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112825 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5592-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5592-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112826 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5685-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5685-b2>;

  sh:resultPath <http://schema.org/aggregateRating>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:67e1d982-bc34-4e02-8281-fb0a84ed2d50-2 .



_:9289a761478c4cf3b264a2a6de36cc9112827 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5349-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/498051683.jpg?k=7ddcd7a60352379f21ab3d640e3d9ec31e5a08e347ee6673b86ea26cf4b51ebe&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 a sh:PropertyShape;

  sh:path <http://schema.org/image>;

  sh:datatype xsd:anyURI .



_:9289a761478c4cf3b264a2a6de36cc9112828 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5394-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/505054862.jpg?k=f2fbe38eda716e132c865fe7a6d6df25ea395517a5823f3c260d659cc6ddfaf3&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112829 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5427-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/539979465.jpg?k=9911ad6ceccc7607f869faea3c7478f904f246013fa83fab6153cb973f1f1eea&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112830 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5448-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/174729191.jpg?k=71c9703882d9db471ada507725fcc606fb876e40dd8d3ae5bede99526934b264&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112831 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5451-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/61526762.jpg?k=b9f9c1ea10647015aca473d8ce6c6e0e5e91cf816e1cfad9a63fb69b6a85694f&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112832 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5472-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/223783060.jpg?k=17cbbb49c43f2beabee1d8c82f7c5b80d3dc476179b37347d5d83c4abefb255e&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112833 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5475-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/515308175.jpg?k=2fa16efbcbaefc07fac8d0da31ad64bcba8062b516b9a849ece7d8d8aa77f94e&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112834 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5496-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/532046139.jpg?k=939f2a9be3c8579470a5b21a41924caaecf3d7c3d0cf18fc947686d7532847cd&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112835 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5499-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/462269031.jpg?k=401c08d7ca435de20007f5ddd4874c709fd15ba284863143981762cb5f5eb2b8&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112836 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5520-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/228358430.jpg?k=58ee814d168f7790fb2bb0fbc6010a8195b78364b28086024dff2f212342331d&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112837 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5523-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/312889863.jpg?k=047f092b672cd2c89721cd71de18bc26b1a7874abbe867d48eda49bb89c0b7ed&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112838 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5544-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/490708990.jpg?k=339c135d12037595046ffde404445a00210f281335982d103c2307182334c826&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112839 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5565-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/546335812.jpg?k=f7930b48f278042990726a8781624c65415eb3b844a2a36881520313eb9aaba9&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112840 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/516314896.jpg?k=2eec047428b1a786e9e64e8d97b1883e54590d505501674b04d6c08f324031d9&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112841 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5589-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/186456217.jpg?k=8545a8a8ec7afe51124e5f64e714df953cb9525de7210b87538e4d9fc93d33bd&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112842 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5592-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/454891670.jpg?k=7fad7e9c0b5c34907759bb9b76a99a63992aefeb8d617f842e506235630aa58c&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112843 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5613-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/478220121.jpg?k=31817ba2af67816d2e863bfba5b1e8f934e4bb6bdf3e9d4c0c43976b3ae7b666&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112844 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5616-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/539930019.jpg?k=0eff880076e7536ecd5c2336ceb863f7631fa0569d690ff964ba6ffb8d3e3255&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112845 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5637-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/550284767.jpg?k=f977d32f36e9384c8b42149092ca4fc4458cd731bd84b773daf2d7db4b6945ee&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112846 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5658-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/478219093.jpg?k=54b4543d728f2a45e10864ac4233a324765c3328c3facbbabe5d70409bd8160d&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112847 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5661-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/512594021.jpg?k=08141ae35b8d4e291556d2e57442d8def1e4a3e12d0cfceb74d068da74cb90d1&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112848 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5682-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/519147677.jpg?k=5da63fae72aa55b6b2af489714345ee96a7d860dca9a17f5bc82fa3a65e6899b&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112849 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5685-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/493607179.jpg?k=b41f298e6bc19507ed500486f9a171a1809d151b692a0d82c256e23cffde19a0&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112850 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/449891359.jpg?k=8eabd5e953d2af043874464b4542a4444aac935084218c203aa602dba4de898f&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112851 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5709-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/440933731.jpg?k=8b5a5d324f5735ac3d5814901741c5c2d68b6a072e9c8e03b74388ee6b7c058d&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112852 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5730-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/452632685.jpg?k=345fad96bc53ca57f437b52048e3d485444905b10feff5699780cd40980e16e4&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112853 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5751-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/472390335.jpg?k=00fb488a4cb3f72a7fe1d69f008966273bd4c100abd12500d8d34ae1fb5d82bf&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112854 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5754-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/472047789.jpg?k=3e1093d1d9969aa6fe72ce31c4dc3191e4e6202e4adaa600bb394002f883d9ba&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112855 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5775-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://cf.bstatic.com/xdata/images/hotel/max500/490221017.jpg?k=0ea735755cbbe1dff9afe27fa3630159c61539b01a75e565cbec4e7076286984&o=&hp=1>;

  sh:resultPath <http://schema.org/image>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:5dd03e02-1af5-4ca1-8a29-c4e79d90e4df-3 .



_:9289a761478c4cf3b264a2a6de36cc9112856 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5349-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?center=40.7386827,-73.9945612&zoom=15&sensor=false&markers=color:blue%7c40.7386827,-73.9945612&size=1...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 a sh:PropertyShape;

  sh:path <http://schema.org/hasMap>;

  sh:datatype xsd:anyURI .



_:9289a761478c4cf3b264a2a6de36cc9112857 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5394-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?center=40.7889054,-73.9750543&sensor=false&zoom=15&markers=color:blue%7c40.7889054,-73.9750543&size=1...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112858 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5427-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?size=1600x1200&center=40.7336467,-74.0097873&zoom=15&sensor=false&markers=color:blue%7c40.7336467,-74...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112859 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5448-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?center=40.7690439,-73.9828750&size=1600x1200&markers=color:blue%7c40.7690439,-73.9828750&sensor=false...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112860 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5451-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?zoom=15&sensor=false&markers=color:blue%7c40.7165945,-73.9956148&center=40.7165945,-73.9956148&size=1...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112861 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5472-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?center=40.7546399,-73.9911637&zoom=15&sensor=false&markers=color:blue%7c40.7546399,-73.9911637&size=1...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112862 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5475-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?center=40.7471979,-73.9878199&sensor=false&zoom=15&markers=color:blue%7c40.7471979,-73.9878199&size=1...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112863 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5496-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?markers=color:blue%7c40.7471979,-73.9878199&zoom=15&center=40.7471979,-73.9878199&sensor=false&size=1...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112864 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5499-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?sensor=false&size=1600x1200&markers=color:blue%7c40.7802901,-73.9460761&center=40.7802901,-73.9460761...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112865 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5520-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?sensor=false&center=40.7497199,-73.9953685&size=1600x1200&zoom=15&markers=color:blue%7c40.7497199,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112866 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5523-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?center=40.7550450,-73.9880310&size=1600x1200&sensor=false&markers=color:blue%7c40.7550450,-73.9880310...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112867 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5544-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?size=1600x1200&center=40.7482201,-73.9878774&zoom=15&sensor=false&markers=color:blue%7c40.7482201,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112868 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5565-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?markers=color:blue%7c40.7332174,-73.9864112&zoom=15&size=1600x1200&center=40.7332174,-73.9864112&sens...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112869 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?zoom=15&sensor=false&size=1600x1200&markers=color:blue%7c40.7613110,-73.9859207&center=40.7613110,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112870 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5589-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?size=1600x1200&markers=color:blue%7c40.7141083,-73.9938584&center=40.7141083,-73.9938584&zoom=15&sens...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112871 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5592-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?markers=color:blue%7c40.8189743,-73.9400464&size=1600x1200&zoom=15&sensor=false&center=40.8189743,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112872 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5613-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?center=40.7607614,-73.9861055&sensor=false&size=1600x1200&zoom=15&markers=color:blue%7c40.7607614,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112873 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5616-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?sensor=false&center=40.7607614,-73.9861055&markers=color:blue%7c40.7607614,-73.9861055&zoom=15&size=1...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112874 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5637-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?zoom=15&center=40.7546590,-73.9721295&sensor=false&size=1600x1200&markers=color:blue%7c40.7546590,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112875 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5658-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?markers=color:blue%7c40.7607614,-73.9861055&center=40.7607614,-73.9861055&zoom=15&size=1600x1200&sens...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112876 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5661-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?center=40.7607614,-73.9861055&zoom=15&sensor=false&size=1600x1200&markers=color:blue%7c40.7607614,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112877 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5682-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?zoom=15&markers=color:blue%7c40.7607614,-73.9861055&center=40.7607614,-73.9861055&sensor=false&size=1...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112878 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5685-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?center=40.7422627,-73.9830072&sensor=false&size=1600x1200&markers=color:blue%7c40.7422627,-73.9830072...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112879 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?markers=color:blue%7c40.7402195,-73.9795651&sensor=false&center=40.7402195,-73.9795651&zoom=15&size=1...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112880 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5709-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?sensor=false&size=1600x1200&markers=color:blue%7c40.7552873,-73.9678204&zoom=15&center=40.7552873,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112881 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5730-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?zoom=15&center=40.7546590,-73.9721295&sensor=false&markers=color:blue%7c40.7546590,-73.9721295&size=1...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112882 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5751-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?zoom=15&sensor=false&center=40.7546590,-73.9721295&size=1600x1200&markers=color:blue%7c40.7546590,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112883 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5754-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?markers=color:blue%7c40.7546590,-73.9721295&sensor=false&zoom=15&size=1600x1200&center=40.7546590,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112884 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5775-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://maps.googleapis.com/maps/api/staticmap?sensor=false&markers=color:blue%7c40.7586500,-73.9622100&size=1600x1200&zoom=15&center=40.7586500,-73...
  sh:resultPath <http://schema.org/hasMap>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:9a25d9a1-5085-4280-999d-c9b9f3134abd-4 .



_:9289a761478c4cf3b264a2a6de36cc9112885 a sh:ValidationResult;

  sh:focusNode <http://example.com/data/hotel/a36e47d612eee3bfb089bcdf090e4fd8>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5262-b0>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 a sh:PropertyShape;

  sh:path <http://schema.org/address>;

  sh:class <http://schema.org/PostalAddress> .



_:9289a761478c4cf3b264a2a6de36cc9112886 a sh:ValidationResult;

  sh:focusNode <http://example.com/data/hotel/f8bfe7037cd0aead0ceca9a0c56bdaf2>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5262-b8>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112887 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5349-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5349-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112888 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5394-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5394-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112889 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5427-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5427-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112890 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5448-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5448-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112891 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5451-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5451-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112892 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5472-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5472-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112893 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5475-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5475-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112894 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5496-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5496-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112895 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5499-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5499-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112896 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5520-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5520-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112897 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5523-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5523-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112898 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5544-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5544-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112899 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5565-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5565-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112900 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112901 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5589-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5589-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112902 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5592-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5592-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112903 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5613-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5613-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112904 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5616-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5616-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112905 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5637-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5637-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112906 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5658-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5658-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112907 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5661-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5661-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112908 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5682-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5682-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112909 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5685-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5685-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112910 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112911 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5709-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5709-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112912 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5730-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5730-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112913 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5751-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5751-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112914 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5754-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5754-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112915 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5775-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5775-b1>;

  sh:resultPath <http://schema.org/address>;

  sh:sourceConstraintComponent sh:ClassConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .



_:9289a761478c4cf3b264a2a6de36cc9112916 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5349-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/magnificent-3-br-apartment.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:2733bf0b-3697-4786-8e26-0acee0a30025-8 a sh:PropertyShape;

  sh:path <http://schema.org/url>;

  sh:datatype xsd:anyURI .



_:9289a761478c4cf3b264a2a6de36cc9112917 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5394-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/magnificent-5br-apartment-in-nyc.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112918 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5427-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/maison-hudson.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112919 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5448-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/mandarin-oriental.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112920 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5451-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/manhattan-bowery-lodge.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112921 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5472-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/manhattan-broadway.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112922 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5475-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/manhattan-broadway-apartment.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112923 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5496-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/manhattan-nomad-apartment.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112813 sh:result _:9289a761478c4cf3b264a2a6de36cc9112924,

    _:9289a761478c4cf3b264a2a6de36cc9112925, _:9289a761478c4cf3b264a2a6de36cc9112926,

    _:9289a761478c4cf3b264a2a6de36cc9112927, _:9289a761478c4cf3b264a2a6de36cc9112928,

    _:9289a761478c4cf3b264a2a6de36cc9112929, _:9289a761478c4cf3b264a2a6de36cc9112930,

    _:9289a761478c4cf3b264a2a6de36cc9112931, _:9289a761478c4cf3b264a2a6de36cc9112932,

    _:9289a761478c4cf3b264a2a6de36cc9112933, _:9289a761478c4cf3b264a2a6de36cc9112934,

    _:9289a761478c4cf3b264a2a6de36cc9112935, _:9289a761478c4cf3b264a2a6de36cc9112936,

    _:9289a761478c4cf3b264a2a6de36cc9112937, _:9289a761478c4cf3b264a2a6de36cc9112938,

    _:9289a761478c4cf3b264a2a6de36cc9112939, _:9289a761478c4cf3b264a2a6de36cc9112940,

    _:9289a761478c4cf3b264a2a6de36cc9112941, _:9289a761478c4cf3b264a2a6de36cc9112942,

    _:9289a761478c4cf3b264a2a6de36cc9112943, _:9289a761478c4cf3b264a2a6de36cc9112944 .



_:9289a761478c4cf3b264a2a6de36cc9112924 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5499-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/manhattan-upper-east-side-courtyard-by-marriott.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112925 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5520-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/manhattan-west.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112926 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5523-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/margaritaville-resort-times-square.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112927 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5544-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/martinique-new-york-on-broadway.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112928 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5565-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/massive-amp-luxury-apartment-in-union-square-manhattan.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112929 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/mayfair-new-york.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112930 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5589-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/mayor.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112931 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5592-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/medium-room-in-harlem-on-141-st-manhattan-ny-10030.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112932 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5613-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-1br-w-dm-elevator-gym-nr-times-sq-nyc-798.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112933 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5616-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-1br-w-dm-elevator-gym-nr-times-sq-nyc-799.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112934 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5637-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-1br-w-doorman-wd-nr-grand-central-nyc-778.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112935 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5658-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-1br-w-pool-gym-parking-nr-times-sq-nyc-378.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112936 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5661-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-2br-w-doorman-nr-theater-district-nyc-1349.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112937 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5682-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-2br-w-gym-doorman-nr-times-square-nyc-1400.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112938 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5685-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-best-location-28th-street.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112939 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-e-1br-w-doorman-nr-flatiron-nyc-41.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112940 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5709-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-e-1br-w-wd-doorman-nr-central-park-nyc-532.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112941 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5730-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-east-1br-w-gym-wd-nr-grand-central-nyc-1108.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112942 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5751-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-east-1br-w-lounge-gym-nr-grand-central-nyc-1171.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112943 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5754-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-east-1br-w-media-room-nr-grand-central-nyc-1169.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .



_:9289a761478c4cf3b264a2a6de36cc9112944 a sh:ValidationResult;

  sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5775-b0>;

  rsx:shapesGraph rdf4j:SHACLShapeGraph;

  sh:value <https://www.booking.com/hotel/us/midtown-east-2br-w-elevator-doorman-nr-river-nyc-1015.en-gb.html>;

  sh:resultPath <http://schema.org/url>;

  sh:sourceConstraintComponent sh:DatatypeConstraintComponent;

  sh:resultSeverity sh:Violation;

  sh:sourceShape _:2733bf0b-3697-4786-8e26-0acee0a30025-8 .


**Explanation of the validation report:**

1. **`_:9289a761478c4cf3b264a2a6de36cc9112910 a sh:ValidationResult;`**
   - This is a blank node (indicated by the `_:` prefix) representing a validation result.

2. **`sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b0>;`**
   - The `sh:focusNode` points to the RDF node that was validated and found to have an issue. In this case, it's the resource identified by `<http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b0>`.

3. **`rsx:shapesGraph rdf4j:SHACLShapeGraph;`**
   - The `rsx:shapesGraph` property specifies the graph containing the SHACL shapes used for validation. Here, it refers to `rdf4j:SHACLShapeGraph`, which is a graph managed by the RDF4J framework.

4. **`sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b1>;`**
   - The `sh:value` property points to the specific value within the `sh:focusNode` that caused the validation issue. This is identified by `<http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b1>`.

5. **`sh:resultPath <http://schema.org/address>;`**
   - The `sh:resultPath` indicates the property path that led to the validation issue. In this case, it's `<http://schema.org/address>`, meaning the issue is related to the `address` property of the focus node.

6. **`sh:sourceConstraintComponent sh:ClassConstraintComponent;`**
   - The `sh:sourceConstraintComponent` property specifies the type of constraint that was violated. Here, it's `sh:ClassConstraintComponent`, which means the focus node's `address` property did not conform to the expected class type.

7. **`sh:resultSeverity sh:Violation;`**
   - The `sh:resultSeverity` property indicates the severity of the validation result. `sh:Violation` signifies a critical issue that must be addressed.

8. **`sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .`**
   - The `sh:sourceShape` points to the specific shape definition that was violated. It's another blank node that represents the shape in the SHACL shapes graph.

**Summary**

The validation report indicates that the RDF node `<http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b0>` has an issue with its `address` property (`<http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b1>`). This `address` property did not conform to the expected class constraint defined in the SHACL shapes graph. The issue is critical and is classified as a `Violation`.

**Interpretation**

The violation occurs because the value of the address property (<http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b1>) does not conform to the expected class schema:PostalAddress. This means that <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b1> is not recognized as an instance of schema:PostalAddress.

### Shape for type "AggregateRating"

    @prefix sh: <http://www.w3.org/ns/shacl#> .
    @prefix schema: <http://schema.org/> .
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

    schema:AggregateRatingShape a sh:NodeShape ;
    sh:targetClass schema:AggregateRating ;
    
    sh:property [
        sh:path schema:bestRating ;
        sh:datatype xsd:decimal ;
        sh:minCount 1 ;  # Required, assuming high usage
    ] ;

    sh:property [
        sh:path schema:reviewCount ;
        sh:datatype xsd:integer ;
        sh:minCount 1 ;  # Required, assuming high usage
    ] ;

    sh:property [
        sh:path schema:ratingValue ;
        sh:datatype xsd:decimal ;
        sh:minCount 1 ;  # Required, assuming high usage
    ] ;
    .

### Shape for "PostalAddress"

    @prefix sh: <http://www.w3.org/ns/shacl#> .
    @prefix schema: <http://schema.org/> .
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

    schema:PostalAddressShape a sh:NodeShape ;
    sh:targetClass schema:PostalAddress ;
    
    sh:property [
        sh:path schema:addressLocality ;
        sh:datatype xsd:string ;
        sh:minCount 1 ;  # Required, assuming high usage
    ] ;

    sh:property [
        sh:path schema:addressCountry ;
        sh:datatype xsd:string ;
        sh:minCount 1 ;  # Required, assuming high usage
    ] ;

    sh:property [
        sh:path schema:postalCode ;
        sh:datatype xsd:string ;
        sh:minCount 1 ;  # Required, assuming high usage
    ] ;

    sh:property [
        sh:path schema:addressRegion ;
        sh:datatype xsd:string ;
    ] ;

    sh:property [
        sh:path schema:streetAddress ;
        sh:datatype xsd:string ;
        sh:minCount 1 ;  # Required, assuming high usage
    ] ;
    .


