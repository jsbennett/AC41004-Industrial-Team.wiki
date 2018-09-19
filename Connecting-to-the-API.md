### To get the the markers from the API:
- Go to http://localhost:3000/api/getMarkers
- You will get a JSON in the format of:<br/> 
   {<br/>
  "markers": [<br/>
    {<br/>
      "MarkerID": 11,<br/>
      "FieldID": 1,<br/>
      "LocationID": 1,<br/>
      "Type": "Field",<br/>
      "FarmID": 1,<br/>
      "Latitude": 56.4941,<br/>
      "Longitude": -2.82058<br/>
    },<br/>
    {<br/>
      "MarkerID": 13,<br/>
      "FieldID": 0,<br/>
      "LocationID": 2,<br/>
      "Type": "Farm",<br/>
      "FarmID": 1,<br/>
      "Latitude": 56.4,<br/>
      "Longitude": -2.82058<br/>
    }<br/>
  ]<br/>
}<br/>

### To get a field information to display in a POI
- go to http://localhost:3000/api/getField/fieldId replacing fieldId with an ID of a field
- You get a JSON returned in the format: <br/>
{  <br/>
   "field":{  <br/>
      "farmFieldID":1,<br/>
      "locationLong":-2.82058,<br/>
      "locationLat":56.4941,<br/>
      "cropName":"Potatoes",<br/>
      "datePlanted":"2018-09-18T23:00:00.000Z",<br/>
      "expectedHarvest":"2018-12-28T00:00:00.000Z",<br/>
      "timeToMature":100,<br/>
      "phLevel":1,<br/>
      "moistureLevel":1,<br/>
      "image1Date":"2018-09-18T23:00:00.000Z",<br/>
      "image2Date":"2018-10-08T23:00:00.000Z",<br/>
      "image3Date":"2018-10-29T00:00:00.000Z",<br/>
      "image4Date":"2018-11-18T00:00:00.000Z",<br/>
      "image5Date":"2018-12-28T00:00:00.000Z"<br/>
   }<br/>
}<br/>