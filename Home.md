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

_SubClassOf Entailment:_
In Booking.com's ontology, they have classes like Accommodation, Hotel, and Apartment. We are focusing in Hotel which is subclasses of Accommodation, and a user searches for available accommodations, the inference engine automatically include hotels in the search results because they are subclasses of Accommodation. This ensures that users are presented with a comprehensive list of available options.

_SubPropertyOf Entailment:_
We infer subproperty relationships based on the properties used in the data. There are properties like hasPriceRange and hasMap, and hasMap is considered a more specific version of hasLocation, we can infer that hasMap is a subproperty of hasLocation.

_Domain Entailment:_
Considering the property address, which contains information about the address of each hotel, we can infer that each hotel entity is an instance of the domain class associated with the address property (i.e., PostalAddress). This ensures that the data conforms to the expected structure.

_Range Entailment:_
For properties like aggregateRating, which contain rating values, we can infer that the range of these properties includes numerical values representing ratings. Additionally, for properties like priceRange, we can infer that the range includes textual representations of price ranges.

