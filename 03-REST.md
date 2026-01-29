#### HTTP Response - Status Codes
* 100 - 199 - Informational
* 200 - 299 - Successful
* 300 - 399 - Redirection
* 400 - 499 - Client Error
    * 401 - Authentication Required
    * 404 - File not Found
* 500 - 599 - Server Error
    * 500 - Internal Server Error

#### - MIME (Multipurpose Internet Mail-Extention) Content Type
* text/html, text/plain
* application/json, application/xml ...

#### REST Methods
* **Idempotent Methods** - where multiple identical requests have the same intended effect on the server's resource state as a single request.
    * ***GET***    - Retrieves data from a resource
    * ***HEAD***   - Similar to GET, it retrieves only the header information.
    * ***OPTION*** - Retrieves communication options for a target resource.
    * ***TRACE***  - Performs a message loop-back test along the path to the target resource.
    * ***PUT***    - Update a resource or create a resource at a specific URI. If you send the same PUT request multiple times, the first request will update the resource, and subsequent requests will simply overwrite the resource with the same data, resulting in no further change to the final state.
    * ***DELETE*** - Removes a resource identified by a URI. After the first successful DELETE request removes the resource, all subsequent identical DELETE requests will result in the same server state (the resource is gone), even if they return a different status code (e.g., 404 Not Found after the first 204 No Content response).

* **Non-Idempotent Methods**
    * ***POST***  - Used to create a new resource. Repeated POST requests will often create multiple new, distinct resources.
    * ***PATCH*** - Used to apply partial modifications to a resource. 