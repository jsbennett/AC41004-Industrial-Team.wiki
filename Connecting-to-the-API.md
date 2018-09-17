### To get the field data from the database:
- Go to http://localhost:3000/getField
- You will get a JSON in the format of:<br/> 
{<br/>
   +"fields":[<br/>
      {<br/> 
         "farmFieldID":1,<br/>
         "farmID":1,<br/>
         "locationLong":56.4982,<br/>
         "locationLat":-3.07448,<br/>
         "cropName":"Potatoes",<br/>
         "datePlanted":"2018-09-11T23:00:00.000Z",<br/>
         "expectedHarvest":"2018-12-21T00:00:00.000Z",<br/>
         "timeToMature":100,<br/>
         "phLevel":6,<br/>
         "moistureLevel":50<br/>
      },<br/>
....<br/>
}<br/>