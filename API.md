## 1. Collect Real-time Data from Sensors:
### Endpoint:
POST /api/sensors/data
### Description:
This endpoint is responsible for receiving real-time data from sensors installed in farms. The data collected includes parameters such as soil moisture, temperature, humidity, and light intensity.

### Request Body:
![image](https://github.com/Rani0311/Krushival/assets/32291559/70e33832-1588-474c-a43a-e0bb3c23ac58)
* sensorId: Identifier of the sensor sending the data.
* parameter: Type of parameter being measured (e.g., soil moisture, temperature).
* value: Value of the parameter measured by the sensor.
* timestamp: Timestamp indicating when the data was recorded.
### Response:
* 200 OK: Data successfully received.
* 400 Bad Request: Invalid request body format or missing required fields.
## 2. Monitor Parameters and Display on Dashboard:
### Endpoint:
GET /api/dashboard
### Description:
This endpoint retrieves real-time sensor data for display on the dashboard. It allows farmers to monitor parameters such as soil moisture, temperature, humidity, and light intensity in their fields.

### Response:
![image](https://github.com/Rani0311/Krushival/assets/32291559/fd2679a1-052c-400b-96e4-9e2a12d7790b)
* soil_moisture: Current soil moisture level.
* temperature: Current temperature.
* humidity: Current humidity.
* light_intensity: Current light intensity.
* timestamp: Timestamp indicating when the data was retrieved.
## Notes:
* The dashboard UI can periodically poll this endpoint to update the displayed data in real-time.
* The data returned is a snapshot of the most recent sensor readings.