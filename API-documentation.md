# DataPoints

_DataPoints are a holder for a collection of measurements. And have the following properties_
* **label, String** _an arbitrary name for the user to differentiate between several DataPoints_
* **quantity, String** _the physical quantity like "Velocity" or "Temperature"_
* **unit, String** _the unit of measurement like "m/s" or "°C"_

### POST /longitudinal/datapoints

_Creates a datapoint according with the supplied properties and returns the created entry_

**request**

```javascript
{
  label: String,
  quantity: String,
  unit: String  
}
```
     

**response**

```javascript
{
  id: integer,
  label: String,
  quantity: String,
  unit: String  
}
```

### PUT /longitudinal/datapoint/:id

_Updates (only) the supplied properties on the DataPoint_

### DELETE /longitudinal/datapoint/:id

_Destroys a DataPoint and its associated Measurements_

### GET /longitudinal/datapoint/:id

_Retrieves a DataPoint_