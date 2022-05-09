Party Data Model Task

```JSON 

[
{
    "partyId": "100102"
    "partyTypeEnumId": "PtyPerson",
    "customerStatusId":"_NA_",
“customer_details” : { 
"lastName": "Bhagat",
"firstName": "Yamini",
"partyId": "100102",
"salutation":"Ms",
"gender":"F",
"birthDate":"1998-01-02",
"maritalStatusEnumId":"MarsSingle",
"employmentStatusEnumId":"EmpsFullTime",
"occupation":"Full Stack Developer",
“address” :[
{
	 “infoString” :”yamini.bhagat@hotwaxsystem.com”,
	 “houseNo”:”72”,
      “streetAddress”:”Khatipura colony”,
	 “area”:”Shukhliya”,
	 “city”:”Indore”,
	 “state”:”Madhya Pradesh”,
	 “country”:”India”,
      “postalCode”:”452010”,
      “addressType”:”Home”,
“contactNumber”:”7224846943”,
“countryCode”:”+91”
},
{
      “streetAddress”:”Sagar”,
	 “area”:”Pipra”,
	 “city”:”Motihari”,
	 “state”:”Bihar”,
	 “country”:”India”,
      “postalCode”:”845401”,
      “addressType”:”Home”
},
]
}},
{
    "partyId": "100103"
    "partyTypeEnumId": "PtyPerson",
    "customerStatusId":"_NA_",
“customer_details” : { 
"lastName": "Nair",
"firstName": "Ruhi",
"partyId": "100103",
"salutation":"Ms",
"gender":"F",
"birthDate":"2001-01-02",
"maritalStatusEnumId":"MarsSingle",
"employmentStatusEnumId":"EmpsFullTime",
"occupation":"Full Stack Developer",
“address” :[
{
	 “infoString” :”Ruhi810722@gmail.com”,
	 “houseNo”:”14B”,
      “streetAddress”:”Veena nagar”,
	 “area”:”Shukhliya”,
	 “city”:”Indore”,
	 “state”:”Madhya Pradesh”,
	 “country”:”India”,
      “postalCode”:”452010”,
      “addressType”:”Home”,
“contactNumber”:”8878872427”,
“countryCode”:”+91”

},
{
      “streetAddress”:”VenMoney”,
	 “area”:”VenMoney”,
	 “city”:”Chengannur”,
	 “state”:”Keral”,
	 “country”:”India”,
      “postalCode”:”689121”,
      “addressType”:”Home”
},
]
}}
]
```


SQL

1) INSERT INTO PARTY (PARTY_ID,PARTY_TYPE_ENUM_ID,CUSTOMER_STATUS_ID) VALUES ('100102','PtyPerson','_NA_');

2) INSERT INTO PERSON (PARTY_ID,FIRST_NAME,LAST_NAME,GENDER,BIRTH_DATE,SALUTATION,MARITAL_STATUS_ENUM_ID,EMPLOYMENT_STATUS_ENUM_ID,OCCUPATION) VALUES ('100102','Yamini','Bhagat','F','1998-01-02', 'Ms ','MarsSingle','EmpsFullTime','Full Stack Developer');
3) INSERT INTO CONTACT_MECH (CONTACT_MECH_ID,CONTACT_MECH_TYPE_ENUM_ID,INFO_STRING) VALUES ('1001','CmtPostalAddress',null);
4) INSERT INTO CONTACT_MECH (CONTACT_MECH_ID,CONTACT_MECH_TYPE_ENUM_ID,INFO_STRING) VALUES ('1002','CmtTelecomNumber',null);
5) INSERT INTO CONTACT_MECH (CONTACT_MECH_ID,CONTACT_MECH_TYPE_ENUM_ID,INFO_STRING) VALUES ('1003','CmtEmailAddress','yaminibhagat1998@gmail.com');

6) INSERT INTO TELECOM_NUMBER (CONTACT_MECH_ID,COUNTRY_CODE,CONTACT_NUMBER) VALUES ('1002','+91','72248946943');

7) INSERT INTO POSTAL_ADDRESS (CONTACT_MECH_ID,TO_NAME,ADDRESS1,ADDRESS2,UNIT_NUMBER,CITY,POSTAL_CODE) VALUES ('1001','Yamini bhagat','Khatipura colony','Shukhliya',72,'Indore','452010');


8) INSERT INTO PARTY_CONTACT_MECH (PARTY_ID,CONTACT_MECH_ID,FROM_DATE) VALUES (‘100102’,'1001','2005-02-03 00:00:00'),(‘100102’,'1002','2005-02-03 00:00:00');



