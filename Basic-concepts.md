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

# Entity types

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

