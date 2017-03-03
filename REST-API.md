**Obtener acta base**
----
  Obtiene la estructura del acta

* **URL**

  /actas/base/:id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
origenes: [
{
pk: 47,
nombre: "Santiago Centro"
}
],
participante_organizador: { },
memoria: "",
participantes: [
{ },
{ },
{ },
{ },
{ },
{ },
{ }
],
min_participantes: 7,
lugares: [
{
pk: 23,
nombre: "Ñuñoa"
},
{
pk: 24,
nombre: "Santiago"
}
],
updated_at: "2017-03-03T21:32:18Z",
temas: [ ],
tipos: [
{
pk: 19,
nombre: "Transversal"
},
{
pk: 20,
nombre: "Tematico"
}
],
max_participantes: 40,
pk: 22,
ocupaciones: [ ],
organizador: "Frente Amplio"
}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Error." }`