Order Data Model.

JSON

{
“Orders”:{
    "orderId": "100000",
    "orderName": "Test Order 1",
    "currencyUomId": "USD",
    "salesChannelEnumId": "ScWeb",
    "statusId": "OrderPlaced"
    "productStoreId": "OMS_DEFAULT_STORE",
    "placedDate": "2022-04-17",
    "approvedDate": "2022-04-19",
“order_part”:[{
    "orderId": "100000",
     “orderPartSeqId”:”01”,
    "partName": "Test Order Part 1",
    "facilityId": "ZIRET_WH",
    "shipmentMethodEnumId": "ShMthGround",
    "customerPartyId": "100102",
    "statusId": "OrderPlaced",
     "partTotal": 54.97,
    "item_details": [{
        "productId": "100000",
        "itemDescription": "jacket Product Unit One",
        "quantity": "1",
        "unitAmount": "16.99"
    },
    {
        "productId": "100001",
        "itemDescription": "Hoodie Product Unit Two",
        "quantity": "2",
        "unitAmount": "18.99"
  }]
}]
}
}
 
SQL
 
INSERT INTO order_header (ORDER_ID, ORDER_NAME, PLACED_DATE, APPROVED_DATE, STATUS_ID, CURRENCY_UOM_ID, PRODUCT_STORE_ID, SALES_CHANNEL_ENUM_ID) VALUES ('100000', 'Test Order 1', '2022-04-17', '2022-04-19', 'OrderPlaced', 'USD', 'OMS_DEFAULT_STORE', 'ScWeb');
 
 
 
INSERT INTO order_part (ORDER_ID, ORDER_PART_SEQ_ID, PART_NAME, STATUS_ID, CUSTOMER_PARTY_ID, FACILITY_ID, `SHIPMENT_METHOD_ENUM_ID`) VALUES ('100000', '01', 'Test Order Part 1', 'OrderPlaced', '100102', 'ZIRET_WH', 'ShMthGround');
 
INSERT INTO order_item (ORDER_ID, ORDER_ITEM_SEQ_ID, ORDER_PART_SEQ_ID, PRODUCT_ID, ITEM_DESCRIPTION, QUANTITY, UNIT_AMOUNT) VALUES ('100000', '01', '01', '100000', 'jacket Product Unit One', '1', '16.99');
 
INSERT INTO order_item (ORDER_ID, ORDER_ITEM_SEQ_ID, ORDER_PART_SEQ_ID, PRODUCT_ID, ITEM_DESCRIPTION, QUANTITY, UNIT_AMOUNT) VALUES ('100000', '01', '02', '100001', 'hoodie Product Unit One', '2', '18.99');
 
 
Some important points related to the data model.
 
1. ContactMech entity is immutable means When we update the existing contact then-new record will be created.
2. We can take the data of the contactMech entity for historical purposes.
3. If any entity has a Many-to-Many relationship then this entity also has a thruDate and fromDate.
4. Many-to-many relationships are time-sensitive that's why it is content thru date and from date.
5. SQL field also cares about the camel case.
like-:orderId,orderPart
6. UOM entity the full form of UNIT OF MEASUREMENT.moqui provides us a facility to measure currency, data size, etc.
7. Whenever we discuss quantity then uom(Unit of measurement) will come.
8. If we write a table name using 2 to 3 words then SQL separates that with the help of (_)
9. We can see the Extensibility pattern in the data model.
10. Attribute implementation of Extensibility pattern.
Ex:- If we want to add a new field in the existing table then it is not possible to alter the existing data model that why we using the attribute. With the help of the attribute table, we can add a new field.
11. Like we have an order header table and we want to add a new field then we use an attribute. We can create an order attribute table and add this table to the order header table.
12. An attribute is a suffix of that table in which we want to add the new field. Like orderHeader->orderAttribute.
13. For the Attribute table, some important table is needed.
 attribute type-> Which type of Attribute do we want to add.
14. Localization and Internalization both are critical capabilities of the framework.
15. CommunicationEvent entity->When we want to store communication of two parties then we will use a communication event.
16. Life cycle event of order.-> These types of data that are not documented when events run then we can use the CommunicationEvent entity to store that type of data.
17. Self Document-> The data which is already documented at the framework level it is known as framework level handling.
18. Order Block list->We are using this entity to track the fraud .but now we use an external service to track the fraud because this topic become large we can’t handle this with a single software.
19. OrderHeaderWorkEffort->This entity is used for tracking the work of the order.
