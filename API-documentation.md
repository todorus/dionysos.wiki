# DataPoints

_DataPoints are a holder for a collection of measurements. And have the following properties_
* **label, String** _an arbitrary name for the user to differentiate between several DataPoints_
* **quantity, String** _the physical quantity like "Velocity" or "Temperature"_
* **unit, String** _the unit of measurement like "m/s" or "°C"_
* **datatype, integer** _the datatype of the measurements. Currently String, integer and float are supported_

**Datatypes**
* String = 1
* integer = 2
* float = 3

### POST /longitudinal/datapoints

_Creates a datapoint with the supplied properties (all are required) and returns the created entry_

**request**

```javascript
{
  label: String,
  quantity: String,
  unit: String,
  datatype: integer  
}
```

**response**

```javascript
Status: 201
{
  id: integer,
  label: String,
  quantity: String,
  unit: String,
  datatype: integer  
}
```

### PUT /longitudinal/datapoints/:id

_Updates (only) the supplied properties on the DataPoint. All fields are optional_

**request**

```javascript
{
  label: String,
  quantity: String,
  unit: String,
  datatype: integer  
}
```
     
**response**

```javascript
Status: 200
{
  id: integer,
  label: String,
  quantity: String,
  unit: String,
  datatype: integer  
}
```

### DELETE /longitudinal/datapoints/:id

_Destroys a DataPoint and its associated Measurements_

**response**
```javascript
Status: 200
```
### GET /longitudinal/datapoints/:id

_Retrieves a DataPoint_

**response**

```javascript
Status: 200
{
  id: integer,
  label: String,
  quantity: String,
  unit: String,
  datatype: integer  
}
```

## PUT /longitudinal/datapoints/:datapoint_id/assign/:observable_id

_Assigns a DataPoint to the supplied Observable_

**response**

```javascript
Status: 200
{
  id: integer,
  label: String,
  quantity: String,
  unit: String,
  datatype: integer  
}
```

# Measurements

_Measurements are samples taken at a certain point in time_
* **value, String/integer/float** _the value of the sample_
* **time, TimeStamp** _the time at which the sample was taken, in ISO format_

### POST /longitudinal/datapoints/:datapoint_id/measurements

_Creates a measurement with the supplied properties and returns the created entry. The time is optional. If none is given the server will use the current time._

**request**

```javascript
{
  value: String/integer/float,
  time: TimeStamp
}
```

**response**

```javascript
Status: 201
{
  id: integer,
  value: String/integer/float,
  time: TimeStamp  
}
```

### PUT /longitudinal/datapoints/:datapoint_id/measurements/:measurement_id

_Updates (only) the supplied properties on the Measurement. All fields are optional_

**request**

```javascript
{
  value: String/integer/float,
  time: TimeStamp  
}
```
     
**response**

```javascript
Status: 200
{
  id: integer,
  value: String/integer/float,
  time: TimeStamp  
}
```

### DELETE /longitudinal/datapoints/:datapoint_id/measurements/:measurement_id

_Destroys a Measurement_

**response**
```javascript
Status: 200
```
### GET /longitudinal/datapoints/:datapoint_id/measurements/:measurement_id

_Retrieves a DataPoint_

**response**

```javascript
Status: 200
{
  id: integer,
  value: String/integer/float,
  time: TimeStamp 
}
```

# Observables

_Observables are used to group DataPoints. In the future they can also be used to group other items as well, such as triggers/listeners._
* **label, String** _an arbitrary name for the user to differentiate between several Observables_

### POST /longitudinal/observables

_Creates an Observable with the supplied properties (all are required) and returns the created entry_

**request**

```javascript
{
  label: String  
}
```

**response**

```javascript
Status: 201
{
  id: integer,
  label: String 
}
```

### PUT /longitudinal/observables/:id

_Updates (only) the supplied properties on the DataPoint. All fields are optional_

**request**

```javascript
{
  label: String
}
```
     
**response**

```javascript
Status: 200
{
  id: integer,
  label: String 
}
```

### DELETE /longitudinal/observables/:id

_Destroys an Observable_

**response**
```javascript
Status: 200
```

### GET /longitudinal/observables

_Retrieves all Observables_

**response**

```javascript
Status: 200
[
  {
    id: integer,
    label: String 
  },
  {
    id: integer,
    label: String 
  }
]
```
### GET /longitudinal/observables/:id

_Retrieves an Observable_

**response**

```javascript
Status: 200
{
  id: integer,
  label: String 
}
```