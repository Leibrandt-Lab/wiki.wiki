Note: This will change a bit when everything is moved locally.
## Accessing Data
To access the InlfuxDB data, sign into https://cloud2.influxdata.com/signup with the thorium.throwaway@gmail.com (google account not email). Then click on buckets on the left hand side. From there you can select the needed bucket and measurement in the data explorer. For information about the format of data storage, refer to the data organization section of InfluxDB: https://docs.influxdata.com/influxdb/v2/get-started/. Queried data can also be downloaded as a csv from the data explorer.

## Writing Data
See the wm_lock_base_server in thorium -> control -> servers for an example of writing to to InfluxDB. The easiest way to write is using the [influx client 3 library](https://github.com/InfluxCommunity/influxdb3-python). One needs to set up the client (token excluded in image):

![image](https://github.com/user-attachments/assets/9ba14ac3-f21f-477c-b462-c58d01ad0a5a)

And can use the Point function to write data. Each point added is a timestamped row with the collected parameters. Example for the wavemeter lock:

![image](https://github.com/user-attachments/assets/c943fe13-13d2-4282-adb1-823c6413dcfd)

Examples for writing in data from a csv to Influx can be found on the community page for the library.


