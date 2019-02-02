# Collection APIs
## create_token_collection

#### Supports: GET and POST requests

#### GET request:
Ref: https://pre-staging.nferx.com/api/create_token_collection?title=countriesList&tokens=India,USA

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| title | String | Name of the collection |
| tokens | String / List | words |

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| url | String | Website link for reference of this collection |
| description | String | A small info about this collection |
| group | String | Collection group name |
| id | String | Unique identifier of a collection |
| replace | Boolean | If True, replace the entire tokens with new tokens |
| sync_to | String / List | To sync to targets. Eg: sync_to=dev.nferx.com|

#### Brief:
Creates a collection with the given title. And helps in replacing the tokens with a new set of tokens.

```
{
  "result": {
    "invalid_tokens": {
      "tokens": [],
      "total": 0
    },
    "tokens_uploaded": 2,
    "duplicate_tokens": {
      "tokens": [],
      "total": 0
    },
    "group": [],
    "message": "Collection countriesList is successfully created with 2 tokens",
    "id": "root-countrieslist"
  },
  "success": true
}
```

## get_token_collection

#### Supports: GET and POST requests

#### GET request:
Ref: https://pre-staging.nferx.com/api/get_token_collection?id=root-genes

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String | Unique identifier of a collections |

#### Brief:
Returns list of raw tokens that are present in a collection.
```
{
  "result": {
    "tokens": [
      "par1-related",
      "ssv-transformed_nrk",
      "stat6-controlled",
      "cd120b",
      "ndr1-1",
      "cd120a",
      "mdm2-binding_ribosomal_proteins",
      "hcn2-ir",
      "cdk-rb1-e2f",
      "traf6-ubc13",
      "oatp_inhibitors",
      "eed_smo_2cko",
      "dystrophin-deficient_fibres",
      "fen-1_substrate_specificity",
      "psa_nkx3-1",
      "f_transducible_tat-ha",
      "oct4-2_oct4-3"
    ],
    "id":"root-genes",
    "user": "root",
    "id": "root-genes",
    "tokens_count": 76222,
    "name": "Genes"
  }
}
```


## rename_token_collection

#### Supports: GET and POST requests

#### GET request:
Ref: https://pre-staging.nferx.com/api/rename_token_collection?id=root-random123

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String | Unique identifier of a collections |
| title | String | New collection name |

#### Brief:
To rename a collection title.



## search_collections

#### Supports: GET request

#### GET request:
Ref: https://pre-staging.nferx.com/api/collections/search?query=drug

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| query | String | Substring  | Substring that matches in a collection name, eg. diseas |

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| exclude_token_match | Boolean | Default true. If it is false enables search for collections which have the given query as a token in their tokens list |
| exclude_groups | Boolean | Default true. If it is false, enables search for collection group which contains the given query in the name. |

#### Brief:
Returns the collections that are matched for the given query.

**Note**. We recommend this API for better search relevance and performance.

```
{
  "result": [
    {
      "user": "root",
      "id": "root-drugs",
      "tokens_count": 35016,
      "collection_groups": [
        ""
      ],
      "title": "Drugs",
      "relevance": 35016000,
      "user_groups": [
        "admin_users"
      ]
    },
    {
      "user": "root",
      "id": "root-fda-approved-drugs",
      "tokens_count": 10321,
      "collection_groups": [
        ""
      ],
      "title": "FDA Approved Drugs",
      "relevance": 10321000,
      "user_groups": [
        "admin_users"
      ]
    }
  ]
}
```

## update_token_collection

#### Supports: GET and POST requests

#### GET request:
Ref: https://pre-staging.nferx.com/api/update_token_collection?id=root-countrieslist2&tokens=Australia,Newzeland

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String   | Unique identifier of a collection |
| tokens | String / List  | words that are going to add to a collection |


#### Brief:
Adds given tokens to the existing collection.



## update_token_collection_tokens

#### Supports: GET and POST requests

#### GET request:
Ref:
https://pre-staging.nferx.com/api/update_token_collection_tokens?id=root-countrieslist2&tokens=Australia&action=delete

https://pre-staging.nferx.com/api/update_token_collection_tokens?id=root-countrieslist2&tokens=Kenya&action=add

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| collection_id | String   | Unique identifier of a collection |
| token | String   | word that to be add / delete |
| action | String  | add or delete |

#### Brief:
Adds/Deletes a token in the given collection.


## delete_token_collection

#### Supports: GET and POST requests

#### GET request:
Ref: https://pre-dev.nferx.com/api/delete_token_collection?id=root-countrieslist2

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String | Unique identifier of a collections |

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| only_tokens | Boolean | Clears tokens if it's true |

#### Brief:
Deletes the collection completely. Clears the tokens in a collection if `only_tokens=True`.
**Warning:** Once you delete the collection, it will be gone forever.


## list_token_collections

#### Supports: GET and POST requests

#### GET request:
Ref: https://pre-staging.nferx.com/api/list_token_collections

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| filter | String | Substring that matches in a collection name, eg. disea |
| group | String | Collection group name |

#### Brief:
Returns list of token collections and its' info like title, id, size, etc.,

