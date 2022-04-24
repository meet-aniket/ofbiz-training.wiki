## **Party Data model assignment**

When I started analyzing and part data modal, it was confusing for me because there were multiple entities and those entities were interconnected and had shared relationships between them like one-to-one, one-to-many, many-to-one, and many-to-many. But in data modal I observed a pattern which helped me a lot to understand the flow of data and how tables are connected with each other like suffix and prifixes in the name of entities, there is a common prefix which is used in most of the tables of party dat modal is **Party** keyword and there are many entities which hae direct or indirect relation with party table which shares a key with all of them is **partyId** which a unique and shared throughout the whole party data modal. 

### Here I have created a sample JSON data for inserting according to the data modal.

```JSON
{
	"firstName":"Aniket",
	"middleName": "Kumar",
	"lastName":"Kumar",
	"mobileNo":"9691207404",
	"gender":"M",
	"height":"5.8",
	"weight":"73",
	"email":"aniket.pandey@hotwaxsystems.com"
	"address":[
		{
			"firstName":"Aniket",
			"middleName": "Kumar",
			"lastName":"Pandey",
			"houseNo":"518",
			"streetAddress":null,
			"area":"Raund",
			"city":"Satna",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"485447",
			"addressType":"Home"
		},
		{
			"name":"Hotwax Systems",
			"houseNo":"80",
			"streetAddress":"Scheme Number 78",
			"area":"Part II, Vijay Nagar",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"452010",
			"addressType":"Office"
		}
	]
}
```