The Special Services API is a publicly-accessible API. This means that the user **need not be authenticated** to be able to access the API's in this module.

This is inteded to be a general-purpose utility API, to make store front development faster, easier, and more standardized.

[Okay, okay, so how do I use this?](https://api.gcore.galoretv.com/docs/services_how_to)

* [GET /services/countries](#get-servicescountries)
* [GET /services/provinces/country_id/[country_id]](#get-servicesprovincescountry_idcountry_id)
* [GET /services/cities/province_id/[province_id]](#get-servicescitiesprovince_idprovince_id)


### GET /services/countries
***Request***
```
GET /services/countries HTTP/1.1
Host: api.gcore.galoretv.com
Accept: application/json
Content-Type: application/json
```
***Response***
```
HTTP/1.1 200 OK
x-GCore-Version: 0.99
[
    {
        "country_id": 93,
        "latitude": null,
        "longitude": null,
        "name": "Afghanistan"
    },
    {
        "country_id": 0,
        "dial_code": 93,
        "iso2_code": "AF",
        "iso3_code": "AFG",
        "latitude": null,
        "lbc_ib_zone": "G",
        "lbc_ob_zone": "G",
        "lbc_transit_time": 4,
        "longitude": null,
        "name": "Afghanistan",
        "numeric_code": 4
    }
...
]
```

### GET /services/provinces/country_id/[country_id]
***URL Parameters***
* *country_id* - The associated [country code](http://countrycode.org/) of a particular country.
 
***Request***
***Response***

### GET /services/cities/province_id/[province_id]
***URL Parameters***
***Request***
***Response***

### GET /services/barangays/city_id/[city_id]
***URL Parameters***
***Request***
***Response***