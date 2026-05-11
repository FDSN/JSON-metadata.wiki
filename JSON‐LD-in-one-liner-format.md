I would like to propose a variation of the last section in Philip's Strawmen based on a number of reasons related to our experience with the current services and formats in the last years.

Some of the main issues with StationXML is that we need to receive all before we can parse it and that we need a lot of memory to process that. By migrating our data to JSON we solve the problem of the excessive amount of memory needed to parse the data.
However, if we do not flatten the structure we will not be able to make it scalable. For that, proper IDs, types and references are extremely important and JSON-LD would allow us to use them in order to have a more flatten structure.

But even if we flatten the structure, we are still quite limited if all the response will be inside only one object!

A potential solution for that is to make use of the best of two different approaches:

1. JSON-LD with formal references (properly resolvable IDs)
1. Return each JSON object in one line in the same way that many applications are doing.

Some of the benefits are:

* Extremely friendly with the streaming approach: any transmission can be resumed based on the Ids received and the missing ones.
* Memory efficient: no need to load a large object when we receive it.
* Fault tolerant: a problem in the transmission affects only one (or few) records, but it can be easily recovered.
* Semantic is 100% preserved: @context, @type and @id are still present in the object.
* Compression-friendly: it compresses much better due to the repetition of the lines.

This could be a simplified example copied from Philip's [Strawmen](Strawmen#flat-use-json-ld)

```
{
  "@context": {
    "name": "https://fdsn.org"
  },
  "meta": {
    "source": "IRIS-DMC",
    "sender": "IRIS-DMC",
    "module": "IRIS WEB SERVICE: fdsnws-station | version: 1.1.52",
    "moduleUri": "https://service.iris.edu/fdsnws/station/1/query?net=CO,XD&station=GOMA,BIRD&level=station&format=xml&includecomments=true&nodata=404",
    "created": "2025-09-09T15:36:31.7855"
  }
}
{
  "@context": {
    "name": "https://schema.org"
  },
  "@type": "network",
  "@id": "FDSN:CO@1987-01-01T00:00:00.0000/3",
  "data": {
    "sourceid": "FDSN:CO",
    "restrictedStatus": "open",
    "startDate": "1987-01-01T00:00:00.0000",
    "description": "South Carolina Seismic Network (SCSN)",
    "identifier": {
      "type": "DOI",
      "id": "10.7914/SN/CO"
    },
    "stations": [
      {
        "@id": "FDSN:CO_BIRD@2010-08-25T00:00:00.0000/4"
      }
    ]
  },
  "meta": {
    "pubVersion": "3",
    "otherNS": "stuff here",
    "totalNumberStations": "19",
    "selectedNumberStations": "1"
  }
}
{
  "@context": {
    "name": "https://schema.org"
  },
  "@type": "station",
  "@id": "FDSN:CO_BIRD@2010-08-25T00:00:00.0000/4",
  "data": {
    "sourceid": "FDSN:CO_BIRD",
    "startDate": "2010-08-25T00:00:00.0000",
  },
  "meta": {
    "pubVersion": "4",
    "otherNS": "other stuff for station too"
  }
}
{
  "@context": {
    "name": "https://schema.org"
  },
  "@type": "network",
  "@id": "FDSN:XD1994@1994-01-01T00:00:00.0000/3",
  "data": {
    "sourceid": "FDSN:XD1994",
    "endDate": "1995-12-31T23:59:59.9999",
    "restrictedStatus": "open",
    "startDate": "1994-01-01T00:00:00.0000",
    "description": "Seismic investigations of the Lithospheric Structure of the Tanzanian Craton (Tanzania)",
    "identifier": {
      "type": "DOI",
      "id": "10.7914/SN/XD_1994"
    },
    "stations": [
      {
        "@id": "FDSN:XD1994_GOMA@1994-06-02T00:00:00.0000/4"
      }
    ]
  }
}
{
  "@context": {
    "name": "https://schema.org"
  },
  "@type": "station",
  "@id": "FDSN:XD1994_GOMA@1994-06-02T00:00:00.0000/4",
  "data": {
    "sourceid": "FDSN:XD1994_GOMA",
    "startDate": "1994-06-02T00:00:00.0000",
    "endDate": "1995-06-03T00:00:00.0000"
  },
}
```
