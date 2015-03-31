----------------------------
* DESCRIPTION: Gets all tours for the current users company. 
* URL: "api/tours"
* TYPE: "get"
* RESPONSE: 
```json
[
	{
		"id": 121,
		"ownerId": 1,
		"startDate": "2015-05-21",
		"startTime": "14:30:00",
		"tourTypeId": 3,
		"statusId": 1,
		"resources": [],
		"tourGroups": []
	},
	{
		"id": 123,
		"ownerId": 1,
		"startDate": "2015-05-21",
		"startTime": "13:30:00",
		"tourTypeId": 3,
		"statusId": 1,
		"resources": [
			{
				"id": 6,
				"name": "Private Dining Room #4",
				"startTime": "14:30:00",
				"startDate": "2015-05-21",
				"capacity": 24,
				"ownerId": 1,
				"tourId": 123,
				"duration": 90,
				"statusId": 1
			}
		],
		"tourGroups": [
			{
				"id": 1174,
				"portageId": 282,
				"tourId": 123,
				"groupSize": 12,
				"settled": false
			}
		]
	}
]
```
----------------------------
* DESCRIPTION: Gets all portages. 
* URL: "api/portages"
* TYPE: "get"
* RESPONSE: 
```json
[
    {
        "id": 534,
        "cruiseShipId": 29,
        "passengerCount": 2000,
        "dock": 3,
        "name": "Solstice",
        "arrivalDate": "2015-05-03",
        "arrivalTime": "07:00:00",
        "departureDate": "2015-05-03",
        "departureTime": "16:00:00",
        "allAboard": "15:30:00",
        "voyage": "",
        "location": "Ketchikan"
    },
    {
        "id": 535,
        "cruiseShipId": 29,
        "passengerCount": 2000,
        "dock": 3,
        "name": "Solstice",
        "arrivalDate": "2015-05-10",
        "arrivalTime": "07:00:00",
        "departureDate": "2015-05-10",
        "departureTime": "16:00:00",
        "allAboard": "15:30:00",
        "voyage": "",
        "location": "Ketchikan"
    }
]
```