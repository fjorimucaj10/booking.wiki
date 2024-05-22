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

| Schema Class | Count | Percentage |
|--------------|-------|------------|
| Hotel        | 1007  | 100.0%     |

| Schema Property  | Count | Percentage |
|------------------|-------|------------|
| url              | 1007  | 10.53%     |
| @context         | 1007  | 10.53%     |
| address          | 1007  | 10.53%     |
| priceRange       | 1007  | 10.53%     |
| description      | 1007  | 10.53%     |
| hasMap           | 1007  | 10.53%     |
| name             | 1007  | 10.53%     |
| @type            | 1007  | 10.53%     |
| image            | 1007  | 10.53%     |
| aggregateRating  | 497   | 5.20%      |

Each row in the table represents either a schema class or a schema property. For schema classes, we have columns for the class name, count, and percentage. For schema properties, we have columns for the property name, count, and percentage.

This table provides a concise summary of the ontology used by the data, showing the distribution of schema classes and properties along with their relative frequencies.

## WP4 - Implementation of RDFS Reasoning

Booking.com use RDFS inferencing:

## RDFS Entailment Rules for Booking.com Schema Data



### rdfs2
| Rule Name | If E contains:                                | Then add:                           |
|-----------|-----------------------------------------------|-------------------------------------|
| rdfs2     | `"address": {...}, "@type": "Hotel"`         | `"address": {...}, "@type": "GeoCoordinates"` |

### rdfs3
| Rule Name | If E contains:                               | Then add:                             |
|-----------|----------------------------------------------|---------------------------------------|
| rdfs3     | `"priceRange": "Prices for upcoming dates..."`, `"@type": "Hotel"` | `"priceRange": "Prices for upcoming dates...", "@type": "QuantitativeValue"` |

### rdfs5 
Rule: If a property is a subproperty of another property, then any subject-object pair related by the subproperty are also related by the superproperty.
If `schema:aggregateRating` is a subproperty of `schema:rating`, then any entity with an `schema:aggregateRating` also has a `schema:rating`
| Rule Name | If E contains:                         | Then add:                          |
|-----------|----------------------------------------|------------------------------------|
| rdfs5     | `"@type": "Hotel"`, `"aggregateRating": {...}` | `"@type": "AggregateRating"`      |

### rdfs6
####Rule: Every property is an instance of `rdf:Property`. 
If `schema:AggregateRating` is a property, then it is inferred to be of type `rdf:Property`. 
| Rule Name | If E contains:                 | Then add:                          |
|-----------|--------------------------------|------------------------------------|
| rdfs6     | `"@type": "AggregateRating"`  | `"@type": "Rating"`               |

### rdfs7
####SubProperty Transitivity **Rule:** If a property is a subproperty of another property, and that property is a subproperty of a third property, then the first property is a subproperty of the third property. **Example:** If `schema:aggregateRating` is a subproperty of `schema:rating`, and `schema:rating` is a subproperty of `schema:value`, then `schema:aggregateRating` is a subproperty of `schema:value`. 
| Rule Name | If E contains:                      | Then add:                          |
|-----------|-------------------------------------|------------------------------------|
| rdfs7     | `"@type": "AggregateRating"`       | `"@type": "Rating"`                |

### rdfs9
| Rule Name | If E contains:                               | Then add:                              |
|-----------|----------------------------------------------|----------------------------------------|
| rdfs9     | `"@type": "Place"`, `"hasMap": "..."`       | `"@type": "Map"`, `"image": "..."`     |

### rdfs10
| Rule Name | If E contains:                                | Then add:                                |
|-----------|-----------------------------------------------|------------------------------------------|
| rdfs10    | `"@type": "Place"`, `"hasMap": "..."`        | `"@type": "ImageObject"`, `"hasMap": "..."` |

### rdfs11
| Rule Name | If E contains:                          | Then add:                            |
|-----------|-----------------------------------------|--------------------------------------|
| rdfs11    | `"@type": "ImageObject"`, `"image": "..."` | `"@type": "ImageObject"`           |



