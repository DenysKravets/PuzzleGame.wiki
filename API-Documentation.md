**List All Products**
----
  <_Additional information about your API call. Try to use verbs that match both request type (fetching vs modifying) and plurality (one vs multiple)._>

* **URL**

  /api/addProduct

* **Method:**
  
  `GET`
  
*  **URL Params**

   **Required:**
 
   `auth_key=[string]`

* **Data Params**

  Null

* **Success Response:**

  * **Code:** 200 <br />
    **Structure** `{
				"name": string,
				"quantity": integer,
				"price": float
			}` <br />
    **Example:** `{
				"name": "keyboard",
				"quantity": 10,
				"price": 1.4
			}`
 
* **Error Response:**

  Null
