# Backend-Documentation

Requirements:
- redis
- linux (tested on Debian)

Python requirements:
- Python 3.7+
- requests
- redis
- feedparser


XML-Structure for Request responses:
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Request>
   <requestName>ISS-Pos</requestName>
   <data>
        <latitude>...</latitude>
        <longitude>...</longitude>
   </data>
</Request>
```

Python Object for ISS-position from BE to FE:
```Json
{
   "requestname": "ISSpos",
   "data":{
       "timestamp":"2012-12-15 01-21-05",
       "latitude": "-17.9617",
       "longitude": "162.6117"
    }
}
```

Return Object for get ISSpos (Intervall: [startTime, endTime]) from Database
```Python
[
ISSDBKey(timeValue='2020-06-05 14-25-04', key='longitude', value=b'1234'),
ISSDBKey(timeValue='2020-06-05 14-25-04', key='latitude', value=b'1234'),
...
]
```

ISSDBKey Object
```Python
class ISSDBKey:
    timeValue: str
    key: str
    Value: str
```

Data for coordinates in DB:
```Json
"GeoJson":<Countryname>:<index>:latitude
"GeoJson":<Countryname>:<index>:longitude
```

Request body for ISSDB call:
```Json
{
    "requestname": "ISSDB",
    "params": {
             "startTime": "2020-06-09 23-15-00",
             "endTime": "2020-06-09 23-59-00"
         }
}
```

return Value for GeoJson-call for single Country:
```Json
{'countryname': 'Brazil', '0': {'latitude': b'-57.62513342958296', 'longitude': b'-30.216294854454258'}, '1': {'latitude': b'-56.29089962423908', 'longitude': b'-28.85276051200089'}, '2': {'latitude': b'-55.16228634298457', 'longitude': b'-27.881915378533463'}}
```