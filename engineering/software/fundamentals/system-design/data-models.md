[← Back to system-design](./contents.md)

# Contents

- [Data Models](#data-models)
  - [Relational Data Model](#relational-data-model)
  - [Document Model](#document-model)
    - [Reasons for NoSQL Adoption](#reasons-for-nosql-adoption)
  - [Object-Relational Mismatch](#object-relational-mismatch)
  - [Data Model Selection](#data-model-selection)
    - [Application Structure](#application-structure)
    - [Schema Flexibility](#schema-flexibility)
    - [Data Locality](#data-locality)

<br>
<br>
<br>



# Data Models

A **data model** defines how application data is represented and stored in a database.

<br/>
<br/>
<br/>

## Relational Data Model

- Organizes data as relations (tables).
- Uses unordered rows (tuples).
- Based on Edgar Codd's relational model from 1970.
- Suitable for structured data and complex relationships.

<br/>
<br/>
<br/>

## Document Model

- Stores data in documents, typically JSON, XML, or BSON.
- Supports flexible document structures.
- Represents a type of NoSQL database.
- Suitable for one-to-many, document-shaped data.
- Less suitable for deep nesting and relationships requiring frequent joins.

NoSQL also includes key-value, wide-column, and graph databases.

<br/>
<br/>

### Reasons for NoSQL Adoption

- Scalability beyond common relational limits.
- Support for very large datasets or high write throughput.
- Preference for open-source database products.
- Specialized query requirements.
- Flexible or heterogeneous schemas.

<br/>
<br/>
<br/>

## Object-Relational Mismatch

An impedance mismatch exists between application objects and relational tables, rows, and columns.

Object-relational mapping (ORM) frameworks reduce translation code but do not eliminate model differences.

Examples:

- ActiveRecord
- Hibernate

<br/>
<br/>
<br/>

## Data Model Selection

<br/>
<br/>

### Application Structure

**Document model**

- Suitable for document-shaped data containing mostly one-to-many relationships.
- Poor fit for deep nested structures or frequent direct access to nested items.

**Relational model**

- Suitable for many-to-many relationships and join-heavy queries.

<br/>
<br/>

### Schema Flexibility

**Schema-on-read**

- Structure is inferred when data is read.
- Similar to dynamic type checking.
- Supports heterogeneous documents.
- Suitable for evolving external data sources.
- Common in document databases.
- Example: Split `name` into `first_name` and `last_name`. Document databases add fields to new documents and adapt old documents while reading:

  ```javascript
  if (user && user.name && !user.first_name) {
    user.first_name = user.name.split(" ")[0];
  }
  ```

**Schema-on-write**

- Structure is declared and validated during writing.
- Similar to static type checking.
- Requires migrations when structure changes.
- Schema changes can be slow.
- Common in relational databases.
- Example: Split `name` into `first_name` and `last_name`. Relational databases require a migration, The below code is adding a new `first_name` column and populating the data from `name` column.

  ```sql
  ALTER TABLE users ADD COLUMN first_name text;

  UPDATE users SET first_name = split_part(name, ' ', 1); -- PostgreSQL
  UPDATE users SET first_name = substring_index(name, ' ', 1); -- MySQL
  ```

<br/>
<br/>

### Data Locality

Data locality improves performance when applications read most of a document together.

**Document model**

- Document storage keeps each document as one continuous encoded value.
- Document databases often load/update the entire document, even for partial reads/update and this is inefficient.

**Relational model**

- Relational storage may require multiple table lookups and disk seeks.
