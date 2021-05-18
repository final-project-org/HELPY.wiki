### Database Schema

# For the user we can use this template

```json
{
	"_id": "ObjectId",
	"name": "John Doe",
	"email": "example@gmail.com",
	"password": "password",
	"phone": "0455 55 55 55",
	"avatar": "image file",
        "role": "0 or 1",
	"address": {
		"city": "Brussel",
		"streetName": "example address",
                 "box":"47",
		"zipCode": "3000"
	}
}
```
# For creating help(who wants to help or needs to help) we can use this template

```json
{
	"_id": "ObjectId",
	"name": "John Doe",
	"email": "example@gmail.com",
	"password": "password",
	"phone": "0455 55 55 55",
	"avatar": "image file",
        "role": "0 or 1",
	"address": {
		"city": "Brussel",
		"streetName": "example address",
                 "box":"47",
		"zipCode": "3000"
	}
	"wantsToHelp": "boolean",
	"helpTitle": "I want go shopping for you",
	"description": "String",
	"availableSlot": ["anytime", "08.00-12.00"],
	"category": "shop"
}
```
