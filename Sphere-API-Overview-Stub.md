# Introduction		
The Outbrain Sphere API is a REST API that allows you to obtain web content recommendations that may interest your users, and to configure user interests, enabling the recommendations to be tailored specifically to each user’s preferences. Displaying links to additional interesting content on your site enriches your user’s experience, and can be a valuable source of revenue.

The content recommendations that the Sphere API provides are links to web sites or articles, general categories, and specific topics. The recommended sites are curated from among the world’s leading, high-quality content sites. Currently only English-language sites are supported.

“Categories” are general subjects such as “Sports”, “Technology”, “Arts” and so on, which reside in a hierarchy defined by Outbrain. “Topics” are more specific “tag-like” subjects, such as person or company names, or events. Category and topic names are provided in English.
This page provides a high-level overview of the Sphere API and how to use it. For a more detailed description of the Sphere API methods, please refer to the [Sphere API Page](http://developers.sphere.com/docs).

# Usage Examples	
## Use Case 1	
## Use Case 2	
## Use Case 3	
# Workflow Overview	
## Getting Recommendations
By calling the GET method on Sphere’s “recommendations” endpoint, you can request recommended sites, documents (articles within a site), categories or topics. You supply a user ID to this call, so that the results are customized according to the specific user’s interests. You can also supply “filters” on the request, such as requesting only documents that refer to certain topics, or sites that refer to certain categories.
See [Sphere API - GET Recommendations](http://developers.sphere.com/docs/#!/Recommendations) to learn more about retrieving recommendations.

## Getting and Updating User Interests	
Sphere saves user interests regarding sites, documents, categories and topics. An interest profile is stored for each user, containing the interest status for each type of item. An item’s interest status is one of the following:

* **Interested** – the user has expressed an interest in the item.
* **Not interested** – the user has stated explicitly that he or she is not interested in the item.
* **Neutral** – the user has expressed neither interest nor disinterest in the item.

When a new user starts accessing Sphere recommendations, all interest statuses are “Neutral”. Over time, as the user is given the opportunity to select interest values for sites, documents, categories and topics, the user’s interest profile becomes more and more customized to his or her tastes. When a user selects an interest value for a specific item, your application calls the appropriate Sphere API method to store the new value (“Interested”, “Not Interested” or “Neutral”).

Additional API methods allow you to retrieve all user interest values, or only values for items of a specific type (e.g. only sites or only categories).

***
**NOTE:** Interest values that were set in a specific application can be retrieved by that application, but are not available to any other application.
***

# Sphere API Overview	
## Main Entities	
These are the main entities (also known as “endpoints”) to which the Sphere API refers:

* **Site** – represents a web site, and therefore has a URL attribute.
* **Document**– represents a web document (specific page/article), and therefore has a URL attribute.
* **Category**– a single category from the Sphere category hierarchy. Each category has a textual name and a hierarchy “path”, that shows all parent categories of the given category.
* **Topic** – a tag-like, specific subject, such as a person name, provided as a textual value.

All recommendations have one of these types. The user can set an interest value for any site, document, category or topic item.

## Interface	
REST, HATEOAS, HTTP methods

## Obtaining and Using the API Key and User ID
TBD.
	
## GET Parameters
limit, offset, sort, expand, filter, contextId, endPointId, interestFlag

## Status Codes	
HTTP return codes

# Implementing the Sphere Style Guide		
Overview of what the style guide is and why it's necessary/recommended; link to the detailed style guide and download package.
