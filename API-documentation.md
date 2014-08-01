# DataPoints

_DataPoints are a holder for a collection of measurements. And have the following properties_
* **label, String** _an arbitrary name for the user to differentiate between several DataPoints_
* **quantity, String** _the physical quantity like "Velocity" or "Temperature"_
* **unit, String** _the unit of measurement like "m/s" or "°C"_

### POST /longitudinal/datapoints

_Creates a datapoint with the supplied properties (all are required) and returns the created entry_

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
Status: 201
{
  id: integer,
  label: String,
  quantity: String,
  unit: String  
}
```

### PUT /longitudinal/datapoint/:id

_Updates (only) the supplied properties on the DataPoint. All fields are optional_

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
Status: 200
{
  id: integer,
  label: String,
  quantity: String,
  unit: String  
}
```

### DELETE /longitudinal/datapoint/:id

_Destroys a DataPoint and its associated Measurements_

**response**
```javascript
Status: 200
```
### GET /longitudinal/datapoint/:id

_Retrieves a DataPoint_

**response**

```javascript
Status: 200
{
  id: integer,
  label: String,
  quantity: String,
  unit: String  
}
```