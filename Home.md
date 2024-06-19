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
<h3>Table: Element Associations in Ontology with Percentage of Occurrence</h3>

| Element          | Type             | Property of       | Description                                        | Count | Percentage (%) |
|------------------|------------------|-------------------|----------------------------------------------------|-------|----------------|
| @context         | JSON-LD          | -                 | Defines the context for interpreting the data.     | 1009  | 39.52          |
| @type            | JSON-LD          | -                 | Specifies the type of schema entity.               | 2553  | 100.00         |
| @id              | JSON-LD          | -                 | Provides a unique identifier for the entity.       | 2013  | 78.84          |
| address          | PostalAddress    | -                 | The address of the item.                           | 1004  | 39.35          |
| addressLocality  | PostalAddress    | address           | The locality in which the street address is.       | 1004  | 39.35          |
| streetAddress    | PostalAddress    | address           | The street address.                                | 1004  | 39.35          |
| addressRegion    | PostalAddress    | address           | The region in which the locality is.               | 1004  | 39.35          |
| addressCountry   | PostalAddress    | address           | The country.                                       | 1004  | 39.35          |
| postalCode       | PostalAddress    | address           | The postal code.                                   | 1004  | 39.35          |
| geo              | GeoCoordinates   | Place             | The geographical coordinates of the place.         | 5     | 0.20           |
| latitude         | GeoCoordinates   | geo               | The latitude of a location.                        | 5     | 0.20           |
| longitude        | GeoCoordinates   | geo               | The longitude of a location.                       | 5     | 0.20           |
| aggregateRating  | AggregateRating  | Thing             | The overall rating based on reviews or ratings.    | 530   | 20.74          |
| bestRating       | AggregateRating  | aggregateRating   | The highest possible rating.                       | 530   | 20.74          |
| ratingValue      | AggregateRating  | aggregateRating   | The rating for the content.                        | 530   | 20.74          |
| reviewCount      | AggregateRating  | aggregateRating   | The number of reviews for the item.                | 530   | 20.74          |
| contentLocation  | Place            | -                 | The location depicted or described in the content. | 5     | 0.20           |
| description      | Thing            | -                 | A description of the item.                         | 1004  | 39.35          |
| name             | Thing            | -                 | The name of the item.                              | 1004  | 39.35          |
| url              | Thing            | -                 | URL of the item.                                   | 1004  | 39.35          |
| image            | ImageObject/URL  | Thing             | An image of the item.                              | 1003  | 39.31          |
| priceRange       | Offer            | -                 | The price range of the item.                       | 1004  | 39.35          |
| hasMap           | Place            | -                 | A URL to a map of the place.                       | 1004  | 39.35          |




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
* Has a schema:address property that points to an address resource.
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

`SELECT ?adjustedRegion (COUNT(?hotel) AS ?hotelCount)`

`WHERE {`
  `?hotel a schema:Hotel .`

  `OPTIONAL {`
    `?hotel schema:address ?address .`
    `?address schema:addressRegion ?region .`
  `}`

  `BIND(COALESCE(?region, "Unknown Region") AS ?adjustedRegion)`
`}`

`GROUP BY ?adjustedRegion`

