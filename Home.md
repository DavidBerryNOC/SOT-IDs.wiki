###  Using the JCOMMOPS API to match call-signs with SOT / WIGOS ID

The JCOMMOPS API is documentated at:

[https://www.jcommops.org/api/preview/](https://www.jcommops.org/api/preview/)

Using this API the JCOMMOPS metadata database can be queried for opeational records with a matching callsign. For example records for the RRS James Clark Ross (call-sign ZDLP) can be found using the following call:

[http://www.jcommops.org/api/preview/platforms.csv?gtsid=ZDLP&status=operational](http://www.jcommops.org/api/preview/platforms.csv?gtsid=ZDLP&status=operational)

At the time of writing this returns one record in semi-colon delimited format (JSON and XML are also available):
```
id;ref;wigos_ref;requested_gtsid
1013001;JQYAWRU;0-22000-0-JQYAWRU;ZDLP
```

with the SOT ID (JQYAWRU) given by the 'ref' field  and the WIGOS ID (0-22000-0-JQYAWRU) by the wigos_ref. If both inactive and operational records are required, for example for historical data, the status filter needs to be omitted, i.e.

[http://www.jcommops.org/api/preview/platforms.csv?gtsid=ZDLP](http://www.jcommops.org/api/preview/platforms.csv?gtsid=ZDLP)

At the time of writing (June 2020) this returns two results:

```
id;ref;wigos_ref;requested_gtsid
1013001;JQYAWRU;0-22000-0-JQYAWRU;ZDLP
1118729;4XGRT3B;0-22000-0-4XGRT3B;ZDLP
```


