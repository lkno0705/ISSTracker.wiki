# Backend-Documentation

Requirements:
- redis
- linux (tested on Debian)

Python requirements:
- Python 3.7+
- requests
- redis
- feedparser
- ssl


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

Request body for GeoJson-call:
country = all returns GeoJson for every country, other wise the GeoJson for the specified country will be returned
```Json
{
    "requestname": "ISSDB",
    "params": {
             "country":"all"
         }
}
```
return Value for GeoJson-call for single Country:
```Json
{"countryname": "Brazil",
"0": {"latitude": "-57.62513342958296", "longitude": "-30.216294854454258"},
"1": {"latitude": "-56.29089962423908", "longitude": "-28.85276051200089"},
"2": {"latitude": "-55.16228634298457", "longitude": "-27.881915378533463"}}
```

return Value for GeoJson-call all countrys:
```Json
[{"countryname": "Uruguay",
    "0": {"latitude": "-57.62513342958296", "longitude": "-30.216294854454258"},
    "1": {"latitude": "-56.97602576356473", "longitude": "-30.109686374636127"},
    "2": {"latitude": "-55.97324459494093", "longitude": "-30.883075860316303"},
    "3": {"latitude": "-55.601510179249345", "longitude": "-30.853878676071393"}},
{"countryname": "Suriname",
    "0": {"latitude": "-57.14743648947688", "longitude": "5.973149929219161"},
    "1": {"latitude": "-55.9493184067898", "longitude": "5.772877915872002"},
    "2": {"latitude": "-55.841779751190415", "longitude": "5.953125311706059"},
    "3": {"latitude": "-55.033250291551774", "longitude": "6.025291449401664"}}]
```
return Value of AstrosOnISS (names are just examples):
```Json
['Chris Cassidy', 'Anatoly Ivanishin', 'Ivan Vagner', 'Doug Hurley', 'Bob Behnken']
