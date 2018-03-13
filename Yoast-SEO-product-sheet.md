# Yoast SEO product sheet

Below you will find a draft containing a product specification for Yoast SEO. It starts with a general specification, describing the functionality a Yoast SEO module should always guarantee, regardless of the platform for which it has been built. Further down you will find more platform specific requirements.

## Table of contents

- [Yoast SEO: general specification](#yoast-seo-general-specification)
	- [Technical SEO (out of the box)](#technical-seo-out-of-the-box)
	- [Onpage SEO and content analysis](#onpage-seo-and-content-analysis)
		- [Page specific metadata](#page-specific-metadata)
		- [Globally set metadata](#globally-set-metadata)
		- [Advanced SEO metadata](#advanced-seo-metadata)
		- [Content analysis](#content-analysis)
	- [Structured metadata](#structured-metadata)
		- [`Website` Structured metadata (`ld+json`)](#website-structured-metadata-ldjson)
			- [`Website` example](#website-example)
		- [`Person` or `Company` Structured metadata (`ld+json`)](#person-or-company-structured-metadata-ldjson)
			- [`Person` example](#person-example)
			- [`Organization` example](#organization-example)
- [Magento SEO](#magento-seo)

## Yoast SEO: general specification

### Technical SEO (out of the box)

Some things need to work out of the box when the module is enabled.

- The site needs to have pretty permalinks. System permalinks should refer to their human readable equivalents through canonicals.
- Every page needs to have a rel="canonical" that defaults to its generated pretty url. See [rel=canonical: the ultimate guide](https://yoast.com/rel-canonical/) on Yoast.com.
- The site needs to handle paginated content well. Paginated content should have `rel="next"` and/or `rel="prev"` tags. See [Google's documentation on paginated content](https://support.google.com/webmasters/answer/1663744?hl=en).
- Searchresults and archive pages that should be public should have meta robots tags `noindex, follow`.
- Category pages which are paginated should index all pages in the series (previous advice suggested that only the first page should be indexed).

### Onpage SEO and content analysis

For onpage SEO two sides should be covered:
   
1. On the technical side, SEO metadata needs to be included in the head of every page. This also includes social metadata like [OpenGraph](https://developers.facebook.com/docs/sharing/opengraph) and [Twitter](https://dev.twitter.com/cards/overview) metadata.  
2. On the content side, the user should be able to optimize content for SEO. For this we have built a fully client side content analysis tool.

#### Page specific metadata

For each page, a user needs to be able to set the following metadata:  

- `<title>`  
 - `content`: SEO title field in Yoast Snippet editor.  
 - _if empty_, `content`: Title of the page.  
- `<meta name="description">`  
 - `content`: The meta description field in the Yoast Google Snippet editor  
 - _exclude if empty_.  
- `<meta property="og:locale" />`  
 - `content`: Locale of the content.  
 - _exclude if empty_  
- `<meta property="og:type" />`  
 - _if homepage_, `content`: website  
 - _if singular content (post, page or equivalent)_, `content`: article  
 - _if archive or portal_, `content`: object  
- `<meta property="og:title" />`  
 - `content`: Facebook title field.  
 - _if empty_, `content`: SEO title field in Yoast Snippet editor  
 - _if empty_, `content`: Title of the page.  
- `<meta property="og:description" />`  
 - `content`: Facebook description field.  
 - _if empty_, `content`: Metadescription field in Yoast Snippet editor  
 - _if empty_, `content`: Excerpt of the content  
 - _exclude if empty_  
- `<meta property="og:url" />`  
 - `content`: The canonical url of the page  
- `<meta property="og:image" />`  
 - `content`: The Facebook image field.
 - _if empty_, Main or featured image for the content.  
 - _if empty_, Images present in the content.  
- `<meta name="twitter:description" />`  
 - `content`: Twitter description field.  
 - _if empty_, `content`: Facebook description field.  
 - _if empty_, `content`: Metadescription field in Yoast Snippet editor  
 - _if empty_, `content`: Excerpt of the content  
 - _exclude if empty_  
- `<meta name="twitter:title" />`  
 - `content`: Twitter title input field.  
 - _if empty_, `content`: Facebook title input field.  
 - _if empty_, `content`: SEO title field in Yoast Snippet editor  
 - _if empty_, `content`: Title of the page.  
- `<meta name="twitter:image" />`  
 - `content`: The Twitter image field.
 - _if empty_, `content`: The Facebook image field.  
 - _if empty_, `content`: Main or featured image for the content.  
 - _if empty_, `content`: Images present in the content.  

#### Globally set metadata

As a site owner, I want to be able to set the following metadata globally:

- `<meta property="og:site_name" />`  
 - `content`: The sitename   
- `<meta property="fb:admins" />`  
 - `content`: List of the website's Facebook page admin ids (comma separated).
- `<meta property="fb:pages" />`  
 - `content`: Facebook page id.  
- `<meta name="twitter:card" />`
 - `content`: The selected twitter card type.
 - Supported types: 
  - `summary` (Summary)  
  - `summary_large_image` (Summary with large image)  
 - See [Twitter docs on card types](https://dev.twitter.com/cards/types)  
- `<meta name="twitter:site" />`  
 - `content`: The Twitter handle of the Twitter profile associated with the site (also used for `People` and `Organization` structured metadata).

#### Advanced SEO metadata

Optionally, we might also want to include a few options for setting the robots meta.

- As an advanced user, I want to be able to set the following `<meta name="robots">` tags for every page: 
 - `index` / `noindex`
 - `follow` / `nofollow`
 - `noodp`
 - `noimageindex`
 - `noarchive`
 - `nosnippet`
- As an advanced user, I need to be able to set the `canonical` url for every page.

#### Content & Readability analysis

For content & readability analysis, we've built a tool called [YoastSEO.js](https://github.com/Yoast/YoastSEO.js). It's able to analyze content for a whole range of SEO, accessibility and readability checks.

Example of the SEO & accessibility checks
![SEO & Accessibility Analysis](https://review.yoast.com/uploads/SEO_analysis_200F8B43.png)

Example of the readability checks
![Readability checks](https://review.yoast.com/uploads/Readability_200F8C25.png)

YoastSEO.js also contains a Google snippet editor which contains a preview of how the page will (probably) be displayed in Google desktop or mobile search and an editor in which users can edit the title, slug and meta description intuitively.

Snippet editor (desktop)
![Desktop snippet editor](https://review.yoast.com/uploads/Edit_Post_‹_Yoast_—_WordPress_200F9251.png)

Snippet editor (mobile)
![Mobile snippet editor](https://review.yoast.com/uploads/Edit_Post_‹_Yoast_—_WordPress_200F9224.png)

These UI elements should be integrated into the content editing experience and should update in a realtime or semi-realtime manner. For inspiration, implementors are recommended to take a look at how these elements are integrated in [Yoast SEO for WordPress](https://wordpress.org/plugins/wordpress-seo/).

### Structured metadata

#### `Website` Structured metadata (`ld+json`)

- An `ld+json` script should be output in the head of the home page (possibly also about page?) containing structured [`Website`](https://schema.org/WebSite) metadata.
- As a site owner, I should be able to set a `name` (Sitename) and an `alternateName` (Alternate name) for my site.
- If my site has public search functionality, a `SearchAction` should be automatically added giving Google the possibility to put a searchbox in its searchresults, allowing people to search on my site straight from Google. See [Google's Sitelinks Searchbox documentation](https://developers.google.com/search/docs/data-types/sitelinks-searchbox).

##### `Website` example

```JSON
{
	"@context":"http:\/\/schema.org",
	"@type":"WebSite",
	"url":"https:\/\/yoast.com\/",
	"name":"Yoast",
	"alternateName":"Yoast.com",
	"potentialAction":{
		"@type":"SearchAction",
		"target":"https:\/\/yoast.com\/?s={search_term_string}",
		"query-input":"required name=search_term_string"
	}
}
```

#### `Person` or `Company` Structured metadata (`ld+json`)

- An `ld+json` script should be output in the head of the home page (possibly also about page?) containing structured [`Person`](https://schema.org/Person) or [`Organization`](https://schema.org/Organization) metadata.
- As a site owner, I should be able to tell Yoast SEO if my site represents a `Person` (Person) or an `Organization` (Company).
- For a `Person`, I need to be able to set a name.
- For an `Organization`, I need to be able to set a name and upload a logo.
- For both a `Person` or `Organization`, I need to be able to set the social profiles associated with it, which will be output in the `sameAs` property of the structured metadata. The following social profiles should be included (none are required):
 - Facebook
 - Instagram
 - Twitter
 - Linkedin
 - Youtube
 - Pinterest
 - Myspace
 - Google+


##### `Person` example

```JSON
{
	"@context":"http:\/\/schema.org",
	"@type":"Person",
	"url":"http:\/\/person.example.org\/",
	"sameAs":[
		"https:\/\/www.facebook.com\/examplePerson",
		"https:\/\/instagram.com\/examplePerson\/",
		"https:\/\/www.linkedin.com\/company\/person.example.com",
		"https:\/\/plus.google.com\/+ examplePerson\/posts",
		"https:\/\/myspace.com\/examplePerson",
		"https:\/\/www.youtube.com\/examplePerson",
		"https:\/\/www.pinterest.com\/examplePerson",
		"https:\/\/twitter.com\/examplePerson"
	],
	"name":"John Doe",
}
```

#### `Organization` example

```JSON
{
	"@context":"http:\/\/schema.org",
	"@type":"Organization",
	"url":"https:\/\/yoast.com\/",
	"sameAs":[
		"https:\/\/www.facebook.com\/yoast",
		"https:\/\/instagram.com\/yoast\/",
		"https:\/\/www.linkedin.com\/company\/yoast.com",
		"https:\/\/plus.google.com\/+Yoastcom\/posts",
		"https:\/\/myspace.com\/yoast",
		"https:\/\/www.youtube.com\/yoast",
		"https:\/\/www.pinterest.com\/yoast",
		"https:\/\/twitter.com\/yoast"
	],
	"name":"Yoast",
	"logo":"https:\/\/yoast-mercury.s3.amazonaws.com\/uploads\/2013\/02\/Yoast_Icon_Large_RGB.png"
}
```

## Magento SEO

- Magento's standard CMS functionality can be somewhat compared to WordPress in terms of content management because content is edited in one field only. Therefore the Yoast content analysis will be easy to integrate in the standard CMS functionality.
- Nice to have: there are a lot of modules that extend Magento's basic CMS functionality. Some add custom fields to the content editing experience. It would be nice to integrate with the most used amongst these modules.
- Products are not part of Magento's CMS functionality. These are in fact built up out of a pretty much endless set of fields. To integrate the content analysis for product detail pages, the approach that was chosen is to create a template for analysis in which we load a standard set of fields in logical positions. The template is then fed to the content analysis and analyzed for SEO and readability.
- Product category pages can be content only, product only (often with content widgets) or contain both content and a list of products. We should probably only integrate our content analysis for product category pages that contain content.
- Every variant to a product can have its own page or only be visible through a product page of a configurable product (a product with many variants i.e. different sizes and colors) or a bundle. One could think of a red XL shirt which is a separate product but is only shown on the product page for "shirt" as a variant.
- In case a product that is a variant to a configurable product does have its own page, should it canonicalize to the configurable product's page?
- It would probably be a good idea to add structured metadata for [`Product`](https://schema.org/Product). The idea is to only add properties that Google actually looks at. `offers` and `review` seem like good candidates. What else?
- Magento is licensed under OSL. We should check if there are any compatibility issues with GPLv3 that might bite us.
