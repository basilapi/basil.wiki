BASIL follows the REST approach.
Here is an description of the commands you can perform (examples are taken from http://basil.kmi.open.ac.uk).

## LIST ## 
```
curl http://basil.kmi.open.ac.uk/basil
```
Output:
```
[{"id":"1ievifouaafs6","modified":1480611898000,"name":"List of publications by the CORE team from ORO","createdBy":"mcancellieri","location":"http://basil.kmi.open.ac.uk/basil/1ievifouaafs6"},{"id":"sksbahd9ynoh","modified":1480607179000,"name":"List of publications by Enrico and Matteo from ORO","createdBy":"enridaga","location":"http://basil.kmi.open.ac.uk/basil/sksbahd9ynoh"}, ...]
```

## CREATE USER ##
Prepare a user specification as json file, as follows
```
{"username":"penelope","password":"mypassword","password2":"mypassword","email":"example@example.org"}
``` 
and call make the call to the related endpoint:
```
curl -v -X POST http://basil.kmi.open.ac.uk/basil/users -d @user.json --header "Content-Type: application/json" 
```
APIs created by the user can be accessed by:
```
curl http://basil.kmi.open.ac.uk/basil/users/<username>/apis
```
## CREATE API ##
Prepare a API specification as SPARQL query, as follows:
```
$ echo "PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
> PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
> PREFIX dct: <http://purl.org/dc/terms/>
> 
> select distinct ?Concept ?Type where {
> {?_entity_iri dct:subject* ?Concept . bind ("C" as ?Type) }
> UNION 
> {?_entity_iri rdf:type* ?Concept . bind ("T" as ?Type) }
> }">query.sparql
```
This query is supposed to be executed towards the DBPedia SPARQL endpoint.
Create and API in the following way:
```
curl -v -X PUT "http://basil.kmi.open.ac.uk/basil?endpoint=http://dbpedia.org/sparql" -T query.sparql -u penelope:mypassword 
```

## API: Use and management ##
All endpoints are listed in a set of X-Basil-* headers, listed on top of any response.
The root of the api endpoint is by default redirected to the **/spec** endpoint:
```
$ curl -v http://basil.kmi.open.ac.uk/basil/qhq3k9v61eu9
*   Trying 137.108.64.64...
* TCP_NODELAY set
* Connected to basil.kmi.open.ac.uk (137.108.64.64) port 80 (#0)
> GET /basil/qhq3k9v61eu9 HTTP/1.1
> Host: basil.kmi.open.ac.uk
> User-Agent: curl/7.52.1
> Accept: */*
> 
< HTTP/1.1 303 See Other
< Date: Fri, 24 Mar 2017 10:22:11 GMT
< Server: Jetty(9.3.z-SNAPSHOT)
< X-Basil-Api: http://basil.kmi.open.ac.uk/basil/qhq3k9v61eu9/api
< X-Basil-Spec: http://basil.kmi.open.ac.uk/basil/qhq3k9v61eu9/spec
< X-Basil-View: http://basil.kmi.open.ac.uk/basil/qhq3k9v61eu9/view
< X-Basil-Docs: http://basil.kmi.open.ac.uk/basil/qhq3k9v61eu9/docs
< X-Basil-Swagger: http://basil.kmi.open.ac.uk/basil/qhq3k9v61eu9/api-docs
< X-Basil-Creator: enridaga
< Location: http://basil.kmi.open.ac.uk/basil/qhq3k9v61eu9/spec
< Content-Length: 0
< Content-Type: text/plain
< Connection: close
< 
* Curl_http_done: called premature == 0
* Closing connection 0

```
Each one of the endpoints can be used to access/create/modify API features using HTTP methods: PUT (create), POST (replace), GET (read), DELETE (remove) in a classic REST-style way.

### /api
GET: Used to access the API.

### /spec

### /view

### /docs

### /api-docs
