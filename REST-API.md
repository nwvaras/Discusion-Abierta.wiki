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
temas: [
{
items: [
{
pk: 44,
propuesta: "",
pregunta_propuesta: "",
pregunta: "¿Cuáles son nuestras aspiraciones y expectativas comunes respecto del Frente Amplio y su programa?",
respuesta: ""
},
{
pk: 45,
propuesta: "",
pregunta_propuesta: "",
pregunta: "¿Cuáles son los problemas comunes que afectan a nuestro territorio (barrio, villa, población, comuna o ciudad?",
respuesta: ""
},
{
pk: 46,
propuesta: "",
pregunta_propuesta: "",
pregunta: "¿Cómo creemos que estos problemas podrían resolverse?",
respuesta: ""
}
],
pk: 38,
contextualizacion: "",
titulo: "INSTRUMENTO 1: PRIMER ENCUENTRO TERRITORIAL"
},
{
items: [
{
pk: 47,
propuesta: "",
pregunta_propuesta: "",
pregunta: "¿Cuáles creemos que son las 3 áreas más importantes o problemáticas a nivel nacional que debieran ser prioridad del Frente Amplio?",
respuesta: ""
}
],
pk: 39,
contextualizacion: "",
titulo: "INSTRUMENTO 2: SEGUNDO ENCUENTRO TERRITORIAL"
}
],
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
