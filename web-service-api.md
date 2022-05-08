this service can show data by searching to the user add and delete data about brands.

## Common Components

## Response Status Codes


### 1xx Informational

100 Continue

101 Switching Protocols

102 Processing


### 2×× Success

200 OK

201 Created

202 Accepted

203 Non-authoritative Information


### 3×× Redirection

302 Found


### 4×× Client Error

400 Bad Request

401 Unauthorized

404 Not Found


### 5×× Server Error

500 Internal Server Error

501 Not Implemented

502 Bad Gateway

503 Service Unavailable

599 Network Connect Timeout Error



## Example
all_brands
Request : GET /api/all_brands
Header : Content-type: application/json
Response : status code 200

```

[    
    {
        "brand": "APPLE", 
        "value": "611997",
        "change": "74%",
        "category": "Consumer Technology",
        "Rank_change": "0",
        "origin": "US"
    }, 
    { 
        "brand": "GOOGLE", 
        "value": "457998",
        "change": "42%",
        "category": "Media and Entertainment",
        "Rank_change": "1",
        "origin": "US"
    }, 
  
    ...
]

```