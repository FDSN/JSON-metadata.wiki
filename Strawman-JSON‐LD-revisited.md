
I found this article helpful to understand [json-ld](https://paulfrazee.medium.com/pauls-notes-on-how-json-ld-works-965732ea559d)

Here are some more examples that may help illustrate what json-ld could look like. Json-ld is very flexible, and so we would need more structure and limitations than just saying "it is json-ld" in order to make it simple for servers and clients to get it working. But there is nothing that would prevent json-ld aware tools and or user specific codes from making more sophisticated documents. 

## Simple single object network json-ld:

```
{
  "@context": "https://fdsn.org/json/0.1",
  "@type": "network",
  "@id": "FDSN:XD1994@1994-01-01T00:00:00.0000/3",
  "sourceid": "FDSN:XD1994",
  "endDate": "1995-12-31T23:59:59.9999",
  "restrictedStatus": "open",
  "startDate": "1994-01-01T00:00:00.0000",
  "description": "Seismic investigations of the Lithospheric Structure of the Tanzanian Craton (Tanzania)",
  "identifier": {
    "type": "DOI",
    "id": "10.7914/SN/XD_1994"
  },
  "stations": "http://service.iris.edu/fdsnws/station/2/XD1994/stations"
}
```
The stations link could be there, or implied by the network, so missing means "go get it yourself". Having it is good for automated tools, but bad in that the links can go stale, or example iris.edu becomes earthscope.org and is redundant as the station object would have a network link.

## For multiple objects with internal linkages, can use @graph
```
{
  "@context": "https://fdsn.org/json/0.1",
  "@graph": [
    {
      "@type": "network",
      "@id": "FDSN:XD1994@1994-01-01T00:00:00.0000/3",
      "sourceid": "FDSN:XD1994",
      "endDate": "1995-12-31T23:59:59.9999",
      "restrictedStatus": "open",
      "startDate": "1994-01-01T00:00:00.0000",
      "description": "Seismic investigations of the Lithospheric Structure of the Tanzanian Craton (Tanzania)",
      "identifier": {
        "type": "DOI",
        "id": "10.7914/SN/XD_1994"
      }
    },{
      "@type": "station",
      "@id": "FDSN:XD1994_GOMA@1994-06-02T00:00:00.0000/4",
      "network": {
        "@type": "network",
        "@id": "FDSN:XD1994@1994-01-01T00:00:00.0000/3"
      },
      "sourceid": "FDSN:XD1994_GOMA",
      "startDate": "1994-06-02T00:00:00.0000",
      "placeholder": "much omitted",
      "endDate": "1995-06-03T00:00:00.0000"
    }
  ]
}

```

## Alternatively, there is the `@included` item, so getting a network, along with its stations could be done like this. The parent child network->station relationship is identified by the station's network field as an id.

```
{
  "@context": "https://fdsn.org/json/0.1",
  "@type": "network",
  "@id": "FDSN:XD1994@1994-01-01T00:00:00.0000/3",
  "sourceid": "FDSN:XD1994",
  "endDate": "1995-12-31T23:59:59.9999",
  "restrictedStatus": "open",
  "startDate": "1994-01-01T00:00:00.0000",
  "description": "Seismic investigations of the Lithospheric Structure of the Tanzanian Craton (Tanzania)",
  "identifier": {
     "type": "DOI",
     "id": "10.7914/SN/XD_1994"
  },
  "@included":  [
      {
      "@type": "station",
      "@id": "FDSN:XD1994_GOMA@1994-06-02T00:00:00.0000/4",
      "network": {
        "@type": "network",
        "@id": "FDSN:XD1994@1994-01-01T00:00:00.0000/3"
      },
      "sourceid": "FDSN:XD1994_GOMA",
      "startDate": "1994-06-02T00:00:00.0000",
      "placeholder": "much omitted",
      "endDate": "1995-06-03T00:00:00.0000"
    }
  ]
}
```

All of this assumes we figure out how to ID network,station, channel objects for this to work.
