### Database Schema

# For the user we can use this template

```json
{
	"_id": "ObjectId",
	"name": {
		"first": "John",
		"last": "Doe"
	},
	"email": "example@gmail.com",
	"password": "password",
	"phone": "0455 55 55 55",
	"image": "image file",
	"address": {
		"city": "Brussel",
		"address": "example address",
		"postcode": "3000"
	}
}
```
# For creating help(who wants to help) we can use this template

```json
{
	"_id": "ObjectId",
	"category": "shop",
	"items": [{
		"name": {
			"first": "John",
			"last": "Doe"
		},
		"email": "example@gmail.com",
		"phone": "0455 55 55 55",
		"address": {
			"city": "Brussel",
			"address": "example address",
			"postcode": "3000"
		},
		"helpTitle": "I want go shopping for you",
		"availableSlot": ["anytime", "08.00-12.00"]
	}, {
		"name": {
			"first": "John",
			"last": "Doe"
		},
		"email": "example@gmail.com",
		"phone": "0455 55 55 55",
		"address": {
			"city": "Brussel",
			"address": "example address",
			"postcode": "3000"
		},
		"helpTitle": "I want go shopping for you second",
		"availableSlot": ["anytime", "08.00-12.00"]
	}]
}
```
# For creating help(who needs to help) we can use this template

```json
{
	"_id": "ObjectId",
	"category": "shop",
	"items": [{
		"name": {
			"first": "John",
			"last": "Doe"
		},
		"email": "example@gmail.com",
		"phone": "0455 55 55 55",
		"address": {
			"city": "Brussel",
			"address": "example address",
			"postcode": "3000"
		},
		"helpTitle": "Somebody help me about my daily shopping",
		"availableSlot": ["anytime", "08.00-12.00"]
	}, {
		"name": {
			"first": "John",
			"last": "Doe"
		},
		"email": "example@gmail.com",
		"phone": "0455 55 55 55",
		"address": {
			"city": "Brussel",
			"address": "example address",
			"postcode": "3000"
		},
		"helpTitle": "Somebody help me about my daily shopping second",
		"availableSlot": ["anytime", "08.00-12.00"]
	}]
}
```