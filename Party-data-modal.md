## **Assignment related to party Data model**

### Party: 
In an Enterprise application, Organizations and people are similar in many respects. They both have common characteristics that describe them, such as their credit rating, address, phone number, fax number, or e-mail address. Organizations and people can also serve in similar roles as parties to contracts, buyers, sellers responsible parties, or members of other organizations.

A Party entity is a master entity. In which we store all related entityIds. For creating **personType** we give **partyTypeId**.

**Example**: "partyTypeId": "PERSON" && partyId as well

### RoleType:
RoleType entity defines the role of the PERSON.

### PartyRole:
PartyRole entity defines the role of party and this entity is associated with **Party** and **RoleType** entities.
There is a **many-to-many** relation between **Party** and **RoleType** entity.

### ContactMech:
ContactMech entity stores the contact mechanism of party or person.

### PostalAddress:
PostalAddress entity helps us to create all type of addresses related to a party.

### TelecomNumber:
This entity helps us to create contact number for a party, this has one-to-one relation between **ContactMech** entity.

### PartyContactMech:
This entity is associated with **Party** and **ContactMech** entities.

### PartyContactMechPurpose:
This entity is associated with **Party** and **ContactMech** entities and gives the purpose like: "contactMechPurposeTypeId" : "GENERAL_LOCATION".

There is **many-to-many** relation between **Party** and **ContactMech** entities.

### Conclusion:
When I started analyzing and part data modal, it was confusing for me because there were multiple entities and those entities were interconnected and had shared relationships between them like one-to-one, one-to-many, many-to-one, and many-to-many. But in data modal I observed a pattern which helped me a lot to understand the flow of data and how tables are connected with each other like suffix and prefixes in the name of entities, there is a common prefix which is used in most of the tables of party dat modal is **Party** keyword and there are many entities which hae direct or indirect relation with party table which shares a key with all of them is **partyId** which a unique and shared throughout the whole party data modal. 

**Here I have created a sample JSON data for inserting according to the data modal.**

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

### Insert statements:
Now, we have our sample JSON data and now we will insert this data into systems using queries 

1. First we will insert record into the master entity query to get the **partyId**
```SQL
insert into party (party_id,party_type_id,status_id) values ('8000','PERSON','PARTY_ENABLED')
```

> Person entity has the foreign key relationship with the party as its parent entity so each time when we add a new person we always have to create a new party. (it has many-to-one relation ship with the **Party** entity)

2. Secondly we create the person using the **partyId** 
```SQL
(party_id,first_name,last_name,personal_title,gender,birth_date,height,weight) values ('8000','Aniket','Pandey','Mr.','M','1999-11-15',5.8,73)
```

3. Then we add the contact information of the person
```SQL
insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('8000','EMAIL_ADDRESS','aniket.pandey@hotwaxsystems.com')

insert into telecom_number (contact_mech_id,country_code,contact_number) values ('8001','91',9691207404)

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('8002','POSTAL_ADDRESS',null)
insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('8002','aniket pandey',’Home’,'Raund','Satna',518,'Satna','485447','IND','IN-MP')
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('8000','8002','2000-01-02 01:00:01')


insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('8003','POSTAL_ADDRESS',null)
insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('8003','Hotwax Systems','Office','Scheme Number 78','Part II, Vijay Nagar',80,'Indore','452010','IND','IN-MP')
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('8000','8003','2000-01-01 00:00:05')
```

