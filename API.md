The API of the Petstore service was tested using Postman and corresponding request collections were created. The objective was to verify both successful (“happy path”) scenarios and error-handling (negative testing) scenarios.

A Postman collection with **public access** was created, including the following requests covering the happy path:

* **POST** request to create a resource: expecting a successful response (status code 200\)

* **GET** request to retrieve a resource: expecting status 200

* **PUT** request to update a resource: expecting status 200

* **DELETE** request to delete a resource: expecting status 204

For each of these requests, a corresponding negative test request was also created using the same URL. Examples include:

* Attempting to delete the same resource twice

* Sending an empty body in the POST request

* Other negative cases inspired by API testing checklists and test cases

Within each request, at least two Postman tests were written using snippets to validate response status codes and the content of the response body.

API key authorization was added in Postman before sending the requests.

CREATE (create pet, happy path)

Body

{

  "category": {

    "id": 123,

    "name": "Cats"

  },

  "name": "Kitty-*{{randomNum}}*",

  "photoUrls": \["https://photos.com/kitty.jpg"\],

  "tags": \[

    {

      "id": 1,

      "name": "fluffy"

    }

  \],

  "status": "available"

}

Scripts: 

pm.test("Verify status code is 200", **function** () {  
    pm.response.to.have.status(200);  
});

pm.test("Verify POST request is successful", **function** () {  
    pm.expect(pm.response.code).to.be.oneOf(\[201, 202\]);  
});

pm.test("Pet name is Kitty", **function** () {  
    **var** jsonData \= pm.response.json();  
    pm.expect(jsonData.name).to.eql("Kitty");  
});

