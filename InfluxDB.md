Note: This will change a bit when everything is moved locally.
## Accessing Data
To access the InfluxDB data, sign into https://cloud2.influxdata.com/signup with the thorium.throwaway@gmail.com (google account not email). Then click on buckets on the left hand side. From there you can select the needed bucket and measurement in the data explorer. For information about the format of data storage, refer to the data organization section of InfluxDB: https://docs.influxdata.com/influxdb/v2/get-started/. Queried data can also be downloaded as a csv from the data explorer.

## Python setup

Pip install the `influxdb3-python` package. Modules can be imported from this package as follows `from influxdb_client_3 import InfluxDBClient3, Point`. Please refer to [influxdb3-python wiki](https://github.com/InfluxCommunity/influxdb3-python) for source code and functionalities.

Windows computers may see a `FlightUnavailable` error when reading from the database. Refer to this [part of the readme](https://github.com/InfluxCommunity/influxdb3-python/blob/70ceac05026a143cb8af953c306111149f89c06a/README.md?plain=1#L166-L200) and this [issue](https://github.com/InfluxCommunity/influxdb3-python/issues/102) and this [community post](https://community.influxdata.com/t/python-influxdb-client-3-query-error-tutorial-code/34129/5) for a solution.

## Getting data from influx

Do not use spaces or dashes or underscores naming measurements or fields, SQL is somehow unable to accept when variable names have these characters. The syntax for getting data is 
```
table = client.query("""Select * from sensor0""", language='sql')
```
where the non-kwarg is SQL code. The `client` object here is a client initialized with a database argument as in the following. 

```
from influxdb_client_3 import InfluxDBClient3, Point
from influxdb_client_3 import flight_client_options
import certifi

token = "ColvEFceh7uCzj466WGg3A-dFerMTGgUOf_HGF08Mwmvr1mtIzpYT7qcQFbh2AVFvqfN9KyeKcE5mn4Co-6r2w=="
org = "Room Monitoring"
host = "https://us-east-1-1.aws.cloud2.influxdata.com"

fh = open(certifi.where(), "r")
cert = fh.read()
fh.close()

client = InfluxDBClient3(
   host=host,
   token=token,
   org=org,
   flight_client_options=flight_client_options(
        tls_root_certs=cert),
    database="Thermal Data"
)
```

### Writing data to influx

Writing data to influx requires specifying the database, the measurement, and the field in the form of a `Point` object. This `Point` is then uploaded to influx.

```
temperature = 20.
database="Thermal Data"
measurement_name="PT104"
field_name="tcprobe" + str(probe_idx) # probe_idx = 1, 2, 3, 4
point = (Point(measurement_name).tag("probe", probe_idx).field(field_name, temperature))
yield self.influx_client.write(database=database, record=point)
```

## Example of Writing Data
See the wm_lock_base_server in thorium -> control -> servers for an example of writing to to InfluxDB. One needs to set up the client (token excluded in image):

![image](https://github.com/user-attachments/assets/9ba14ac3-f21f-477c-b462-c58d01ad0a5a)

And can use the Point function to write data. Each point added is a timestamped row with the collected parameters. Example for the wavemeter lock:

![image](https://github.com/user-attachments/assets/c943fe13-13d2-4282-adb1-823c6413dcfd)

Examples for writing in data from a csv to Influx can be found on the community page for the library.