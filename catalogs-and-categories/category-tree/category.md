---
seo:
  title: Category Service Tutorials
  description: category, categories
icon: graduation-cap
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
---

# Category Tutorials

## How to create a category

{% hint style="warning" %}
Category names and descriptions are localized. When creating a new category, you can specify the category name and descriptions in multiple languages.

Looking for more info on localization? Check out [Standard practices](../../standard-practices/translations.md).
{% endhint %}

**Root categories vs. subcategories**

A root category is a top-level category that has no parent. It is the starting point of a category tree, and only root categories can be assigned to a catalog. A subcategory is a category that has a parent, which can be a root category or another subcategory.

If you want to create a root category, choose one from the following:

* Omit the `parentId` element.
* Set the `parentId` element to `null`, without quotation marks.
* Set the `parentId` element to `"root"`.

If you want to create a subcategory, set `parentId` to the ID of its parent category.

To create a new category, you need to send a request to the [Creating a new category](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#post-category-tenant-categories) endpoint.

{% hint style="danger" %}
The `localizedSlug` field must not contain any diacritics.
{% endhint %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../catalogs-and-categories/category-tree/api-reference/" %}
[api-reference](../../catalogs-and-categories/category-tree/api-reference/)
{% endcontent-ref %}

The following example creates a subcategory. Replace `{{parentCategoryId}}` with the ID of an existing category. To create a root category instead, remove the `parentId` field.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/category/{{tenant}}/categories' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "parentId": "{{parentCategoryId}}",
    "localizedName": {
      "en": "Floor Care",
      "de": "Bodenpflege"
    },
    "localizedDescription": {
      "en": "Floor Care",
      "de": "Bodenpflege"
    },
    "localizedSlug": {
      "en": "Floor-Care",
      "de": "Bodenpflege"
    },
    "ecn": [
      "AX6784",
      "123078",
      "SJUIOKM"
    ],
    "validity": {
      "from": "2022-01-05T12:44:51.871Z",
      "to": "2022-12-05T23:59:59.000Z"
    },
    "position": 5,
    "published": true,
    "mixins": {}
  }'
```

## How to assign a product to a category

You can assign resources, such as products, to particular categories.

### Before you start

Make sure you have already finished the following tutorials:

* [How to create a category](category.md#how-to-create-a-category)
* [How to add your first product](../../products-labels-and-brands/product-service/product.md#how-to-add-your-first-product)

### Assign a product to a category

To assign a product to a category, you need to send a request to the [Assigning a resource to a category](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-assignment-resources#post-category-tenant-categories-categoryid-assignments) endpoint and do the following:

* Set the `ref.type` field to `"PRODUCT"`.
* Provide the product ID in the `ref.id` field.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../catalogs-and-categories/category-tree/api-reference/" %}
[api-reference](../../catalogs-and-categories/category-tree/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/category/{{tenant}}/categories/{{categoryId}}/assignments' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "ref": {
      "id": "1639265",
      "type": "PRODUCT"
    }
  }'
```

### Retrieve the category assignments

To check whether the resource was properly assigned to the category, you can send a request to the [Retrieving resources assigned to a category](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-assignment-resources#get-category-tenant-categories-categoryid-assignments) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../catalogs-and-categories/category-tree/api-reference/" %}
[api-reference](../../catalogs-and-categories/category-tree/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --url 'https://api.emporix.io/category/{{tenant}}/categories/{{categoryId}}/assignments' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: */*'
```

## How to create, update, and delete categories in bulk

You can create categories, partially update categories, or delete a category’s assignments by reference id in batches of up to 200. For a valid request, the call returns `207` with one result for each item. An empty array returns `207` with an empty result list.

{% hint style="warning" %}
The `category.category_manage` scope is required. The `category.category_publish` scope is only required when you publish categories. The `category.category_unpublish` scope is only required when you unpublish categories on a bulk patch.
{% endhint %}

### Create categories in bulk

Send a request to the [Creating categories in bulk](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#post-category-tenant-categories-bulk) endpoint. A supplied `id` is kept. When `id` is omitted, the service generates one.

{% include "../../.gitbook/includes/example-hint-text.md" %}

```bash
curl -i -X POST \
  'https://api.emporix.io/category/{{tenant}}/categories/bulk?publish=true' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '[
  {
    "id": "beverages",
    "localizedName": {
      "en": "Beverages",
      "de": "Getränke"
    },
    "published": true
  },
  {
    "localizedName": {
      "en": "Snacks",
      "de": "Snacks"
    },
    "published": true
  }
]'
```

### Partially update categories in bulk

Send a request to the [Partially updating categories in bulk](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#patch-category-tenant-categories-bulk) endpoint. Each item needs an `id` and `metadata.version`. Omitted fields remain unchanged. A category that does not exist is not created.

```bash
curl -i -X PATCH \
  'https://api.emporix.io/category/{{tenant}}/categories/bulk' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '[
  {
    "id": "beverages",
    "localizedName": {
      "en": "Beverages and drinks"
    },
    "metadata": {
      "version": 1
    }
  },
  {
    "id": "snacks",
    "localizedName": {
      "en": "Snacks and nuts"
    },
    "metadata": {
      "version": 3
    }
  }
]'
```

### Delete category assignments by reference in bulk

Send a JSON array of reference ids to the [Deleting category assignments by reference in bulk](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-assignment-resources#delete-category-tenant-categories-categoryid-assignments-references-bulk) endpoint. Only assignments on that category are deleted. The same reference on another category stays in place.

```bash
curl -i -X DELETE \
  'https://api.emporix.io/category/{{tenant}}/categories/{{categoryId}}/assignments/references/bulk' \
  -H 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  -H 'Content-Type: application/json' \
  -d '[
  "1639265",
  "1639266"
]'
```

## How to delete resource assignments

You can delete all resources assigned to a particular category, or just one specific assignment.

{% hint style="warning" %}
As a result of this procedure, only category assignments are deleted; the categories and resources themselves remain in the database.
{% endhint %}

#### Option one: Delete all product assignments

To delete all assignments for a specific category, you need to send a request to the [Deleting all category assignments](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-assignment-resources#delete-category-tenant-categories-categoryid-assignments) endpoint and set the `assignmentType` query parameter to `PRODUCT`.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../catalogs-and-categories/category-tree/api-reference/" %}
[api-reference](../../catalogs-and-categories/category-tree/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request DELETE \
  --url 'https://api.emporix.io/category/{{tenant}}/categories/{{categoryId}}/assignments' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: */*'
```

### Option two: Delete a specific product assignment

To delete only a specific assignment, you need to send a request to the [Deleting a category assignment by reference ID](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-assignment-resources#delete-category-tenant-categories-categoryid-assignments-assignmentid) and enter the ID of the resource in the `referenceId` path parameter.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../catalogs-and-categories/category-tree/api-reference/" %}
[api-reference](../../catalogs-and-categories/category-tree/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request DELETE \
  --url 'https://api.emporix.io/category/{{tenant}}/categories/{{categoryId}}/assignments/{{assignmentId}}' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: */*'
```

## How to publish/unpublish a category

To publish or unpublish a category, you need to send a request to the [Upserting a category](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#put-category-tenant-categories-categoryid) endpoint and set the `published` property to `true` or `false`.

Category tree [Retrieving the category trees](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-tree-resources#get-category-tenant-category-trees)  and [Retrieving a specific category tree](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-tree-resources#get-category-tenant-category-trees-categoryid) endpoints exclude trees in which the root category has `published=false`, when only published categories are requested (`showUnpublished=false`).

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../catalogs-and-categories/category-tree/api-reference/" %}
[api-reference](../../catalogs-and-categories/category-tree/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/category/{{tenant}}/categories/{{categoryId}}' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "localizedName": {
      "en": "Floor Care Liquids"
    },
    "localizedSlug": {
      "en": "Floor-Care-Liquids"
    },
    "position": 3,
    "published": true,
    "metadata": {
      "version": 1
    }
  }'
```

### How to build and manage category trees

Category trees are built every time you create or update a category. The `parentId` is the identifier of the parent category. Depending on your needs, you can manage the order of categories in a category tree by modifying the `parentId` and `position` elements of a particular category.

#### Retrieving category trees

**Option one: Retrieve a specific category tree**

{% hint style="danger" %}
It is only possible to retrieve a category tree for a root category. It is not possible to get it for a category that lies lower in a hierarchy.
{% endhint %}

To retrieve a specific category tree, you need to send a request to the [Retrieving a specific category tree](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-tree-resources#get-category-tenant-category-trees-categoryid) endpoint and provide the category ID in the `categoryId` path parameter.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../catalogs-and-categories/category-tree/api-reference/" %}
[api-reference](../../catalogs-and-categories/category-tree/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --url 'https://api.emporix.io/category/{{tenant}}/category-trees/{{categoryId}}' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: */*'
```

**Option two: Retrieve all category trees belonging to the tenant**

To retrieve all category trees, you need to send a request to the [Retrieving the category trees](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-tree-resources#get-category-tenant-category-trees) endpoint.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../catalogs-and-categories/category-tree/api-reference/" %}
[api-reference](../../catalogs-and-categories/category-tree/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --url 'https://api.emporix.io/category/{{tenant}}/category-trees' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: */*'
```

**Option three: Retrieve a list of subcategories of a category**

To retrieve a list of subcategories for a specific category, you need to send a request to the [Retrieving subcategories for a category](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#get-category-tenant-categories-categoryid-subcategories) endpoint.

{% hint style="warning" %}
You can limit the depth of retrieved subcategories with the `depth` parameter.

* If set to `1`, only direct children of the specified category are retrieved.
* If not specified, all descendants of the specified category are retrieved.
{% endhint %}

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../catalogs-and-categories/category-tree/api-reference/" %}
[api-reference](../../catalogs-and-categories/category-tree/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --url 'https://api.emporix.io/category/{{tenant}}/categories/{{categoryId}}/subcategories' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Accept: */*'
```

**Moving a category**

You can move a category by modifying its `parentId` value.

{% hint style="warning" %}
When you move a category, all its subcategories and assigned references move along with it.
{% endhint %}

To move a category to be a child of another category, you need to send a request to the [Upserting a category](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#put-category-tenant-categories-categoryid) endpoint and provide the desired parent category ID in the `parentId` field.

{% include "../../.gitbook/includes/example-hint-text.md" %}

{% content-ref url="../../catalogs-and-categories/category-tree/api-reference/" %}
[api-reference](../../catalogs-and-categories/category-tree/api-reference/)
{% endcontent-ref %}

```bash
curl -L \
  --request PATCH \
  --url 'https://api.emporix.io/category/{{tenant}}/categories/{{categoryId}}' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "localizedName": {
      "en": "Floor Care Liquids"
    },
    "localizedSlug": {
      "en": "Floor-Care-Liquids"
    },
    "position": 3,
    "published": true,
    "metadata": {
      "version": 1
    }
  }'
```

## Classification

Classification categories allow you to organize products with consistent attributes across your catalog. By defining reusable attribute schemas that are automatically inherited by products assigned to those categories, you can ensure data quality and consistency while reducing manual work.

### Creating a classification category

To create a classification category, send a request to the [Creating a new category](https://developer.emporix.io/api-documentation/api-guides/catalogs-and-categories/category-tree/api-reference/category-resources#post-category-tenant-categories) endpoint with the `type` field set to `"CLASSIFICATION"` and define `ownClassificationMixins`.

```bash
curl -L \
  --request POST \
  --url 'https://api.emporix.io/category/{{tenant}}/categories' \
  --header 'Authorization: Bearer {{OAUTH2_ACCESS_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data '{
    "type": "CLASSIFICATION",
    "parentId": "root",
    "localizedName": {
      "en": "Power Tools"
    },
    "localizedDescription": {
      "en": "Professional power tools"
    },
    "localizedSlug": {
      "en": "power-tools"
    },
    "position": 5,
    "published": true,
    "ownClassificationMixins": [
      {
        "name": "toolsClassification",
        "schemaUrl": "https://res.cloudinary.com/saas-ag/raw/upload/emporix-docs/toolsClassification_v1.json",
        "required": false
      }
    ],
    "mixins": {}
  }'
```

### Response with inherited mixins

When retrieving a classification category that has parent classification categories, the `classificationMixins` field contains the combined list:

```json
{
  "id": "0720b75e-ee1c-4d76-9f53-eb3af3927e13",
  "type": "CLASSIFICATION",
  "parentId": "7d2b0d76-3628-46b3-ac92-34c903f5c3cb",
  "localizedName": {
    "en": "Corded Power Tools"
  },
  "position": 0,
  "published": true,
  "ownClassificationMixins": [
    {
      "name": "cordedToolsClassification",
      "schemaUrl": "https://res.cloudinary.com/saas-ag/raw/upload/emporix-docs/cordedTools_v1.json",
      "required": false
    }
  ],
  "classificationMixins": [
    {
      "name": "toolsClassification",
      "mixinPath": "class_EA673_toolsClassification",
      "schemaUrl": "https://res.cloudinary.com/saas-ag/raw/upload/emporix-docs/toolsClassification_v1.json",
      "required": false,
      "sourceCategoryId": "7d2b0d76-3628-46b3-ac92-34c903f5c3cb"
    },
    {
      "name": "cordedToolsClassification", 
      "mixinPath": "class_EA677_cordedToolsClassification",
      "schemaUrl": "https://res.cloudinary.com/saas-ag/raw/upload/emporix-docs/cordedTools_v1.json",
      "required": false,
      "sourceCategoryId": "0720b75e-ee1c-4d76-9f53-eb3af3927e13"
    }
  ],
  "metadata": {
    "version": 0,
    "createdAt": "2024-08-28T14:00:13.181Z",
    "modifiedAt": "2024-08-28T14:00:13.181Z"
  }
}
```

{% hint style="info" %}

To learn about the end-to-end flow for implementing classification in your B2B commerce platform, along with the product service, see [Classification Tutorial](../category-tree/classification.md).

{% endhint %}
