# AskNature 2.0 - API and AskNature Query Language

## Routes
API routes are defined as follows:

API v1:
`/api/:class?limit=x&offset=y`

API v2:
`/api/v2/:class/:masterid`

API v3:
`/api/v3/search/:query`
`/api/v3/anql`
`/api/v3/:class/:masterid`

In general, please use the most updated version of the API that will satisfy your requirements.

## REST API
The REST API is documented on the AskNature Apiary page, here.

## ANQL
AskNature Query Language, or ANQL, is a pattern by which the structure of responses from a graph database can be defined by the client. It dynamically builds a model (querybuilder) that traverses the database graph. This language is heavily inspired by Facebook's forthcoming GraphQL.

### Features
* ANQL supports one-to-many fields and many-to-many fields, with the types 'one' and 'many'.
* One-to-many fields are useful for statuses, profile photos, and checkboxes; anything that could be manipulated with a dropdown on the frontend but is represented as an entire object on the backend.
* Many-to-many fields are useful for typical strategy/product relationships, bookmarking, and anything that is most easily thought of as a multiple list on the frontend.

### Query
When performing a query, the most basic information that must be provided is a class to fetch, a masterid, and a list of fields of that class to build out. This will fetch a single record along with all of the fields and relationships specified. The type of an attribute in the fields object is either 'text' or an object that defines the class, structure, and type of a relationship to fetch.
```
{
     class: ’Strategy’,
     type: ‘one’,
     masterid: ‘a-masterid',
     fields: {
          name: ’text',
          summary: ’text’,
          products: {
               class: ‘InspiredSolution’,
               type: ‘many’,
               edge: ‘in(“InspiredBy”)’,
               fields: {
                    name: ‘text’,
                    summary: ‘text'
               }
          },
          bookmark-users: {
               class: ‘User’,
               type: ‘many’,
               edge: ‘in(“Bookmarked”)’,
               fields: {
                    name: ‘text’,
                    photo: {
                         class: ‘Picture’,
                         type: ‘one’,
                         edge: ‘out(“HasProfilePhoto”)’,
                         fields: {
                              url: ‘text'
                         }
                    }
               }
          },
          status: {
               class: ’Status’,
               type: ‘one’,
               edge: ‘out(“HasStatus”)’,
               fields: false
          }
     }
}
```
### Response
```
{
     class: ‘Strategy’,
     masterid: ‘a-masterid’,
     name: ’A Strategy record’,
     summary: ‘This is a summary field. It contains…',
     products: [
          {
               class: ‘InspiredSolution’,
               masterid: ‘product-1’,
               name: ‘Product 1’,
               summary: ‘Summary for Product 1’
          },
          {
               class: ‘InspiredSolution’,
               masterid: ‘product-2’,
               name: ‘Product 2’,
               summary: ‘Summary for Product 2'
          }
     ],
     bookmark-users: [
          {
               class: ‘User’,
               masterid: ‘shalstvedt’,
               name: ‘Scott Halstvedt’,
               photo: {class: ‘Picture’, masterid: ’scott-profile’, url: ‘http://www.google.com/scott_photo.jpg'}
          }
     ]
     status: ‘active'
}
```