![image](https://github.com/fjorimucaj10/booking/assets/75145932/760f1678-8c95-458b-9fff-b14c56af9175)

**Description:** With this Query we want to count all resources, which are type of "schema:Hotel" and optionally have the "schema:address" property, which again has the "schema:addressRegion" property. Similar to the examples above, we bind the identified regions a newly created variable adjustedRegion. In case the addressRegion can be identified, we assign this value to the adjustedRegion, otherwise we simply say "Unknown Region". The output is then the counted number of all instances based on their assigned regions.

Summary of what the Query does:

* The query selects all regions of hotel resources
* It tries to retrieve region
* If the region is not present, it defaults to "Unknown Region".
* It counts the number of hotels for each region
* Results are grouped by adjusted rating.


## WP8: Verifying your data with SHACL

### SHACL Validator
**The Eclipse RDF4J Framework:** Eclipse RDF4J™ is an open source modular Java framework for working with [RDF](https://www.w3.org/TR/rdf11-primer/) data. This includes parsing, storing, inferencing and querying of/over such data. It offers an easy-to-use API that can be connected to all leading RDF storage solutions. It allows you to connect with [SPARQL](https://www.w3.org/TR/sparql11-overview/) endpoints and create applications that leverage the power of [Linked Data](http://linkeddata.org/) and [Semantic Web](http://www.w3.org/2001/sw/).

We connected to this validator by simply enabling the SHACL features for a new repository, which automatically reserves the graph http://rdf4j.org/schema/rdf4j#SHACLShapeGraph for the ShaclSail service.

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

**Explanation of the shape:**

**Namespaces**:

- sh: The SHACL namespace, used for defining shapes and constraints.
- schema: The Schema.org namespace, used for properties and classes from Schema.org.
- xsd: The XML Schema namespace, used for defining data types.

**Node Shape Definition**:

- schema:HotelShape is defined as a SHACL NodeShape, meaning it describes constraints on instances of a class.
- sh:targetClass schema:Hotel indicates that this shape applies to instances of schema:Hotel.

**Property Constraints**:

1. **Name Property**:

   - This property constraint applies to schema:name.
   - It specifies that the value of schema:name must be a string (xsd:string).

2. **Aggregate Rating Property**:

   - This property constraint applies to schema:aggregateRating.
   - It specifies that the value must be an instance of schema:AggregateRating.

3. **Image Property**:

   - This property constraint applies to schema:image.
   - It specifies that the value must be a URI (xsd:anyURI).

4. **Map Property**:

   - This property constraint applies to schema:hasMap.
   - It specifies that the value must be a URI (xsd:anyURI).

5. **Price Range Property**:

   - This property constraint applies to schema:priceRange.
   - It specifies that the value must be a string (xsd:string).

6. **Address Property**:

   - This property constraint applies to schema:address.
   - It specifies that the value must be an instance of schema:PostalAddress.

7. **Description Property**:

   - This property constraint applies to schema:description.
   - It specifies that the value must be a string (xsd:string).

8. **URL Property**:

   - This property constraint applies to schema:url.
   - It specifies that the value must be a URI (xsd:anyURI).

### Validation report:
![image](https://github.com/fjorimucaj10/booking/assets/75145932/e8c22bf9-3428-4241-89aa-ae253997a67e)

full report see on separate document or GraphDB

**Explanation of the validation report:**

1. **_:9289a761478c4cf3b264a2a6de36cc9112910 a sh:ValidationResult;**
   - This is a blank node (indicated by the _: prefix) representing a validation result.

2. **sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b0>;**
   - The sh:focusNode points to the RDF node that was validated and found to have an issue. In this case, it's the resource identified by <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b0>.

3. **rsx:shapesGraph rdf4j:SHACLShapeGraph;**
   - The rsx:shapesGraph property specifies the graph containing the SHACL shapes used for validation. Here, it refers to rdf4j:SHACLShapeGraph, which is a graph managed by the RDF4J framework.

4. **sh:value <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b1>;**
   - The sh:value property points to the specific value within the sh:focusNode that caused the validation issue. This is identified by <http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b1>.

5. **sh:resultPath <http://schema.org/address>;**
   - The sh:resultPath indicates the property path that led to the validation issue. In this case, it's <http://schema.org/address>, meaning the issue is related to the `address` property of the focus node.

6. **sh:sourceConstraintComponent sh:ClassConstraintComponent;**
   - The sh:sourceConstraintComponent property specifies the type of constraint that was violated. Here, it's sh:ClassConstraintComponent, which means the focus node's `address` property did not conform to the expected class type.

7. **sh:resultSeverity sh:Violation;**
   - The sh:resultSeverity property indicates the severity of the validation result. sh:Violation signifies a critical issue that must be addressed.

8. **sh:sourceShape _:c9aa6d2f-ea8a-40de-a5a4-330753981e17-6 .**
   - The sh:sourceShape points to the specific shape definition that was violated. It's another blank node that represents the shape in the SHACL shapes graph.

**Summary:**
The validation report indicates that the RDF node <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b0> has an issue with its address property (<http:/booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5706-b1>). This address property did not conform to the expected class constraint defined in the SHACL shapes graph. The issue is critical and is classified as a Violation.

**Interpretation:**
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

**Explanation of the shape:**
This SHACL shape defines constraints for validating instances of the `schema:AggregateRating` class. Here's a breakdown of its components:

1. **Namespace Prefixes**:
   - sh: is the prefix for the SHACL vocabulary.
   - schema: is the prefix for the Schema.org vocabulary.
   - xsd: is the prefix for XML Schema datatypes.

2. **Node Shape Definition**:
   - schema:AggregateRatingShape is declared as a sh:NodeShape, which means it describes the constraints that instances of a certain class must satisfy.
   - The target class for this shape is schema:AggregateRating, indicating that the constraints apply to all instances of `schema:AggregateRating`.

3. **Property Constraints**:
   - **Property for schema:bestRating**:
     - The path schema:bestRating specifies the property being constrained.
     - The datatype for this property is xsd:decimal, meaning the values must be decimal numbers.
     - A minimum count (sh:minCount) of 1 is set, making this property mandatory; each schema:AggregateRating instance must have at least one schema:bestRating value.

**Property for schema:reviewCount**:
     - The path schema:reviewCount specifies the property being constrained.
     - The datatype for this property is xsd:integer, meaning the values must be integer numbers.
     - A minimum count (sh:minCount) of 1 is set, making this property mandatory; each schema:AggregateRating instance must have at least one schema:reviewCount value.

**Property for schema:ratingValue**:
     - The path schema:ratingValue specifies the property being constrained.
     - The datatype for this property is xsd:decimal, meaning the values must be decimal numbers.
     - A minimum count (sh:minCount) of 1 is set, making this property mandatory; each schema:AggregateRating instance must have at least one schema:ratingValue value.

### Validation report:
![image](https://github.com/fjorimucaj10/booking/assets/75145932/f53cb424-105f-42ba-88f1-8fb60ca7c7c8)

full report see on separate document or GraphDB

**Explanation of the validation report:**

1. **_:f24233254a604dd9938164bbcb953e3224424 a sh:ValidationResult;**
   - This is a blank node representing a validation result.

2. **sh:focusNode <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b2>;**
   - The sh:focusNode points to the RDF node that was validated and found to have an issue. In this case, it's the resource identified by <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b2>.

3. **rsx:shapesGraph rdf4j:SHACLShapeGraph;**
   - The rsx:shapesGraph property specifies the graph containing the SHACL shapes used for validation. Here, it refers to rdf4j:SHACLShapeGraph, which is a graph managed by the RDF4J framework.

4. **sh:value 8.6E0;**
   - The sh:value property points to the specific value within the sh:focusNode that caused the validation issue. Here, the value 8.6E0 (which is 8.6 in scientific notation) is causing the issue.

5. **sh:resultPath <http://schema.org/ratingValue>;**
   - The sh:resultPath indicates the property path that led to the validation issue. In this case, it's <http://schema.org/ratingValue>, meaning the issue is related to the ratingValue property of the focus node.

6. **sh:sourceConstraintComponent sh:DatatypeConstraintComponent;**
   - The sh:sourceConstraintComponent property specifies the type of constraint that was violated. Here, it's sh:DatatypeConstraintComponent, which means the data type of the value did not match the expected data type.

7. **sh:resultSeverity sh:Violation;**
   - The sh:resultSeverity property indicates the severity of the validation result. sh:Violation signifies a critical issue that must be addressed.

8. **sh:sourceShape _:e2d3fa16-bb25-406e-a8fd-329324de1d69-3 .**
   - The sh:sourceShape points to the specific shape definition that was violated. It's another blank node that represents the shape in the SHACL shapes graph.

**Summary:**
The validation report indicates that the RDF node <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b2> has an issue with its ratingValue property, which has a value of 8.6E0. This value does not conform to the expected data type defined in the SHACL shape.

**Interpretation:**
The validation result indicates that the RDF node <http://booking.com/genid-935cdb69c8164e10bf6b2d57333dcd0d5568-b2> has an issue with its ratingValue property, which has a value of 8.6E0. This value did not conform to the expected data type xsd:decimal, as required by the SHACL shape. Although 8.6E0 is a valid decimal representation, the validation system might be having issues recognizing scientific notation as valid for xsd:decimal.
To address this issue, we might need to ensure that the value is represented in a way that the validation system accepts, possibly by avoiding scientific notation and using a standard decimal representation like 8.6.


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

**Explanation of the shape:**
This SHACL shape defines constraints for validating instances of the schema:PostalAddress class. Here's a detailed explanation of its components:

1. **Namespace Prefixes**:
   - sh: is the prefix for the SHACL vocabulary.
   - schema: is the prefix for the Schema.org vocabulary.
   - xsd: is the prefix for XML Schema datatypes.

2. **Node Shape Definition**:
   - schema:PostalAddressShape is declared as a sh:NodeShape, which means it describes the constraints that instances of a certain class must satisfy.
   - The target class for this shape is schema:PostalAddress, indicating that the constraints apply to all instances of schema:PostalAddress.

3. **Property Constraints**:
   - **Property for schema:addressLocality**:
     - The path schema:addressLocality specifies the property being constrained.
     - The datatype for this property is xsd:string, meaning the values must be strings.
     - A minimum count (sh:minCount) of 1 is set, making this property mandatory; each schema:PostalAddress instance must have at least one schema:addressLocality value.

   - **Property for schema:addressCountry**:
     - The path schema:addressCountry specifies the property being constrained.
     - The datatype for this property is xsd:string, meaning the values must be strings.
     - A minimum count (sh:minCount) of 1 is set, making this property mandatory; each schema:PostalAddress instance must have at least one schema:addressCountry value.

**Property for schema:postalCode**:
     - The path schema:postalCode specifies the property being constrained.
     - The datatype for this property is xsd:string, meaning the values must be strings.
     - A minimum count (sh:minCount) of 1 is set, making this property mandatory; each schema:PostalAddress instance must have at least one schema:postalCode value.

**Property for schema:addressRegion**:
     - The path schema:addressRegion specifies the property being constrained.
     - The datatype for this property is xsd:string, meaning the values must be strings.
     - No minimum count is specified, so this property is optional; it can appear zero or more times in a schema:PostalAddress instance.

**Property for schema:streetAddress**:
     - The path schema:streetAddress specifies the property being constrained.
     - The datatype for this property is xsd:string, meaning the values must be strings.
     - A minimum count (sh:minCount) of 1 is set, making this property mandatory; each schema:PostalAddress instance must have at least one schema:streetAddress value.


### Validation report:
There were no issues reported about this shape.

## WP6 and WP9: Linking a type from DBpedia via SKOS relation

To link the Hotel type in our dataset with a corresponding type from DBpedia using a SKOS (Simple Knowledge Organization System) relation, we did the following steps:

**Identification of the corresponding type in DBpedia:**
In DBpedia we could figure out the type for hotels is typically dbo:Hotel. 

**Choosing of a suitable SKOS relation:**
SKOS provides several properties for linking concepts, including skos:exactMatch, skos:closeMatch, skos:broadMatch, and skos:narrowMatch. For linking our Hotel type to DBpedia's Hotel type, skos:exactMatch or skos:closeMatch is propably the most appropriate:

* skos:exactMatch if the concepts are considered identical in meaning.
* skos:closeMatch if the concepts are very similar but not identical.

**Adding the SKOS relation to our dataset:**
Adding a triple to our RDF dataset that uses the chosen SKOS property to link our Hotel type to the DBpedia Hotel type.

**This is our code snippet in turtle:**

`@prefix schema: <http://schema.org/> .`
`@prefix skos: <http://www.w3.org/2004/02/skos/core#> .`
`@prefix dbo: <http://dbpedia.org/ontology/> .`

`schema:Hotel a skos:Concept ;`
    `skos:exactMatch dbo:Hotel .`

