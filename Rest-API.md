DrawML Cloud Distributed File System REST API
==========================================

<br/>
A Summary of rest api
----------------------------

| URI(default)                        | Method     | Description                |
| ----------------------------------  |:----------:| -------------------------- |
| /                                   | GET        | redirect to /help          |
| /help                               | GET        | show helpful messages      |
| /data                               | POST       | put a data file            |
| /data/:token                        | GET        | get a data file            |
| /data/:token                        | DELETE     | delete a data file         |

<br/>
A Detail of rest api
----------------------------


### /* (Common to all api)

##### HTTP Status :
400 - Bad Request : The request was invalid or cannot be served. <br/>
404 – Not found : There is no URI. <br/>
500 - Internal Server Error : An unknown error occurs while a server is running. <br/>
...

##### Description : 
A token is 512 bytes.<br/>

-----------------------------------
### /help  (GET)

##### Params : 
x

##### Return value : 
```json
{
  "api_doc": "https://github.com/DrawML/cloud_dfs/wiki/Rest-API#drawml-cloud-rest-api",
  "drawml_repo": "https://github.com/DrawML",
  "who_are_we": "Stacker"
}
```

##### HTTP Status :
200 - OK : Everything is working. <br/>

##### Description : 
x


-----------------------------------
### /data  (POST)

##### HTTP Headers :
```http
Content-Type: 'multipart/form-data'
```

##### Params : 
```
'data': <binary data> ('filename': <filename>)
```

##### Return value : 
```json
{
  "token": "token to data file"
}
```

##### HTTP Status :
201 - OK : New data file has been created. <br/>
422 - Unprocessable Entity : A server cannot create a data file. <br/>

##### Description : 
If a system storage capability can't handle the size of a data file, a server can return 422 as a http status.


-----------------------------------
### /data/:token  (GET)

##### Params : 
x

##### Return value : 
Content-Type: 'application/octet-stream'
```
Binary data
```

##### HTTP Status :
200 - OK : Everything is working. <br/>
404 - Not found : There is no data file whose token is :token. <br/>

##### Description : 
x


-----------------------------------
### /data/:token  (DELETE)

##### Params : 
x

##### Return value : 
x

##### HTTP Status :
204 - OK : A data file was successfully deleted. <br/>
404 - Not found : There is no data file whose token is :token. <br/>

##### Description : 
x