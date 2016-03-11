### Request
Performing a http request for data, etc..

#### Simple Request
    Request.get(url, successFunction);
#### Sending multiple request
This will send multiple requests and call the success function   
when all of the requests have been called and successfuly finish.

    Request.getAll({"shows": url1, "networks": url2}, successFunction);
    
    function successFunction(response) {
        this.shows = response["shows"];
        this.networks = response["networks"];
    }