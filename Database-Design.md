As mentioned on the main page of the project, this project will initially only support PostgreSQL due to its JSONB data type for storing resources. Effort will be made in the future to update the project to support additional database types.

`resource`
* id (VARCHAR)
* resource_type (VARCHAR)
* version (INTEGER)
* last_updated (TIMESTAMP)
* sp_number_present (BOOLEAN)
* sp_date_present (BOOLEAN)
* sp_string_present (BOOLEAN)
* sp_token_present (BOOLEAN)
* sp_reference_present (BOOLEAN)
* sp_quantity_present (BOOLEAN)
* sp_uri_present (BOOLEAN)
* resource (JSONB)

`resource_history`
* id (VARCHAR)
* version (INTEGER)
* last_updated (TIMESTAMP)
* resource (JSONB)

`sp_number`
* resource_type (VARCHAR)
* resource_id (VARCHAR) (FK to resource.id)
* sp_name (VARCHAR)
* sp_value (NUMERIC)
* sp_deleted (BOOLEAN)

`sp_date`
* resource_type (VARCHAR)
* resource_id (VARCHAR) (FK to resource.id)
* sp_name (VARCHAR)
* sp_value (TIMESTAMP)
* sp_deleted (BOOLEAN)

`sp_string`
* resource_type (VARCHAR)
* resource_id (VARCHAR) (FK to resource.id)
* sp_name (VARCHAR)
* sp_value (VARCHAR)
* sp_deleted (BOOLEAN)

`sp_token`
* resource_type (VARCHAR)
* resource_id (VARCHAR) (FK to resource.id)
* sp_name (VARCHAR)
* sp_value_uri (VARCHAR)
* sp_value_code (VARCHAR)
* sp_deleted (BOOLEAN)

`sp_reference`
* resource_type (VARCHAR)
* resource_id (VARCHAR) (FK to resource.id)
* sp_name (VARCHAR)
* sp_value_resource_type (VARCHAR)
* sp_value_resource_id (VARCHAR)
* sp_deleted (BOOLEAN)

`sp_composite`
* I don't think this would be needed, since it would be a resource-by-resource handling and not stored data

`sp_quantity`
* resource_type (VARCHAR)
* resource_id (VARCHAR) (FK to resource.id)
* sp_name (VARCHAR)
* sp_value_number
* sp_value_unit_system (VARCHAR)
* sp_value_unit_code (VARCHAR)
* sp_deleted (BOOLEAN)

`sp_uri`
* resource_type (VARCHAR)
* resource_id (FK to resource.id)
* sp_name (VARCHAR)
* sp_value (VARCHAR)
* sp_deleted (BOOLEAN)

`sp_special`
* tbd, need to look at the following to determine what would be needed to store them
    * [_filter](https://www.hl7.org/fhir/search_filter.html) (all resources)
    * section-text on [Composition](https://www.hl7.org/fhir/composition.html#search)
    * contains on [Location](https://www.hl7.org/fhir/location.html#search)
    * near on [Location](https://www.hl7.org/fhir/location.html#search)
