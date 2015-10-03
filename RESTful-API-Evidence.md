**Evidence**
----
  The evidence API provides the ability to create, read, and delete all root evidence and sub evidence.

* **URL**

  /efetch/evidence/:name

 /efetch/evidence/:name/:subname/:subname...

* **Method:**

  `GET`

  `POST` - unique name, offset [default = 0], path or evidence item, driver

  `DELETE`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:** `{ [TODO] }`
 
* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  [TODO]

* **Notes:**

  [TODO]