```
{
  "result": {
    "token_collections": [
      {
        "count": 262,
        "id": "root-nucleic-acids-nucleotides-and-nucleosides-mesh",
        "collection": "nucleic acids nucleotides and nucleosides",
        "user": "root"
      },
      {
        "count": 638,
        "id": "root-diagnosis-mesh",
        "collection": "diagnosis",
        "user": "root"
      }
    ]
  }
}
```


## get_matched_token_collections

#### Supports: GET and POST requests
#### GET request:
Ref: https://pre-staging.nferx.com/api/get_matched_token_collections?tokens=imatinib,nilotinib
#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| tokens | String / List | Input Tokens |

#### Brief:
Returns the collections that have given tokens in their tokens list.

```

{
  "result": [
    {
      "nilotinib": [
        {
          "count": 35016,
          "tokens_count": 35016,
          "title": "Drugs",
          "id": "root-drugs",
          "icon": "/static/images/token_collections/icons/fda_approved.svg"
        },
        {
          "count": 10321,
          "tokens_count": 10321,
          "title": "FDA Approved Drugs",
          "id": "root-fda-approved-drugs",
          "icon": ""
        },
     ]
}
```
## get_token_collection_tokens

#### Supports: GET and POST requests
#### GET request:
Ref: https://pre-staging.nferx.com/api/get_token_collection_tokens?id=root-drugs
#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String | Unique identifier of a collection |

#### Brief:
Returns entire raw tokens of a collection.
**Note:** It's one of the legacy APIs. Please use `get_token_collection` API.

```

{
  "result": {
    "tokens": [
      "0_9%_nacl",
      "0_9%_sodium_chloride",
      "105ad7",
      "105f",
      "10_hcpt",
      "10_hydroxycamptothecin",
      "10_hydroxy_camptothecin",
      "10_propargyl_10_deazaaminopterin",
      "111in",
      "111indium_pentetreotide",
      "111in_pentetreotide",
      "1121b",
      "11c_pib",
   ]
 }
}
```

## get_token_collection_timestamp

#### Supports: GET and POST requests
#### GET request:
Ref: https://pre-staging.nferx.com/api/get_token_collection_timestamp?id=root-drugs
#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String | Unique identifier of a collection |

#### Brief:
Returns dt_updated timestamp of a collection.

```
{
  "result": {
    "timestamp": 1545210603,
    "id": "root-drugs"
  },
  "success": true
}
```

## get_collection_names

#### Supports: GET and POST requests
#### GET request:
Ref: https://pre-staging.nferx.com/api/get_collection_names

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| query | String | Substring that matches in a collection name, eg. disea |

#### Brief:
Returns the collections that are matched for the given query.

**Note:** It's one of legacy APIs. Please use `search_collections` API instead.
```

{
  "result": [
    {
      "count": 2,
      "tokens_count": "2",
      "title": "CRL CNS",
      "is_default": true,
      "id": "root-crl-cns",
      "icon": "/static/images/token_collections/icons/charles_drug_icon.png"
    },
    {
      "count": 14,
      "tokens_count": "14",
      "title": "CRL Diabetes",
      "is_default": true,
      "id": "root-crl-diabetes",
      "icon": "/static/images/token_collections/icons/charles_drug_icon.png"
    },]
  }
}
```

## get_collection_info

#### Supports: GET request
#### GET request:
Ref:  https://pre-staging.nferx.com/api/get_collection_info?id=root-drugs
#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String | Unique identifier of a collection |
 
#### Brief:
Returns collection info like id, title, size, etc., for the given collection id.

**Note:** We recommend this API to get the meta info of a collection.

```
{
result: [
{
collection_owner: "root",
is_default: true,
coll_groups: [ ],
collection_owner_group: "admin_users",
id: "root-drugs",
count: 35016,
collection_icon: "/static/images/token_collections/icons/fda_approved.svg",
req_user_group: "deepcompute",
name: "Drugs",
is_superuser: true,
is_supports_synthesis: false
}
],
success: true
}
```

## get_collections

#### Supports: GET request
#### GET request:
Ref: https://pre-staging.nferx.com/api/get_collections
#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String | Unique identifier of a collection |

#### Brief:
Returns list of collections.

**Note:** It's one of legacy APIs, it use for collection manipulations. Please use `search_collections` API.

```

  "result": {
    "group_info": {
      "count": 0,
      "groups": [
        
      ]
    },
    "scroll_id": "",
    "total_count": 38429,
    "synthesis_eligible_collections": 0,
    "token_collections": [
      {
        "heatmap_probability": 0,
        "is_supports_synthesis": false,
        "tokens_count": 837813,
        "title": "Gene modifiers",
        "is_global_collection": true,
        "created_by": "root",
        "group_name": [
          
        ],
        "score": 0,
        "user": {
          "username": "rishav@deepcompute.com",
          "is_owner": false,
          "is_admin": false,
          "has_permission": false
        },
        "general_probability": 0,
        "date": "2018-01-19 09:55:25",
        "timeago_date": "1 year ago",
        "label": "",
        "id": "root-gene-modifiers",
        "meta_info_probability": 0,
        "icon": "/static/images/token_collections/icons/gene.svg"
      },
      {
        "heatmap_probability": 0,
        "is_supports_synthesis": false,
        "tokens_count": 2,
        "title": "CRL CNS",
        "is_global_collection": true,
        "created_by": "root",
        "group_name": [
          
        ],
    }

```