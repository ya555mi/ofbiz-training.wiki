Party Data Model Task

JSON 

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


SQL

1) INSERT INTO PARTY (PARTY_ID,PARTY_TYPE_ENUM_ID,CUSTOMER_STATUS_ID) VALUES ('100102','PtyPerson','_NA_');

2) INSERT INTO PERSON (PARTY_ID,FIRST_NAME,LAST_NAME,GENDER,BIRTH_DATE,SALUTATION,MARITAL_STATUS_ENUM_ID,EMPLOYMENT_STATUS_ENUM_ID,OCCUPATION) VALUES ('100102','Yamini','Bhagat','F','1998-01-02', 'Ms ','MarsSingle','EmpsFullTime','Full Stack Developer');
3) INSERT INTO CONTACT_MECH (CONTACT_MECH_ID,CONTACT_MECH_TYPE_ENUM_ID,INFO_STRING) VALUES ('1001','CmtPostalAddress',null);
4) INSERT INTO CONTACT_MECH (CONTACT_MECH_ID,CONTACT_MECH_TYPE_ENUM_ID,INFO_STRING) VALUES ('1002','CmtTelecomNumber',null);
5) INSERT INTO CONTACT_MECH (CONTACT_MECH_ID,CONTACT_MECH_TYPE_ENUM_ID,INFO_STRING) VALUES ('1003','CmtEmailAddress','yaminibhagat1998@gmail.com');

6) INSERT INTO TELECOM_NUMBER (CONTACT_MECH_ID,COUNTRY_CODE,CONTACT_NUMBER) VALUES ('1002','+91','72248946943');

7) INSERT INTO POSTAL_ADDRESS (CONTACT_MECH_ID,TO_NAME,ADDRESS1,ADDRESS2,UNIT_NUMBER,CITY,POSTAL_CODE) VALUES ('1001','Yamini bhagat','Khatipura colony','Shukhliya',72,'Indore','452010');


8) INSERT INTO PARTY_CONTACT_MECH (PARTY_ID,CONTACT_MECH_ID,FROM_DATE) VALUES (‘100102’,'1001','2005-02-03 00:00:00'),(‘100102’,'1002','2005-02-03 00:00:00');