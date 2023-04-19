# Workspaces (companies)

From the API perspective, everything is separated according to a workspace identifier field `companyId`. Workspaces allow customer to isolate their data into a logical space. Workspaces might be used to represent an entire company or different branches of the same company.
Everything inside a workspace (entities, members, files, etc) will be completely separated from other workspaces.

```JSON
{
  "id": "ed58fbaf-8ad8-4ea9-be61-00768ec33a67",
  "label": "Bulbthings",
  "accountId": "b59f3a5a-257e-44d6-a7f2-1e54a12c104a",
  "createdAt": "2019-11-20T20:11:07.451Z",
  "updatedAt": "2023-04-04T14:35:37.497Z",
  "catalogId": "5254acb6-82b5-49fe-8d0a-cb23899b8257",
  "avatarFileId": "379b86b7-02ac-412b-964f-fff262839b97",
  "meta": {},
  "locale": "en-GB"
}
```

# Entities

At the core of Bulbthings' data model is the concept of `entities`. Entities are abstract objects that can represent anything, physical or not. For example, assets, people, costs or contracts are all entities. A basic entity object looks like this:

```JSON
{
  "id": "2de1d7fa-9a26-467d-ad06-b5717c5cd7e2",
  "companyId": "c7853ef0-c4f3-4a3a-a00a-d4f24a7938c5",
  "entityTypeId": "asset",
  "attributes": {
    "make": "Test",
    "assetStatus": "Active",
    "purchasePrice": {
      "EUR": 673.26,
      "GBP": 568.06716456
    }
  },
  ...
}
```

## Entity types

Every entity must belong to a category. In Bulbthings, these categories are called `entity types`. Entity types are like any other API resources and can be created/updated/deleted dynamically.

```JSON
{
  "id": "fuelCar",
  "companyId": null,
  "parentId": "fuelVehicle",
  "path": ["asset", "vehicle", "fuelVehicle", "fuelCar"],
  "label": "Light passenger car",
  "description": "Generic fuel light passenger car",
  "meta": {}
}
```

### Public entity types

To simplify the user and developer experience, some basic entity types are already present in the database and are public and shared by all the workspaces. These core entity types include `asset`, `user`, `contract` and more. Public entity types have a null `companyId` field.

# Attributes

A very important property of entities is the `attributes` property. It is an object than can hold multiple fields and values for a given entity. For example:

```JSON
{
    "make": "Test",
    "assetStatus": "Active",
    "purchasePrice": {
      "EUR": 673.26,
      "GBP": 568.06716456
    }
}
```

Every key of that object is a property type. In Bulbthings, these are called `attribute types`.

## Attribute types

Attribute types are the fields that can be added to entities in order to describe them. Like all the other resources, they can be created, modified and deleted dynamically through the API, for example:

```JSON
{
  "companyId": "dcf748f4-84c2-42b8-8168-aa247e6aa103",
  "schema": {
    "type": "number",
    "title": "Custom length property",
    "display": {
      "icon": { "fontAwesome": "ruler" },
      "numberFormat": {
        "maximumFractionDigits": 3,
        "minimumFractionDigits": 2
      }
    }
  },
  "unitId": "cm"
}
```

### Schema

The `schema` property of an attribute type is a object containing a [JSON Schema](https://json-schema.org/understanding-json-schema/). JSON schemas allow Bulbthings to describe and validate the values that are accepted for an attribute type. For example, inserting the value `"Test"` will fail for the above property because it doesn't match the `"type": "number"` condition of the schema.

## Measurements

TODO

# Associations

In our data model, entities are often linked together. For example, you might want to link an `asset` entity to a `user` entity to indicate that a person is currently using the asset. Also, you might want to link the asset to an `organisation` entity to record the fact that it is assigned to a physical location.

`Association` are these links between entities. They are *directional* links between a `source` entity and a `target` entity:

```JSON
{
  "id": "46a5f870-3a4c-4071-a6d1-d9bff54b68a1",
  "companyId": "abe3017e-6c0e-466d-99c9-9c58d4d0d90c",
  "associationTypeId": "assetsAssignedToUsers",
  "sourceEntityId": "b5e0e178-97f9-45e3-a222-624b81dbb63e",
  "targetEntityId": "0e24c7f7-db08-4cb5-a900-67d44134d94f",
  "period": {
    "from": "2022-09-08T14:26:04.017Z",
    "to": "2022-09-19T13:40:59.267Z",
    "bounds": "[)"
  },
  "ratio": "1",
  "accountId": "b880ee86-17c3-4a07-9ff9-a51e8aadeca6",
  "quantity": 3,
  "createdAt": "2022-09-08T14:26:04.503Z",
  "updatedAt": "2022-09-19T14:08:15.347Z"
}
```

## Association types

Just like entity types, association types are objects that describe the possible types of associations, mainly what kind of `source` entity type can be linked to a given `target` entity type:

```JSON
{
  "id": "assetsAssignedToUsers",
  "companyId": null,
  "sourceEntityTypeId": "asset",
  "targetEntityTypeId": "user",
  "sourceIsShared": true,
  "targetIsShared": true,
  "meta": {
    "category": "Assignment",
    "hasPeriod": true,
    "hasQuantity": true,
    "displayInList": true,
    "displayInCalendar": true,
    "sourceActionLabel": "Assign to person",
    "targetActionLabel": "Assign an asset",
    "isImportantForSource": true,
    "isImportantForTarget": true
  }
}
```


