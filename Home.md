# What is GCore?
GCore is a cloud-based retail platform developed by Galore Labs. The goal is to provide a retail back-end platform where any technology, be it a store front, an inventory system, analytic system, payment gateway, or whatnot can connect and integrate with by following simple specifications.

# Technological Overview
The GCORE API is a _sessionless RESTful API_ that acccepts _JSON-encoded string input_, and outputs a _JSON-encoded string_.

# How to Get Started Immediately
First and foremost, you must obtain either one of the following through your friendly neighborhood GCore administrators:
* username & password combination
* API Key & API secret combination

To login via the GCORE API, issue the HTTP message below from any HTTP 1.1-compliant client available.
If you are developing using Google Chrome and you are not very familiar interfacing with a RESTful API, the [Postman Rest Client](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm?hl=en) application is a good tool to play around and experiment with.

```
POST /session HTTP/1.1
Host: api.gcore.galoretv.com
{"username":"supplier@galoretv.com", "password":"supplier"}
```

The GCORE API will then respond with the following HTTP response:

```
HTTP/1.1 200 OK
x-GCore-Version: 0.99
{
    "message": "Log-in successful",
    "model": {
        "user": {
            "_id": {
                "$oid": "53b38af3b51fa98276550281"
            },
            "avatar_url": "http://m.c.lnkd.licdn.com/mpr/pub/image-xqmDSoicVGPdA7hAY_Wl7-iAAuGWDXSS9IglouycyPQTeunsxqmloauY5P8hD4Ke_Gf/ardee-aram.jpg",
            "created_at": "0000-00-00 00:00:00",
            "display_name": "Supplier",
            "email": "supplier@galoretv.com",
            "last_reset_date": "2013-11-10 02:36:13",
            "secret_token": "e1a3984988722844ea9f2881fa5186eecec02d57",
            "id": "53b38af3b51fa98276550281"
        }
    }
}
```

See the Authentication Protocol section for more information on loggin in and subsequent authentication.
To modifiy the status of a product, issue the following HTTP message. The example below sets the status of the product to 0, which disables the product.
See the Authentication Protocol section on what to place in the Authorization header.

```
PUT /product/4 HTTP/1.1
Host: api.gcore.galoretv.com
Authorization: 528ea86a1d9178075b4f02af:50a1b361defa50533acc33f8f129458c4178c5da
{"status": 0}
```