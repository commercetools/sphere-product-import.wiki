Accepts a list of products in a valid [JSON Schema](https://github.com/sphereio/sphere-json-schemas/tree/master/schema). Processes them in batches (of default: 30 products).
 Assumes the following to be existing in the concerned project:
 * `Product Types` with correct names used by the products to be imported
  * All the attributes should be existing with the correct types
  * All the enums should be existing with the correct keys
 * All the `categories` with the correct external ids used by the data to be imported
 * All `tax categories` be existing with the correct names to be used by the date to be imported
  
### Configuration
 The constructor requires the following:
  * logger instance
  * sphere client (sphere-node-sdk) configuration
    * project credentials
    * user-agent
  * errorDir -> error directory path (absolute), default: `../errors`
  * errorLimit -> maximum number of errors to log, default: 30. If set to 0, logs all errors
  
#### Default configuration
  * The product sync instance is configured to blacklist `price` actions and whitelist rest of the actions. 
    * This is done to exclude all the price update actions, as for price update the [price-import](https://github.com/sphereio/sphere-product-import/wiki/Price-Importer) module is used. 
  
### Sample Inputs

#### Product Type Reference

      "productType": {
        "id": "product_type_name"
      }
  
  the `id` is resolved by productType.name
  
#### Tax Category reference

      "taxCategory": {
        "id": "tax_category_name"
      }
      
  the `id` is resolved by taxCategory.name
  
#### Product Category reference

      "categories" : [
        "id" : "category_external_id_1",
        "id" : "category_external_id_2"
      ]
      
#### Custom Reference Attribute

      {
          "name": "attribute_name",
          "value": "attribute_value_to_resolve_by",
          "type": {
            "name": "reference",
            "referenceTypeId": "resolution-endpoint"
          },
          "_custom": {
            "predicate": custom-predicate-to-use-for-resolution
          }
        }

  referenceTypeId -> suggests the endpoint or entity the reference is to be resolved into, eg: `product`
  predicate -> the custom query to be used to fetch the entity, eg: in case of product ->
    `"masterVariant(sku=\"attribute_value_to_resolve_by\") or variants(sku=\"attribute_value_to_resolve_by\")"`

#### Sample Products
 A sample JSON which the importer accepts can be found [here](https://github.com/sphereio/sphere-product-import/blob/documentation/samples/sample-products.json).
All components of Products in the JSON should be in compliance with the [Sphere API docs](http://dev.sphere.io/http-api-projects-products.html).
Please refer to the official [Sphere API docs](http://dev.sphere.io/http-api-projects-products.html) for missing samples in the JSON sample provided above.

### Processing steps
 * Fetches all the existing products by `sku` of their master variant or variants using `productProjections` end point
 * Checks if the product needs to be updated or created new
    * Prepares the product for update if it is an existing product
      * resolves all the `product categories` by `external id` to their internal ids
      * resolves `tax category` for the product by `name` to their internal ids
      * fetches and resolves any or all `custom references` in the product variant attributes according to the reference resolution given in the json block
      * if the update product does not have a `slug` specified, it is assigned the slug of existing product
    * The prepared product is then passed to the sync module to build update actions
    
    * Prepares the product for creation if it is a new product
      * resolves the `product type` by `name` to its internal id
      * resolves all the `product categories` by `external id` to their internal ids
      * resolves `tax category` for the product by `name` to their internal ids
      * fetches and resolves any or all `custom references` in the product variant attributes according to the reference resolution given in the json block
      * if the slug is missing, it is generated using the product name and timestamp
    * The prepared product is then passed to the `products.create` endpoint. 


### Error Handling
By default the importer will continue on errors.
The errors are logged in the logger till the error count reaches the `errorLimit`
The detailed errors from the `sphere-node-sdk` are written to a separate file in the `errorDir`

### Caveats
The known work-arounds. These will be resolved with the release of dependant module updates.
 * Reference resolution: if the resolution by id / name / external-id returns more than one result, then the first one from the list is used
 