
# DataPoints

DataPoints are a holder for a collection of measurements. And have the following properties
* label, String
* quantity, String
* unit, String

The label is an arbitrary name for the user to differentiate between several DataPoints.
The quantity represents the physical quantity like "Velocity" or "Temperature"
The unit represents the unit of measurement like "m/s" or "°C"

**POST /longitudinal/datapoints**
_Creates a datapoint according with the supplied properties_

**PUT /longitudinal/datapoint/:id**
_Updates (only) the supplied properties on the DataPoint_

**DELETE /longitudinal/datapoint/:id**
_Destroys a DataPoint and its associated Measurements_

**GET /longitudinal/datapoint/:id**
_Retrieves a DataPoint_