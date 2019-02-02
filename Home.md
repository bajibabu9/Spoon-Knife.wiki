# High Performance Cluster

## nferx_cluster
High Performance cluster is horizontally salable and performance based architecture for the project nference. It has a clear distinction of services based on the data hosted and behavior of API calls.

#### Note:
This documentation uses HP-API cluster for sample URLs, which requires `X-Kwikapi-Origin = apigw` as header to access any API that includes a token collection.


## Gateway
**Description**:

* Gateway is the single point of contact for the external services to contact the cluster. When an external service contacts gateway for an API call it redirects the call to specified service and returns the response.
* It also provides healthcheck to check if all the datasets are available with the respective services and being able to serve the requests.

**GitHub URL**:
https://github.com/lumenbiomics/nferx_gateway

**URL format**:
```
http://<gateway_host>/<service>:<dataversion>:<dataset>/<api_version>/<namespace>/<API>?<params>
```
  * **Example URL**:
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/get_word_indices?tokens=['cancer']

***

## Vspace
  
**Description**:

* Vspace or Vectorspace is a high performance service of nferx cluster which facilitates conversion of words (token) to indices and indices (token) to word. And it also has the occurences of words.
* It hosts the word-index maps, occurrence and magnitude data.
* On request being made to Vspace it converts the token provided to index and then makes a call to VspaceShard to get the vector and perform required operations.

**GitHub URL**:
https://github.com/lumenbiomics/nferx_vspace

**URL format**:

```
http://<gateway_host>/vspace:<dataversion>:<dataset>/(v1/v2)/vspace/<API name>?<params>

``` 
   * **Example URL**:
     http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/get_nearest?token=imatinib

**KwikUI test-link** : https://nference.kwikui.com/connectors/e5000e#json

**API calls**:
#### get_occurrences(tokens , vspace*)

```
Gets occurrences for given token(s).

Parameters:
token - List of indices/words [List, Optional]
vspace - Name of the dataset [String]

Usage:
get_occurrences(vspace=vspace:20180110:corpus_all,tokens=['apple', 'mango'])
Returns: [Dictionary]
{"tokens": ['apple', 'mango'], "occurrences": [353, 5345]}
```
 #### Sample URL: 
 http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/get_occurrences?tokens=test

#### get_word_at_indices(advanced,indices* ,vspace*)

```
Returns words for the given index as parameters.

Parameters:
vspace - Name of the dataset loaded [String]
indices - List of indices to get words [List]
advanced - Boolean value to get mapped_tokens for the given tokens [Boolean,Optional]

Usage:
get_word_at_indices(vspace=vspace:20180110:corpus_all,
                 indices=[0,1,2])

Returns: [List]
```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/get_word_at_indices?indices=[1,2]

#### ping(vspace*)
```
Assures the presence of service and datasets.

Parameters:
vspace- Name of dataset [String]

Usage - ping(vspace)

Returns - [Boolean]

```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/ping

#### get_manifest(vspace*)


```
Gives the manifest data for a given dataset

Parameters:
vspace - Name of the dataset [String]

Usage:
get_manifest(vspace=vspace:20180110:corpus_all)

Returns: [Dictionary]
{"success": true,
"result": {
"num_vecs_per_shard": 2000000,
"num_words": 286882069630,
"num_shards": 33,
"manifest_info": {},
"dimension": 300,
"input_path": "~/corpus/20180110/output/corpus/w2v",
"num_vectors": 64943478,
"dt_creation": "2018 - 05 - 24T06:42:53.051899"
}}

```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/get_manifest

#### get_vocab_prefix_matches(vspace* ,weight_occurrences = 0.5 ,n = 25 ,weight_magnitude = 0.5 ,query* ,mag_base = 4)

```
Gives the prefix matched tokens for a given token

Parameters:
vspace - Name of vspace dataset [String]
query - token [String]
n - limit for no. of top responses [int, Optional]
weight_magnitude - threshold values of magnitude [Float, Optional]
weight_occurrences - threshold value of occurrences [Float, Optional]
mag_base - magnitude base value [Int, Optional]

Usage:
get_vocab_prefix_matches(vspace = vspace:20180110:pubmed_all, query = imatinib)

Returns: List of dictionaries
[
{
'rebased_magnitude':0.422415223,
'index':213454,
'occurrence':124534,
'magnitude':5.342452,
'word':'imatinib'
}]
```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/get_vocab_prefix_matches?query=imatinib


#### get_vectors(with_tokens, indices*, preserve_order, vspace*)

```
Gets vectors for the given indices.

Parameters:
vspace - Name of the dataset [String]
indices - List containing indices [List]
preserve_order - Boolen value to preserve input order [Boolean, Optional]
with_tokens - Boolean value tto return token values [Boolean, Optional]

Usage:
get_vectors(vspace = vspace:20180110:corpus_all, indices = [345,652,...])

Returns: Numpy array of vectors.

[[0.245,0.4733,..],
[0.3452,0.5734],...]
```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/get_vectors?indices=[0]

#### analogy(with_tokens = True,token3 ,use_magnitude ,token1 ,k =40 ,tokens ,distance = "cosine", token2, vspace*)
```
Computes the nearest of the comparitively relative token for the given input tokens

Parameters:
vspace - Name of the dataset [String]
token1 - Input token [String, Optional]
token2 - Input token [String, Optional]
token3 - Input token [String, Optional]
k - Maxiumum number of nearest vectors [Int, Optional]
distance - Method to compute distance [String, Optional]
use_magnitude - Boolean value to use normalized actual vector [Boolean, Optional]
with_tokens - Boolean value to return token [Boolean, Optional]

Usage:
analogy(vspace = vspace:20180110:corpus_all, token1 = 'apple',
token2 = 'mango', token3 = 'orange')

Returns: A list of all nearest token's occurence, magnitude, distance

[
[2332, 0.244324, 5.3212312, 21],
[231, 0.546346, 6.43255, 34]]
```
  #### Example URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/analogy?token1=%27apple%27&token2=%27fever%27&token3=%27gene%27

#### map_to_token(tokens*,vspace*)
```
Gives the mapped tokens to vectorspace for the given tokens

Parameters:
vspace - Name of the dataset loaded [Str]
tokens - List of words [List]

Usage:
map_to_token(vspace=vspace:20180110:corpus_all, tokens=['imatinib',['nilotinib']])

Returns: [List]
[imatinib, nilotinib]
```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/map_to_token?tokens=[%22imatinib%22,[%27nilontinib%27]

#### get_nearest( with_tokens = True , k = 40 , max_distance , distance = "cosine" , token* , vspace* , min_occurrence )


```
Finds the k nearest neighbors for given token

Parameters:
vspace  -  Name of the vspace dataset
token  -  token to get nearest values for
k  -  no.of top nearest neighbors
distance  -  Type of the distance calculation
max_distance  -  Maximum threshold value for distance
min_occurrence  -  Mininmum threshold value for occurrence
with_tokens  -  Boolean value for tokens

Usage:
get_nearest(vspace = vspace:20180110, token = imatinib)  

Returns: List of indices, distance, magnitude ,occurrence and tokens

[[[index,
distance, magnitude, occurrence], [...], [...]..], [tokens]]

```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/get_nearest?token=imatinib

#### get_word_indices(advanced , tokens* , vspace*)

```
Gives indices for the given words

Parameters:
vspace  -  Name of the dataset loaded
tokens  -  List of words to get indices
advanced  -  Boolean value to get mapped_tokens for the given tokens

Usage:
get_word_indices(vspace = vspace:20180110:corpus_all,
tokens = ['imatinib','dasatinib', ....])

Returns: List of indices
[22, 12141423, ....]

```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/get_word_indices?tokens=egfr

#### compare( token2* str , vspace* str , token1* str )


```
Gives comparisons of occurrences, magnitude and distance between given tokens

Parameters:
vspace  -  Name of the dataset
token1  -  token 1 to compare
token2  -  token 2 to compare

Usage:
compare(vspace = vspace:20180110:corpus_all, token1 = imatinib, token2 = nilotinib) 

Returns:A dictionary of comparisions between the tokens
{
'tokens':['imatinib','nilotinib'],
'distance':0.3245,
'occurrences':[222325,231253],
'magnitudes':[4.2115,3.51255]}

```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/compare?token1=%22cancer%22&token2=%22imatnib%22

#### bulk_compare( tokens* list , vspace* str )


```
Gives comparisions of occurrences, magnitude and distance between list of paired tokens

Parameters:
vspace  -  Name of the dataset [String]
tokens  -  List of pairs of tokens [List]

Usage:
bulk_compare(vspace = vspace:20180110:corpus_all, tokens = [('imatinib','nilotinib'),(..,..)])

Returns:
A list of dictionaries of comparisions between the given tokens
[{'tokens':['imatinib','nilotinib'],
'magnitude':[2.2452,4,3455],
'occurrences':[21412,56474],
'distance':0.452253},
{ ....}]

```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/bulk_compare?tokens=[(%27imatinib%27,%27nilotinib%27),(%27cancer%27,%27drug%27)]

#### get_collections( keys* , info = indices,occurrences,vectors , vspace* )
```
Get indices, occurrences and vectors info for a given token collection

Parameters:
vspace  -  Name of the dataset [String]
keys  -  List of collections [List]
info  -  Needed info among indices, occurrences, vectors [String, Optional]

Usage:
get_collections(vspace = vspace:20180110:corpus_all,
keys = ['root - genes','root - drugs', ..]) 

Returns: List of dictionaries
[{"indices": [1242,245,...],
"occurrences": [12431,12325,...],
"vectors": [[0.21412,..],[0.4356,...]]},
...]
```

  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace:20180110:corpus_all/v1/vspace/get_collections?keys=[%22root-drugs%22]
 
---

## Vspace_shard
  
**Description**:

* VspaceShard or VectorspaceShard is a high performance service of nferx cluster which hosts indices, occurrences, magnitude and vectors with respect to the datasets. This data is being sharded based on the size specified while generating the data. It performs vector specified operations.

**GitHub URL**:
https://github.com/lumenbiomics/nferx_vspace_shard

**URL format**:

```
http://<gateway_host>/vspace_shard:<dataversion>:<dataset>:<shard_num>/v1/vspace_shard/<API name>?<params>

```
  * **Example URL**:
    http://hz-apigw.nferx.com/vspace_shard:20180110:corpus_all:0/v1/vspace_shard/get_nearest?token=1

**API calls**:

#### get_manifest(shard*)
```
Gives the manifest data for a given dataset

Parameters:
shard  -  Name of the vspace_shard dataset [String]

Usage:
get_manifest(vspace) 

Returns: A dictionary of manifest info
{
'num_words':230837992887,
'dimension':300,
'num_shards':33,
'num_vec_in_shard':2000000,
'num_vecs_per_shard:2000000',...
} 
```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace_shard:20180110:corpus_all:0/v1/vspace_shard/get_manifest

#### get_nearest(min_occurrence , k = 40 , max_distance = 1 , token* , shard* , distance = "cosine")
```
Find the nearest `k` neighbors for a given `token`

Parameters:
shard  -  Name of the dataset [String]
token  -  index value of a token [String]
k  -  No.of nearest neighbors [Int, Optional]
distance  -  Type specifying distance calculation method [String, Optional]
max_distance  -  Threshold value for maximum distance [Float, Optional]
min_occurrence  -  Threshold value for minimum occurrence [Int, Optional]

Usage:
get_nearest(token = 8692, shard = vspace_shard:20180110:pubmed_all:2)

Returns: List of index, distance, magnitude and occurrence
[(34252,0.3533,1.4342,2345643),...]
```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace_shard:20180110:corpus_all:0/v1/vspace_shard/get_nearest?token=1

#### get_vectors(shard* , indices*, normalized = True)
```
Gives vectors for given list of indices.

Parameters:
shard  -  Name of the dataset
indices  -  Indices for which we want to get vectors
normalized  -  Boolean value which specifies actual/unit vector

Usage:
get_vectors(shard = vspace_shard:20180110:corpus_all:1)

Returns: Dictionary of index and vector
{
"index": [242, 214...],
"vector":[[0.31423, 0.2132, ...], ...]
}
```
#### Sample URL: 
  http://hz-apigw.nferx.com/vspace_shard:20180110:corpus_all:0/v1/vspace_shard/get_vectors?indices=1

#### ping()
```
Assures the presence of services and datasets

Parameter:

Usage:
ping()

Returns: A boolean value
True 
```
  #### Sample URL: 
  http://hz-apigw.nferx.com/vspace_shard:20180110:corpus_all:0/v1/vspace_shard/ping

---

## Subspace
  
**Description**:
* **Subspace** is a high performance service in `nferx cluster`, which hosts the indices, occurrences and vectors for token collections with respect to the datasets. It performs all the computational operations related to token collections.

* On request being made to Subspace it contacts Vspace for tokens and Adjacency for cooccurrence.

**GitHub URL**:
https://github.com/lumenbiomics/nferx_subspace

**URL format**:
```
http://<gateway_host>/subspace:<dataversion>:<dataset>/(v1/v2)/subspace/<API name>?<params>
``` 
   * **Example URL**:
     http://hz-apigw.nferx.com/subspace:20180110:corpus_all/v1/subspace/compute_heatmap?rows=[%22imatnib%22,%22drugs%22]&cols=[%22fever%22,%22genes%22]

**KwikUI test-link** : https://nference.kwikui.com/connectors/58ba39#json

**API calls**:

#### compute_heatmap( rows* , full_heatmap = True , cols* , include_neglog = True , min_occurrence , anchor , min_cooccurrence , subspace* , decimal = 2 , n = 50 , with_tokens bool)
```
Computes cosine similarity and significance for given rows and columns

Parameters:
subspace  -  Name of the subspace dataset [String]
rows  -  A list of arbitary tokens or a collection_key. [List]
cols  -  A list of arbitary tokens or a collection_key. [List]
n  -  No.of top columns to be considered of the heatmap. [Int, Optional]
anchor  -  Token that is being examined in the context of heatmap. [String, Optional]
with_tokens  -  Boolean value to specify the presence of tokens in response. [Boolean, Optional]
min_occurrence  -  Minimum threshold value to filter by occurrence count. [Int, Optional]
min_cooccurrence  -  Minimum threshold value to filter by cooccurrence count. [Int, Optional]
full_heatmap  -  Boolean value to generate heatmap on complete tokens or filtered tokens. [Boolean, Optional]
include_neglog  -  Boolean value to compute significance. [Boolean, Optional]
decimal  -  float value to round the values of neg_logp. [Float,Optional]


Usage:
compute_heatmap(subspace = subspace:20180110:pubmed_all,
rows = "root-genes", cols = "root-drugs")

Returns:
A dictionary with indices, tokens, cosine_similarities, mean, standard_deviation
{
row_indices  =  [8692, 23425, ...],
cols_indices  =  [687423, 56576, ...],
row_tokens  =  ['imatinib','dasatinib', ...]
col_tokens  =  ['egfr','10c1', ...]
mean  =  0.143252,
heatmap  =  [[0.21431,....,1.32452], [0.34232, ..., 0.54676], ...],
neg_logp_vals  =  [[4.567, ..., 0.656], [3.890, ..., 0.111], ...]
is_sorted  =  True/False,
standard_deviation  =  1.235254,
filtered_by_cooccurrences  =  True/False)
}
```
  #### Sample URL: 
  http://hz-apigw.nferx.com/subspace:20180110:corpus_all/v1/subspace/compute_heatmap?rows=[%22imatnib%22,%22drugs%22]&cols=[%22fever%22,%22genes%22]

#### compute_significance_vector( coll* , cosine_similarities , subspace* , page = 1 , decimal = 2 , filter_value = 1.3 , num_per_page = 100 , sort_by_significance , with_tokens , token* , intersect_with)
)
```
Computes the significant values for given list of tokens against a token.

Parameters:
subspace  -  name of the subspace dataset [String]
token  -  token to compute significance value [Int]
coll  -  A list of arbitary tokens or a collection_key to compute significance [List]
filter_value  -  Minimum threshold value to filter significance values [Float, Optional]
intersect_with  -  List of tokens to consider in the result [List, Optional]
sort_by_significance  -  Boolean value to sort significance [Boolean, Optional]
with_tokens  -  Boolean value to specify the presence of tokens in response. [Boolean, Optional]
decimal  -  float value to round the values of neg_logp. [Float, Optional]
cosine_similarities  -  Boolean value to decide if cosine_similarities are to be include in response. [Boolean, Optional]
page  -  page number, default is 1. [Int, Optional]
num_per_page  -  no. of results per page, if it is 0, pagination is disabled. [Int, Optional]

Usage:
compute_significance_vector(subspace = subspace:20180110:pubmed_all,
token = imatinib, coll = "root-diseases")

Returns:
A dictionary with indices, significance_values, cosine_similarities and tokens.
{
indices  =  [342, 76, ...],
neg_logp_vals  =  [4.1235, 1.5908, ...],
cosine_similarities  =  [0.123, 0.878, ...],
tokens  =  ['imatinib','bosutinib','nilotinib']
} 
```
  #### Sample URL: 
  http://hz-apigw.nferx.com/subspace:20180110:corpus_all/v1/subspace/compute_significance_vector?token=%22cancer%22&coll=%22root-diseases%22



#### compute_cosine_distance_distribution( token* , coll* , subspace* , low = 25 , high = 75 )

```
Computes percentile for negative_logp_values of given token and collection

Parameters:

token  -  Token to compute cosine distance [String]
coll  -  Name of the collection [String]
high  -  Highest percentile range [Int, Optional]
low  -  Lowest percentile range [Int, Optional]
Subspace - name of the subspace dataset [String]

Usage:

compute_cosine_distance_distribution(subspace = subspace:20180110:corpus_all,
coll = root - genes, high = 95, low = 30)

Returns: A Dictionary as follows,
{
mean  =  0.98,
percentile  =  0.67,
negative_log_pvalue  =  0.43
}
```
  * #### Sample URL: 
  http://hz-apigw.nferx.com/subspace:20180110:corpus_all/v1/subspace/compute_cosine_distance_distribution?token=%22cancer%22&coll=%22roo-drugs%22


#### get_collection_indices( with_occurrences , subspace*, key*)
```
Gives the indices for a given collection_key

Parameters:
subsapce  -  Name of the subspace dataset [String]
key  -  Collection key [String]
with_occurrences  -  Boolean value to get occurrences of indices [Boolean, Optional]

Usage:
get_collection_indices(subspace = subspace:20180110, key = root - genes)  = > [21341,
3445, 8382, ...]

returns:
A list of indices

```
  * #### Sample URL: 
  http://hz-apigw.nferx.com/subspace:20180110:corpus_all/v1/subspace/get_collection_indices?key=root-genes

---

## Temporal
  
**Description**:

* Temporal Service is a part of nferx cluster which performs operation on the dataset lying in a specific range of timeslices.

**GitHub URL**:
https://github.com/lumenbiomics/nferx_temporal_space

**URL format**:

```
http://<gateway_host>/temporal/v1/temporal/<API name>?<params>

``` 
   * **Example URL**:
     http://hz-apigw.nferx.com/temporal/v1/temporal/get_cosine_distance_distribution?temporal=vspace:20180110:corpus_all&token=fever&coll=root-genes

**KwikUI test-link** : https://nference.kwikui.com/connectors/4979bd

**API calls**:
#### compute_temporal_semantic_associations(temportal*, token1*, token2*, time_slice=".*")
```
Gives semantics associations between two tokens over all slice years
Parameters:
        temporal - Name of the corpus [String]
        token1 - token to compare [String]
        token2 - token to compare with [String]
        time_slice - list of slice years [String, Optional]

Usage:
        compute_temporal_semantic_associations(temporal=corpus,
        token1=the, token2=is, time_slice=[2017,2016])

Returns:
        List of lists with the comparison values of the tokens
[
[{
  'tokens':[
    {
       'token':'the',
       'occurreces':255745,
       'magnitude':3.955674565},
       'token':'is',
       'occurrences':68458867,
       'magnitude':4.56486352},
           ]
       'distance':0.71324663457}],....]
```
   * **Sample URL**:
     http://hz-apigw.nferx.com/temporal/v1/temporal/compute_temporal_semantic_associations?temporal=vspace:20180110:corpus_all&token1=fever&token2=genes

#### get_cosine_distance_distribution(temporal* ,token* ,coll* , high = 75, low = 25 , time_slice=".*")
```
Gives cosine distribution values for a given token over all time slice years

Parameters:
        temporal - Name of the corpora [String]
        token - input token for cosine distribution [String]
        coll - Name of a collection [String]
        high - Maximum threshold value for percentile [Int]
        low - Minimum threshold value for percentile [Int]
        time_slice - List of time slice years [String]

Usage: get_cosine_distance_distribution(temporal=corpus, token=imatinib,
                                coll=root-genes, high=75, low=25)

Returns: List of dictionaries with mean and percentile values
[
  {
     'mean':0.45525626,
     'neg_logp_value':1.354638997,
     'percentile':{
     '25':0.3234262,
     '75':0.5347673}},..]
```
   * **Sample URL**:
     http://hz-apigw.nferx.com/temporal/v1/temporal/get_cosine_distance_distribution?temporal=vspace:20180110:corpus_all&token=fever&coll=root-genes
 
---

## Semantics

**Description**:

* nferX Semantics service (built with ClusterClient) to directly interact with semantics-based applications (such as Signals, TemporalEmergence, LocalContext, etc.)

**GitHub URL**:
https://github.com/lumenbiomics/nferx_semantics

**URL format**:

```
http://<gateway_host>/semantics/v1/semantics/<API name>?<params>

``` 
   * **Example URL**:
     http://hz-apigw.nferx.com/semantics/v1/fetch_adjacency?token=imatinib&control=root-drugs&corpus=clinicaltrials

**API calls**:
#### compute_significance 
```
Performs compute_significance_vector call

Parameters:
      control - nferX control collection ID
      token - Query token
      corpus - nferX corpus ID
      token_list - List of tokens to compute significance of query token against
      year - Time-slice required for query
      compute_yoe - Flag to compute year of emergence
      filter_value - Significance threshold
      k - Top K tokens in the neighborhood
      page - Page number of query
      num_per_page - Number of responses per page
      sort_by - Attribute to sort results by
      sort_order - Order to sort results by

Usage:
compute_significance(corpus=corpus_all,token=imatinib,control=root-drugs)

Returns:
Dictionaries of dictionaries (each 'internal' dictionary corresponds to one data modality of the response e.g. sig, cosine, occur)
{
"hostname": "0e9643e7dd50", "num_results": 1003,
"significance": [{"sig": 2.05, "token": "tucatinib", "occur": 174, "cosine": 0.59},{...}]
}

```
   * **Sample URL**:
     http://hz-apigw.nferx.com/semantics/v1/compute_significance?token=%22imatinib%22&control=root-drugs&corpus=clinicaltrials&num_per_page=1

#### fetch adjacency
```
Performs the get_adjacent_tokens call

Parameters: 
     token - Query token
     control - nferX control collection ID
     corpus - nferX corpus ID
     token_list - List of tokens to compute significance of query token against
     year - Time-slice required for query
     compute_yoe - Flag to compute year of emergence
     k - Top K tokens in the neighborhood
     page - Page number of query
     num_per_page - Number of responses per page
     sort_by - Attribute to sort results by
     sort_order - Order to sort results by

Usage:
     fetch_adjacency(token=imatinib,control=root-genes,corpus=clinicaltrials)

Returns:
{
"num_results": 275,
"token1_occur": 1000,
"token2_occur": 1000,
"adjacency": [
{
"prob": 1,
"score": 1.6,
"cooccur": 12,
"pmi": 2.01,
"token": "diclofenac",
"adjacency": 12,
"occur": 5342
},
{...},
{...},],
"hostname": "0e9643e7dd50"
}
```
   * **Sample URL**:
    http://hz-apigw.nferx.com/semantics/v1/fetch_adjacency?token=imatinib&control=root-drugs&corpus=clinicaltrials&num_per_page=1 

#### compute_signals
```
calls signals or temporal emergence or adjacency based on given parameters.

Parameters : 

     adj - Flag to make get_adjacent_tokens call towards computing adjacency
     sig - Flag to make compute_significance_vector call towards computing sematic significance
     mode - Mode of operation (i.e. either 'signals', 'temporal_emergence', 'adjacency') - Required when both adj and sig are true
     token - Query token
     control - nferX control collection ID
     corpus - nferX corpus ID
     token_list - List of tokens to compute significance of query token against
     year - Time-slice required for query
     compute_yoe - Flag to compute year of emergence
     filter_value - Significance threshold
     k - Top K tokens in the neighborhood
     page - Page number of query
     num_per_page - Number of responses per page
     sort_by - Attribute to sort results by
     sort_order - Order to sort results by

Usage:
compute_signals(token=imatinib,control=root-diseases, corpus=corpus, year=all)

Returns:
A Dictionary as follows
{
"hostname": "0e9643e7dd50",
"num_results": 1003,
"signals": [{"token": "faint", "pmi": 0.57, "sig": 0.0, "occur": 213514, "cosine": 0.0, "cooccur": 1, "score": 0.2},{...},{...}]
}
```
   * **Sample URL**:
    http://hz-apigw.nferx.com/semantics/v1/compute_signals?token=imatinib&control=root-diseases&corpus=corpus&year=all&num_per_page=1

#### compute_temporal_emergence
```
computes emergence of given token and dataset in different years.

Parameters:

     adj - Flag to make get_adjacent_tokens call towards computing adjacency
     sig - Flag to make compute_significance_vector call towards computing sematic significance
     mode - Mode of operation (i.e. either 'signals', 'temporal_emergence', 'adjacency') - Required when both adj and sig are true
     token - Query token
     control - nferX control collection ID
     corpus - nferX corpus ID
     token_list - List of tokens to compute significance of query token against
     year - Time-slice required for query
     compute_yoe - Flag to compute year of emergence
     filter_value - Significance threshold
     k - Top K tokens in the neighborhood
     page - Page number of query
     num_per_page - Number of responses per page
     sort_by - Attribute to sort results by
     sort_order - Order to sort results by

Usage:
compute_temporal_emergence(token=imatinib,control=root-genes,corpus=corpus)

Returns : 
{
"num_results": 402,
"hostname": "da61a822dbd7",
"temporal_emergence": [{"token": "pecomas","pmi": 2.06,"year": 0,"sig": 2.02,"occur": 5200,"cosine": 0.47,"cooccur": 1,"score": 0.44
},
{...},
}
```
   * **Sample URL**:
    http://hz-apigw.nferx.com/semantics/v1/compute_temporal_emergence?token=imatinib&control=root-diseases&corpus=corpus&num_per_page=1&filter_value=2.0

---

## Adjacency

**Description**:
* Adjacency is a high performance service of nferx cluster which hosts the indices, occurrence and cooccurrence for all the tokens with respect to the datsets.

* On a request being made to Adjacency, it contacts Vspace for the tokens and Subspace for the collections indices.

**GitHub URL**:
https://github.com/lumenbiomics/nferx_adj

**URL format**:
```
http://<gateway_host>/adj:<dataversion>:<dataset>/v1/adj/<API name>?<params>

```
  * **Example URL**:
    http://hz-apigw.nferx.com/adj:20180110:clinicaltrials_all/v1/adj/ping

**KwikUI Link**: https://nference.kwikui.com/connectors/6a31d6#json

**API calls**:

#### bulk_get_adjacency_count( tokens1* , adj* , tokens2* , with_tokens)
```
Gets the adjacency count and metrics with a given token pairs.

Parameters:
adj  -  Dataset name [String]
tokens1  -  list of tokens1, either list of strings or integers [Union]
tokens2  -  list of tokens2, either list of strings or integers [Union]
with_tokens  -  bool value to specify the presence of tokens in response [Bool, Optional]

Usage:
bulk_get_adjacency_count(adj = adj:20180110:sec_all, tokens1 = ['the', 'of'],
tokens2 = ['with', 'by'])

Request: Returns the adjacency count, PMI, score
[(10,2,1200,1.2,2.1)..]
```
* **Sample URL**:
     http://hz-apigw.nferx.com/adj:20180110:clinicaltrials_all/v1/adj/bulk_get_adjacency_count?tokens1=[%22imatinib%22,%22collections%22]&tokens2=[%22fever%22,%22cough%22]

#### get_adjacent_tokens(page = 1 , token*, sort_order = desc , intersect_with Union , adj* , intersect_is_sorted , num_per_page = 100 , min_pmi , max_pmi , apply_filters = True , min_score , include_metrics , max_score , with_tokens , sort_by = score , min_cooccurrences , max_cooccurrences )
```
Returns adjacent tokens along with coccurrences, PMI, score.

Parameters:
adj  -  Dataset name eg: adj:20180110:pubmed_all [String]
token  -  token name for which you want to know the adjacent tokens [Union]
min_cooccurrences  -  Minimum threshold to filter based on cooccurrences [Int]
max_cooccurrences  -  Max cooccurrences value [Int]
min_pmi  -  Minimum threshold to filter based on pmi [Int]
max_pmi  -  Max pmi value [Int]
min_score  -  Minimum threshold to filter based on score [Int]
max_score  -  Max score value [Int]
sort_by  -  possible values are pmi, score, cooccurrences. Default is score [Int]
sort_order  -  possible values are desc, asc. Default is desc [Int]
intersect_with  -  possible values are token collectionID, list of indices or strings [Union]
intersect_is_sorted  -  bool value to specify whether intersect_with is already sorted or not [Boolean]
include_metrics  -  bool value to specify the metrics like PMI, score in the response [Bool]
page  -  page number, default is 1 [Int]
num_per_page  -  no. of results per page, if it was 0, pagination and filteration is disabled [Int]
with_tokens  -  bool value to specify presence of tokens in the response [Boolean]

Usage:
get_adjacent_tokens(adj = adj:20180110:sec_all, token = imatinib)  = > {tokens, metrics, info}
get_adjacent_tokens(adj = adj:20180110:sec_all, token = the, intersect_with = tcext:root - genes)  

Returns: Adjacent tokens for a given token
{
tokens, pmi, score,
occurrences, cooccurrences
}
```

* **Sample URL**:
     http://hz-apigw.nferx.com/adj:20180110:clinicaltrials_all/v1/adj/get_adjacent_tokens?token=imatinib

#### bulk_get_adjacent_tokens(page = 1 , sort_order = "desc" , intersect_with , tokens* , intersect_is_sorted , num_per_page = 100 , min_pmi , max_pmi , apply_filters = True , min_score , include_metrics , adj* , max_score , with_tokens , sort_by = "score" , min_cooccurrences , max_cooccurrences)
```
Returns adjacent tokens along with coccurrences, PMI, score.

Parameters:
adj  -  Dataset name eg: adj:20180110:pubmed_all [String]
tokens  -  List of tokens, indices or comma seperated tokens for which you want to know the adjacent tokens [Union]
min_cooccurrences  -  Minimum threshold to filter based on cooccurrences [Int]
max_cooccurrences  -  Max cooccurrences value [Int]
min_pmi  -  Minimum threshold to filter based on pmi [Int]
max_pmi  -  Max pmi value [Int]
min_score  -  Minimum threshold to filter based on score [Int]
max_score  -  Max score value [Int]
sort_by  -  possible values are pmi, score, cooccurrences. Default is score [Int]
sort_order  -  possible values are desc, asc. Default is desc [Int]
intersect_with  -  possible values are token collectionID, list of indices or strings [Union]
intersect_is_sorted  -  bool value to specify whether intersect_with is already sorted or not [Boolean]
include_metrics  -  bool value to specify the metrics like PMI, score in the response [Boolean]
page  -  page number, default is 1 [Int]
num_per_page  -  no. of results per page, if it was 0, pagination and filteration is disabled [Int]
with_tokens  -  bool value to specify presence of tokens in the response [Boolean]

Usage:
bulk_get_adjacent_tokens(adj = adj:20180110:sec_all, token = imatinib)  = > [{tokens, metrics, info}, {..}]
bulk_get_adjacent_tokens(adj = adj:20180110:sec_all, token = the, intersect_with = tcext:root - genes) 

Returns: Adjacent tokens for a given token
[
{
tokens, pmi, score,
occurrences, cooccurrences}, [..]
]
```
  * **Sample URL**:
     http://hz-apigw.nferx.com/adj:20180110:clinicaltrials_all/v1/adj/bulk_get_adjacent_tokens?tokens=imatinib,fever

#### ping()
```
Assures the presence of services and datasets


Usage:
ping()  

Returns: [Boolean]
True

```
  * **Sample URL**:
     http://hz-apigw.nferx.com/adj:20180110:clinicaltrials_all/v1/adj/ping


#### get_adjacency_count( adj* , token2* , token1* , with_tokens )
```
Gets the count and compute PMI, score between two tokens.

Parameters:
adj  -  name of the adj dataset [String]
token1  -  token1 to compute adjacency PMI, score [Union]
token2  -  token2 to compute adjacency PMI, score [Union]
with_tokens  -  bool value to specify the presence of tokens in response [Boolean]

Usage:
get_adjacency_count(adj = adj:20180110:sec_all, token1 = imatinib, token2 = nilotinib)

Returns: cooccurrences, PMI, score
{
token1, token2, year
pmi, score
}
```
* **Sample URL**:
     http://hz-apigw.nferx.com/adj:20180110:clinicaltrials_all/v1/adj/get_adjacency_count?token1=imatinib&token2=fever

---
## Token collection

**Description** : 

* Token collections service is a part of nferx cluster which provides adds, removes, updates and queries the token collections.

**GitHub URL**:
https://github.com/lumenbiomics/nferx_tokencollections

**URL format**:
```
http://<gateway_host>/adj:<dataversion>:<dataset>/v1/adj/<API name>?<params>

```
  * **Example URL**:
    http://hz-apigw.nferx.com/tokencollections/v1/tokencollections/list_collections

**KwikUI Link**: https://nference.kwikui.com/connectors/a08970#json

**API calls**:

#### search( query* ,exclude_groups=True, exclude_token_match = True)
```
Gives relative search of token collections for given query
        
Parameters:
    query: A query string [String]
    exclude_group: A boolean value to enable group search [Boolean, Optional]
    exclude_token_match: A boolean value to enable token search [Boolean, Optional]

Usage:
    search(query=drug)

Returns: A list of dictionaries with tokencollection's name, id and size
    [{'id':'root-drugs', 'name':'Drugs', 'size':'27904'},...]
```

#### add_collection( tokens, keys=None)
```
Adds a token collection to redis database

Parameters:
    tokens - A list/string of words. [List]
    key - A list/string of collection IDs. eg: tcext:root-drugs [List]

Usage: add_collection(tokens=['mango', 'apple'], key=fruitsi)
    
Returns: A list of colletion IDs
             ['tcext:root-fruits']
                                            
```

#### get_collection(keys*, number = 20, page = 20, pagination=True)
```
Returns tokens for all the input collections
      
Parameters:
    keys - List of one or more keys/string of comma separated keys [String]/[List]
    page - Integer value that denotes the page number [Int]
    num - Integer value that denotes number of results per page [Int]
    pagination - Boolean value to decide whether to support pagination or not [Boolean]

Usage: get_collections(keys=['root-genes'])

Returns: A List of tokens
        ['apple', 'mango', ...]

```
  * **Sample URL**:
    http://hz-apigw.nferx.com/tokencollections/v1/tokencollections/get_collection?keys=root-drugs

#### get_collectio_size(key*)
```
Gives the number of tokens in a Collection.

Parameters: key - Token collection key eg: tcext:root-genes [String]

Usage: get_collections_size(key=root-drugs)

Returns: An integer value
        35472

```
  * **Sample URL**:
    http://hz-apigw.nferx.com/tokencollections/v1/tokencollections/get_collections_size?keys=root-drugs

#### update_collection(token* ,key* ,option*)
```
Modifes the collection by adding/deleting tokens.

Parameter:
        tokens - List/string of comma separated tokens [List/String]
        key - Collection key [String]
        option - Operation specifier, add/delete [String]
        
Usage: update_collection = update_collection(tokens='orange,custard', key='fruit', option='add')


Returns: None

```
#### delete_collection(keys*)
```
Deletes a list of collections from redis

Parameters:
        keys - List of collection keys to delete. [List]

Usage: delete_collections(['tcext:root-genes', 'tcext:root-drugs', ..])

Returns:
        None
```

#### list_collection(page = 20, num = 20, pagination = True)
```
Lists all the collection keys in redis

Parameters:
        page - Integer value that denotes the page number. eg: 1 [Int]
        num - Integer value that denotes number of results per page. eg: 20 [Int]
        pagination - Boolean value to decide whether to support pagination or not. eg: True [Boolean]

Usage:
        list_collections()
        
Returns: A List of collection keys.
['tcext:root-genes', 'tcext:root-drugs', ...]
```
  * **Sample URL**:
    http://hz-apigw.nferx.com/tokencollections/v1/tokencollections/list_collections

#### get_collection_count()
```
Counts total number of collection in redis

Parameters: None

Usage: get_collection_count()


Returns: An integer
        47783
```
  * **Sample URL**:
    http://hz-apigw.nferx.com/tokencollections/v1/tokencollections/get_collections_count


#### update_collection_index(id*, option*, title*, user*, user_group*, collection_groups*, token_count*)
```
Updates or creates collection records in token collection search index

Parameters:
        id - Provide unique id [String]
        option - Provide options such as add, update, delete [String]
        title - Provide title for the collection
        user - Provide user name [String]
        user_groups - Provide list of user groups, list of lists incase of bulk [List]
        collection_groups - Provide list of coll groups, list of lists incase of bulk List[]
        token_count - Provide collection size [Int]]

Usage:
        update_collection_index(id='root-genes', option='add')

Returns: An dict with success message
        Successfully added 1 collection
```
---
# Django API

# Collection Groups APIs

## get_coll_groups 

#### Supports: GET request

#### GET request:
Ref: https://pre-dev.nferx.com/api/get_coll_groups?query=imatinib

#### Positional arguments
|  Input argument | Type | Description|
| ------------- | ------ | -----------|       
| query    | String | Input Query | 

#### Brief:
Returns collections group info based on "query"
```
{
  "result": {
    "count": 2,
    "groups": [
      {
        "count": 22295,
        "name": "ICD10",
        "dt_created": "2018-08-06 11:03:02",
        "knowledge_synthesis": false,
        "timeago_date": "5 months ago",
        "description": ""
      },
      {
        "count": 20338,
        "name": "ICD10_FULL",
        "dt_created": "2018-08-06 11:03:02",
        "knowledge_synthesis": false,
        "timeago_date": "5 months ago",
        "description": ""
      }
    ]
  },
  "success": true
}
```
## update_coll_group_info

#### Supports: GET request

#### GET request:
Ref: https://pre-dev.nferx.com/api/update_coll_group_info?group_name=test-animals&action=rename&description="This is a collection of animals"&new_name=test-mammals

#### Positional arguments
|  Input argument | Type | Description|
| ------------- | ------ | -----------|       
| group_name    | String | Enter the name of group| 
| action    | String | Select action to perform (add/remove)| 

#### Optional arguments
|  Input argument | Type | Description|
| ------------- | ------ | -----------|       
| description    | String | Enter description| 
| new_name    | String | Enter new name for collection group| 


#### Brief:
Update the collection group info based on type of action selected
```
{
result: {
message: "group name has been changed from 'test-animals' to 'Animals'",
success: true
},
success: true
}
```


## update_coll_to_group

#### Supports: GET request

#### GET request:
Ref: https://pre-dev.nferx.com/api/update_coll_to_group?group_name=test-animals&ids=root-test-animals&action=create

#### Positional arguments
|  Input argument | Type | Description|
| ------------- | ------ | -----------|       
| group_name    | String | Enter the name of group| 
| action    | String | Select action to perform (add/remove)| 
| ids     | String | Enter collection id(s)|


#### Brief:
Takes specified actions to add/update/delete collections of a group
 ```
{
result: {
message: "group name 'test-animals' created,
success: false
},
success: true
}
```

## create_collection_group

#### Supports: GET request

#### GET request:
Ref: https://pre-dev.nferx.com/api/create_collection_group?name=test-animals&description="this is description for test-animals"
#### Positional arguments
|  Input argument | Type | Description|
| ------------- | ------ | -----------|       
| name    | String | Enter collection group name | 
| description    | String | 	Add description | 

#### Brief:
Add a new collection group

```
{
result: {
message: "Group 'test-animals' has been successfully created",
success: true
},
success: true
}
```

## rename_collection_group

#### Supports: GET request

#### GET request:
Ref: https://pre-dev.nferx.com/api/?name=test-animals&new_name=test-new-animals&description="this is the description for new test animal"

#### Positional arguments
|  Input argument | Type | Description|
| ------------- | ------ | -----------|       
| name    | String | Enter collection group name | 
| new_name    | String | Enter new name for group|
| description    | String | 	Add description | 

#### Brief:
Rename a collection group

```
{
result: {
message: "group name has been changed from 'test-animals' to 'test-new-animals'",
success: true
},
success: true
}
```

## delete_collection_group

#### Supports: GET request

#### GET request:
Ref: https://pre-dev.nferx.com/api/delete_collection_group?name=test-animal


#### Positional arguments
|  Input argument | Type | Description|
| ------------- | ------ | -----------|       
| name    | String | Enter collection group name | 

#### Brief:
Delete a collection group

```
{
result: {
message: "Group 'test-animal' deleted",
success: true
},
success: true
}
```



## add_collections_to_group

#### Supports: GET request

#### GET request:
Ref:https://pre-dev.nferx.com/api/add_collections_to_group?name=test-animals&ids=test-group-of-animals


#### Positional arguments
|  Input argument | Type | Description|
| ------------- | ------ | -----------|       
| name    | String | Enter collection group name | 
|ids |String|Enter collection id to add|

#### Brief:
Add collection to existing group

```
{
result: {
message: "group name 'test-animals' added to test-group-of-animals",
success: false
},
success: true
}
```



## remove_collections_from_group

#### Supports: GET request

#### GET request:
Ref: https://pre-dev.nferx.com/api/remove_collections_from_group?name=test-animals&ids=test-group-of-animals


#### Positional arguments
|  Input argument | Type | Description|
| ------------- | ------ | -----------|       
| name    | String | Enter collection group name | 
|ids |String|Enter collection id to add|

#### Brief:
Remove collection from the group

```
{
result: {
message: "group name 'test-animals' removed from test-group-of-animals",
success: false
},
success: true
}
```


# Collection APIs

## get_token_collection_tokens

#### Supports: GET and POST request

#### GET request:
Ref: https://pre-staging.nferx.com/api/get_token_collection_tokens?id=root-gene-modifiers

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String | id of the collection |

#### Brief:
Returns list of tokens present in the token collection specified.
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
    "id":"root-gene-modifiers"
  }
}
```

## list_token_collections

#### Supports: GET and POST request

#### GET request:
Ref: https://pre-staging.nferx.com/api/list_token_collections

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| filter | String | specifies particular token collection eg. root-gene |
| group | String | Specify the group of user |

#### Brief:
Returns list of token collections with their count of tokens, id and user who created it.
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

## search_collections

#### Supports: GET request

#### GET request:
Ref: https://pre-staging.nferx.com/api/collections/search?query=drug

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| query | String | Collection title |

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| exclude_token_match | Boolean | If it is False, returns collections that contain the given token |
| exclude_groups | Boolean | If it is False, returns the groups that match with the query |

#### Brief:
Returns list of token collections with their count of tokens, id and user who created it and the groups he belongs to.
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
## get_matched_token_collections

#### Supports: GET request
#### GET request:
Ref: https://pre-staging.nferx.com/api/get_matched_token_collections?tokens=imatinib,nilotinib
#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| tokens | String | Input Tokens |

#### Brief:
Returns matched collection for token/tokens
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

#### Supports: GET request
#### GET request:
Ref: https://pre-staging.nferx.com/api/get_token_collection_tokens?id=root-drugs
#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String | Enter collection id |

#### Brief:
Returns all tokens in the collections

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

#### Supports: GET request
#### GET request:
Ref: https://pre-staging.nferx.com/api/get_token_collection_timestamp?id=root-drugs
#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| id | String | Enter collection id |

#### Brief:
Returns collection timestamp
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

#### Supports: GET request
#### GET request:
Ref: https://pre-staging.nferx.com/api/get_collection_names

#### Brief:
This API will display all the collection names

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
Returns collection info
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
| id | String | Enter collection id |

#### Brief:
Returns list of collections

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

# User Info APIs

## get_user_profile

#### Supports: GET and POST request

#### GET request:
Ref: https://staging.nferx.com/api/get_user_profile

#### Brief:
Returns username, first name, last name and email of the user who logged in

```
{
  "result": {
    "username": "deepcomputeagent",
    "first_name": "deepcompute",
    "last_name": "support",
    "email": "support@deepcompute.com"
  },
  "success": true
}
```

## get_user_info 

#### Supports: GET and POST request

#### GET request:
Ref: https://staging.nferx.com/api/get_user_info?session_id=zgwu4ip2ebl9gt64z7b6ogpwmv2fjmk2

#### Positional arguments
|  Input argument | Type | Description           |
| ------------- | ------ | -----------           |       
| session_id    | String | session_id of an user |

#### Brief:
Returns username, list of user groups the user belongs to, and a boolean value to specify whether the user is superuser or not.
```
{
  "result": {
    "is_superuser": true,
    "user": "backend",
    "user_groups": [
      "deepcompute"
    ]
  },
  "success": true
}
```

## get_user_activity

#### Supports: GET request

#### GET request:
Ref: https://staging.nferx.com/api/get_user_activity

#### Brief:
Returns logged in user's lookups
 
```
{
result: {
compare: 44247,
neighborhood: 19176,
context_discriminator: 109,
temporal_emergence: 116,
local_context: 122,
faers: 93,
total: 73186,
omics: 91,
rnaseq: 116,
articles: 7317,
lookups: [
{
category: "articles",
source_name: "PubMed",
user: "backend",
timeago_date: "35 minutes ago",
query: "the",
dt_updated: "Jan 28 2019 06:14 AM"
},
{
category: "neighborhood",
source_name: "Core Corpus",
user: "testing",
timeago_date: "1 hour ago",
query: "lloyd",
dt_updated: "Jan 28 2019 05:04 AM"
}
],
gene_expression: 80,
tanimoto: 123,
signals: 149,
heatmap: 1447,
page: {
has_next: true,
number: 1
}
},
success: true
}     
```

## list_user_activity_categories

#### Supports: GET request

#### GET request:
Ref: https://staging.nferx.com/api/list_user_activity_categories

#### Brief:
Returns categories of user activities
```
{
result: [
"neighborhood",
"compare",
"articles",
"heatmap",
"temporal_emergence",
"signals",
"faers",
"local_context",
"context_discriminator",
"omics",
"tanimoto",
"gene_expression",
"rnaseq"
],
success: true
}
```

## get_users_info

#### Supports: GET request

#### GET request:
Ref: https://staging.nferx.com/api/get_users_info

#### Brief:
Returns user's name and Email id

```
{
result: [
{
id: 1,
name: "root"
},
{
id: 2,
name: "nfer"
},
{
id: 3,
name: "venu"
},
{
id: 4,
name: "baji"
},
{
id: 5,
name: "basha"
},
{
id: 6,
name: "srikanth"
},
{
id: 7,
name: "testing"
},
{
id: 8,
name: "guest"
},
{
id: 9,
name: "ramesh"
},
{
id: 10,
name: "willgibson"
}
],
  "success": true
}
```


## get_groups_info

#### Supports: GET and POST request

#### GET request:
Ref: https://staging.nferx.com/api/get_groups_info

#### Brief:
Returns the group information about logged in user

```
{
result: {
total_groups: 7,
total_members: 121,
groups: [
{
name: "admin_users",
members: 1,
id: 3
},
{
name: "biogen",
members: 1,
id: 4
},
{
name: "deepcompute",
members: 27,
id: 2
},
{
name: "envisionscience",
members: 1,
id: 7
},
{
name: "merck",
members: 1,
id: 6
},
{
name: "nfer",
members: 89,
id: 1
},
{
name: "novartis",
members: 1,
id: 5
}
]
},
success: true
}
```

## get_group_activity

#### Supports: GET request

#### GET request:
Ref: https://staging.nferx.com/api/get_group_activity

#### Brief:
Returns lookups for all users in the group
```
{
result: {
users: [
{
username: "laurieanne@nference.net",
articles: 0,
first_name: "Laurieanne",
last_name: "Joyce",
user_id: 134,
context_discriminator: 0,
compare: 0,
tanimoto: 0,
signals: 0,
temporal_emergence: 0,
heatmap: 0,
last_login: null,
total_queries: 0,
faers: 0,
gene_expression: 0,
local_context: 0,
group: "nfer",
rnaseq: 0,
email: "laurieanne@nference.net",
omics: 0,
neighborhood: 0
},

}
```

## list_user_activity_categories

#### Supports: GET request

#### GET request:
Ref: https://staging.nferx.com/api/list_user_activity_categories

#### Brief:
Returns list of categories for user's lookups

```
{
result: [
"neighborhood",
"compare",
"articles",
"heatmap",
"temporal_emergence",
"signals",
"faers",
"local_context",
"context_discriminator",
"omics",
"tanimoto",
"gene_expression",
"rnaseq"
],
success: true
}
```

## get_users_counts_of_group

#### Supports: GET request

#### GET request:
Ref: https://staging.nferx.com/api/get_users_counts_of_group

#### Brief:
Returns number of users in the group

```
{
result: {
count: 1,
group_id: "4"
},
success: true
}
```


## list_users_in_group

#### Supports: GET request

#### GET request:
Ref: https://staging.nferx.com/api/list_users_in_group

#### Brief:
Returns list of all users in the group

```
{
result: {
k: 1,
users: [
{
username: "demo_novartis",
first_name: "Demo",
last_name: "Novartis",
email: "ops@deepcompute.com"
}
],
group_name: "novartis"
},
success: true
}
```









# Django Misc


### get_users_in_group
* Lists all users in group
* Supports GET request.
* https://pre-staging.nferx.com/api/get_users_in_group
```
{
  "result": [
    "deepcompute",
    "goprotoz",
    "testing1@deepcompute.com",
    "backend",
    "testing",
    "testing2@deepcompute.com",
    "testing@sample.com",
    "testing1@sample.com",
    "normal_user",
  ],
  "success": true
}
```

### get_vector_space_info
* Returns vector space info about the group
* Supports GET request.
* https://pre-staging.nferx.com/api/get_vector_space_info


### get_nearest
* Fetch nearest tokens to the specified token
* Supports GET request
* https://pre-staging.nferx.com/api/get_nearest?token=imatinib

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |

```

{
  "result": {
    "nearest": [
      {
        "dist": 1.0,
        "magnitude": 5.3635430336,
        "word": "imatinib",
        "occurrences": 488326
      }
 ],
    "k": 1,
    "token": "imatinib"
  },
  "success": true
}
```





### get_corpora
* Returns list of corpora
* Supports GET requests
* https://pre-staging.nferx.com/api/get_corpora


### get_servers
* Returns a list of servers
* Supports GET requests
* https://pre-staging.nferx.com/api/get_servers
```

{
  "result": [
    {
      "has_timeslices": true,
      "name": "Core Corpus",
      "version": 20180110,
      "id": "corpus"
    },
    {
      "has_timeslices": true,
      "name": "PubMed",
      "version": 20180110,
      "id": "pubmed"
    }
 ],
  "success": true
}
```




### get_entity_distribution
* Returns entity type of the tokens
* Supports GET requests
* https://pre-staging.nferx.com/api/get_entity_distribution?tokens=imatinib,nilotinib

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| tokens* | String | Input Tokens |


```
{
result: [
{
gene: 0.2393,
entity_type: "drug",
company: 0.1231,
disease: 0.2616,
drug: 0.3017,
transformed_token: "imatinib",
token: "imatinib",
other: 0.0744
},
{
gene: 0.2513,
entity_type: "drug",
company: 0.0961,
disease: 0.2184,
drug: 0.3601,
transformed_token: "nilotinib",
token: "nilotinib",
other: 0.0741
}
],
success: true
}
```

### map_to_token
* Maps token to the server
* Supports GET requests
* https://pre-staging.nferx.com/api/map_to_token?token=imatinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|


```
{
result: {
input_token: "imatinib",
token: "imatinib"
},
success: true
}
```



### bulk_map_to_token
* Maps token in bulk
* Supports GET requests
* https://pre-staging.nferx.com/api/bulk_map_to_token?tokens=imatinib,nilotinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|
```
{
result: [
{
input_token: "imatinib",
token: "imatinib"
},
{
input_token: "nilotinib",
token: "nilotinib"
}
],
success: true
}
```



### get_timeslices
* Returns the list timeslices for a server
* Supports GET requests
* https://pre-staging.nferx.com/api/get_timeslices?server=corpus

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| server* | String | Enter Server|


### list_synonym_categories
* This API will return list of synonym categories
* Supports GET requests
* https://pre-staging.nferx.com/api/list_synonym_categories
```
{
result: [
"",
"gene",
"drug",
"disease",
"nct_ids",
"''"
],
success: true
}
```

### list_synonym_sources
* Returns list of synonym sources
* Supports GET request
* https://pre-staging.nferx.com/api/list_synonym_sources
```

{
  "result": [
    "wikipedia",
    "entrez/genecards/hgnc",
    "chembl",
    "pubchem",
    "pubchem/chembl",
    "entrez",
    "fda",
    "fda/pubchem",
    "entrez/genecards",
    "genecards/hgnc",
    "genecards",
    "fda/chembl",
    "fda/pubchem/chembl",
    "fda/pubchem/enrique_dict/chembl",
    "enrique_dict",
    "fda/enrique_dict/chembl",
    "enrique_dict/chembl",
    "fda/pubchem/enrique_dict",
    "pubchem/enrique_dict/chembl",
    "entrez/hgnc",
    "hgnc",
    "pubchem/enrique_dict",
    "fda/enrique_dict",
    "doid",
    "doid/mesh",
    "mesh",
    "ctrials",
    "ex_bionco",
    "manual",
    "lexical",
    "",
    "lexical"
  ],
  "success": true
}
```
### get_synonyms_for_token
* Returns the list of synonym for specified token
* Supports GET requests
* https://pre-staging.nferx.com/api/get_synonyms_for_token?token=imatinib

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |

```
{
result: {
token: "imatinib",
synonyms: [
{
token: "imatinib_mesylate",
entity_icon: "",
entity: "drug"
},
{
token: "sti571",
entity_icon: "",
entity: "drug"
},
{
token: "gleevec",
entity_icon: "",
entity: "drug"
},
{
token: "sti_571",
entity_icon: "",
entity: ""
},
{
token: "sti_571",
entity_icon: "",
entity: "drug"
},
{
token: "nsc_716051",
entity_icon: "",
entity: "drug"
},
{
token: "sti571",
entity_icon: "",
entity: ""
},
{
token: "cgp_57148b",
entity_icon: "",
entity: "drug"
},
{
token: "imatinib_mesilate",
entity_icon: "",
entity: ""
},
{
token: "glamox",
entity_icon: "",
entity: "drug"
},
{
token: "glivec",
entity_icon: "",
entity: "drug"
},
{
token: "imatinib_mesilate",
entity_icon: "",
entity: "drug"
},
{
token: "gleevec",
entity_icon: "",
entity: ""
},
{
token: "cgp_57148",
entity_icon: "",
entity: "drug"
},
{
token: "glivec",
entity_icon: "",
entity: ""
},
{
token: "gleevac",
entity_icon: "",
entity: ""
},
{
token: "cgp57148b",
entity_icon: "",
entity: ""
},
{
token: "ruvise",
entity_icon: "",
entity: "drug"
},
{
token: "imatinib_mesylate",
entity_icon: "",
entity: ""
},
{
token: "c29h31n7o",
entity_icon: "",
entity: ""
},
{
token: "imatinib_mesylate_sti571",
entity_icon: "",
entity: "drug"
}
]
},
success: true
}
```


### get_synonyms
* Returns list of synonyms based on category and source
* Supports GET requests
* https://pre-staging.nferx.com/api/get_synonyms?token=imatinib&category=root-drugs&source=corpus

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| source | String | Enter Source|
| category | String | Enter Category|

```
{
result: {
token: "imatinib",
synonyms: [],
page: 1
},
success: true
}
```



### get_token_meta_info
* Returns meta info for token in a speciified source
* Supports GET request
* https://pre-staging.nferx.com/api/get_token_meta_info?token=imatinib&category=root-drugs&server=corpus

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| source | String | Enter Source|
| category | String | Enter Category|


### get_meta_info_existed_tokens

* Provides the meta info for existed tokens
* Supports GET request
* https://pre-staging.nferx.com/api/get_meta_info_existed_tokens?tokens=imatinib,nilotinib

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| tokens* | String | Input Tokens |

```
{
result: [
"imatinib",
"nilotinib"
],
success: true
}
```




### get_common_token_meta_info
* Returns common token meta info
* Supports GET requests
* https://pre-staging.nferx.com/api/get_common_token_meta_info?token=imatinib&server=corpus
 
|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token | String | Input Token |
| server | String | Enter Server|

```

{
  "result": {
    "status": "",
    "wiki_link": "",
    "entity_type": "",
    "url": "",
    "image": "",
    "labels": [
      {
        "dt_published": "26 Jan 2018",
        "link": "https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=8b4106e3-74e1-41b0-a212-fb03fe9b3645",
        "official_label": "https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=8b4106e3-74e1-41b0-a212-fb03fe9b3645&type=display",
        "title": "Imatinib Mesylate- Imatinib Mesylate TABLET, FILM COATED"
      },
      {
        "dt_published": "15 Dec 2017",
        "link": "https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=86d6a0c6-693b-4c33-bcfc-e174104384c6",
        "official_label": "https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=86d6a0c6-693b-4c33-bcfc-e174104384c6&type=display",
        "title": "imatinib mesylate- imatinib mesylate TABLET, FILM COATED"
      },
      {
        "dt_published": "15 Nov 2017",
        "link": "https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=1debf3a0-7587-47d7-8ea6-e739698d7297",
        "official_label": "https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=1debf3a0-7587-47d7-8ea6-e739698d7297&type=display",
        "title": "Imatinib Mesylate- imatinib TABLET, FILM COATED"
      },
      {
        "dt_published": "01 Nov 2017",
        "link": "https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=a9cfc301-3c7f-4910-8813-41dcb0b4ca69",
        "official_label": "https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=a9cfc301-3c7f-4910-8813-41dcb0b4ca69&type=display",
        "title": "Imatinib Mesylate- Imatinib Mesylate TABLET, FILM COATED"
      },
      {
        "dt_published": "23 Aug 2016",
        "link": "https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=28051888-fabd-ea96-7615-77d0faa83a4b",
        "official_label": "https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=28051888-fabd-ea96-7615-77d0faa83a4b&type=display",
        "title": "Imatinib Mesylate- Imatinib Mesylate TABLET, FILM COATED"
      },
      {
        "dt_published": "04 Nov 2015",
        "link": "https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=95df9aba-ee10-42bd-9ff9-15f7f365898f",
        "official_label": "https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=95df9aba-ee10-42bd-9ff9-15f7f365898f&type=display",
        "title": "Gleevec- imatinib mesylate TABLET"
      }
    ],
    "symbol": "",
    "hgnc_id": "",
    "ensembl_gene_id": "",
    "transformed_token": "imatinib",
    "uniprot_ids": [
      
    ],
    "token": "imatinib",
    "external_links": {
      
    },
    "logo": "",
    "wiki_extract": "",
    "fda_pdf_label": ""
  },
  "success": true
}
```







### get_vocab_matches
* Returns list of matching words along with occurences
* Supports GET requests
* https://pre-staging.nferx.com/api/get_vocab_matches?query=imatinib


|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| query* | String | Input Query |
| source | String | Enter source|
| timeslice | Year | Enter Timeslice in years|
|min_occurence|Integer|Minimum number of occurence|
|page|Integer|Page number (deault :1 )|
|num|Integer|number of occurence|
|full_response|bool|full_response|
|max_occurrences|Integer|Maximum number of occurence|







### get_3D_molecular_structure
* Returns the 3D molecular structure of the given token/tokens
* Supports GET requests
* https://pre-staging.nferx.com/api/get_3D_molecular_structure?tokens=imatinib

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| tokens* | String | Input Tokens |

```

{
  "result": "\n     RDKit          3D\n\n 68 72  0  0  0  0  0  0  0  0999 V2000\n   -9.4216    1.5379    1.6620 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -8.2135    1.8570    0.8961 N   0  0  0  0  0  0  0  0  0  0  0  0\n   -8.2797    1.2870   -0.4654 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -7.9940   -0.2334   -0.5570 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -6.7385   -0.6695    0.0894 N   0  0  0  0  0  0  0  0  0  0  0  0\n   -5.5682   -0.2270   -0.6878 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -4.2718   -0.8708   -0.2361 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -3.2535   -0.1031    0.3506 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -2.0544   -0.6993    0.7506 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -1.8585   -2.0693    0.5441 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -2.8808   -2.8494   -0.0057 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -4.0779   -2.2505   -0.3999 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -0.6189   -2.7399    0.9840 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -0.7224   -3.7481    1.6832 O   0  0  0  0  0  0  0  0  0  0  0  0\n    0.6307   -2.2416    0.7068 N   0  0  0  0  0  0  0  0  0  0  0  0\n    1.1135   -1.3413   -0.2621 C   0  0  0  0  0  0  0  0  0  0  0  0\n    0.3909   -0.8895   -1.3602 C   0  0  0  0  0  0  0  0  0  0  0  0\n    0.9746    0.0042   -2.2624 C   0  0  0  0  0  0  0  0  0  0  0  0\n    2.2968    0.4525   -2.0912 C   0  0  0  0  0  0  0  0  0  0  0  0\n    2.8721    1.3902   -3.1188 C   0  0  0  0  0  0  0  0  0  0  0  0\n    3.0590   -0.0202   -1.0009 C   0  0  0  0  0  0  0  0  0  0  0  0\n    4.4049    0.3510   -0.8705 N   0  0  0  0  0  0  0  0  0  0  0  0\n    5.4772   -0.1718   -0.1527 C   0  0  0  0  0  0  0  0  0  0  0  0\n    5.4046   -1.3659    0.4542 N   0  0  0  0  0  0  0  0  0  0  0  0\n    6.5185   -1.8282    1.0496 C   0  0  0  0  0  0  0  0  0  0  0  0\n    7.7053   -1.1420    1.0675 C   0  0  0  0  0  0  0  0  0  0  0  0\n    7.6930    0.0837    0.4373 C   0  0  0  0  0  0  0  0  0  0  0  0\n    6.5926    0.5761   -0.1710 N   0  0  0  0  0  0  0  0  0  0  0  0\n    8.8760    0.9388    0.3897 C   0  0  0  0  0  0  0  0  0  0  0  0\n   10.0438    0.5617   -0.2890 C   0  0  0  0  0  0  0  0  0  0  0  0\n   11.1473    1.4139   -0.3065 C   0  0  0  0  0  0  0  0  0  0  0  0\n   11.0542    2.6233    0.3647 C   0  0  0  0  0  0  0  0  0  0  0  0\n    9.9565    3.0218    1.0434 N   0  0  0  0  0  0  0  0  0  0  0  0\n    8.8945    2.1793    1.0270 C   0  0  0  0  0  0  0  0  0  0  0  0\n    2.4463   -0.9230   -0.1136 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -6.7260   -0.1420    1.4728 C   0  0  0  0  0  0  0  0  0  0  0  0\n   -7.0012    1.3791    1.5912 C   0  0  0  0  0  0  0  0  0  0  0  0\n  -10.3060    1.9564    1.1696 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -9.3771    1.9980    2.6565 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -9.5791    0.4613    1.7903 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -9.2568    1.4992   -0.9190 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -7.5504    1.8200   -1.0921 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -8.0030   -0.5482   -1.6095 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -8.8256   -0.7778   -0.0894 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -5.4554    0.8635   -0.6911 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -5.6979   -0.5107   -1.7418 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -3.3906    0.9621    0.5093 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -1.2800   -0.0940    1.2180 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -2.7463   -3.9231   -0.1212 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -4.8724   -2.8634   -0.8238 H   0  0  0  0  0  0  0  0  0  0  0  0\n    1.3367   -2.7015    1.2713 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -0.6146   -1.2308   -1.5689 H   0  0  0  0  0  0  0  0  0  0  0  0\n    0.3861    0.3462   -3.1096 H   0  0  0  0  0  0  0  0  0  0  0  0\n    2.1040    1.7488   -3.8118 H   0  0  0  0  0  0  0  0  0  0  0  0\n    3.3061    2.2702   -2.6361 H   0  0  0  0  0  0  0  0  0  0  0  0\n    3.6406    0.8788   -3.7046 H   0  0  0  0  0  0  0  0  0  0  0  0\n    4.6986    1.2011   -1.3276 H   0  0  0  0  0  0  0  0  0  0  0  0\n    6.4223   -2.8000    1.5275 H   0  0  0  0  0  0  0  0  0  0  0  0\n    8.5826   -1.5363    1.5617 H   0  0  0  0  0  0  0  0  0  0  0  0\n   10.0911   -0.3862   -0.8213 H   0  0  0  0  0  0  0  0  0  0  0  0\n   12.0554    1.1457   -0.8368 H   0  0  0  0  0  0  0  0  0  0  0  0\n   11.8862    3.3219    0.3794 H   0  0  0  0  0  0  0  0  0  0  0  0\n    8.0239    2.5395    1.5744 H   0  0  0  0  0  0  0  0  0  0  0  0\n    3.0130   -1.2909    0.7380 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -5.7858   -0.3848    1.9776 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -7.4944   -0.6810    2.0457 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -6.1421    1.9284    1.1864 H   0  0  0  0  0  0  0  0  0  0  0  0\n   -7.0404    1.6559    2.6522 H   0  0  0  0  0  0  0  0  0  0  0  0\n  1  2  1  0\n  2  3  1  0\n  3  4  1  0\n  4  5  1  0\n  5  6  1  0\n  6  7  1  0\n  7  8  2  0\n  8  9  1  0\n  9 10  2  0\n 10 11  1  0\n 11 12  2  0\n 10 13  1  0\n 13 14  2  0\n 13 15  1  0\n 15 16  1  0\n 16 17  2  0\n 17 18  1  0\n 18 19  2  0\n 19 20  1  0\n 19 21  1  0\n 21 22  1  0\n 22 23  1  0\n 23 24  2  0\n 24 25  1  0\n 25 26  2  0\n 26 27  1  0\n 27 28  2  0\n 27 29  1  0\n 29 30  2  0\n 30 31  1  0\n 31 32  2  0\n 32 33  1  0\n 33 34  2  0\n 21 35  2  0\n  5 36  1  0\n 36 37  1  0\n 37  2  1  0\n 12  7  1  0\n 35 16  1  0\n 28 23  1  0\n 34 29  1  0\n  1 38  1  0\n  1 39  1  0\n  1 40  1  0\n  3 41  1  0\n  3 42  1  0\n  4 43  1  0\n  4 44  1  0\n  6 45  1  0\n  6 46  1  0\n  8 47  1  0\n  9 48  1  0\n 11 49  1  0\n 12 50  1  0\n 15 51  1  0\n 17 52  1  0\n 18 53  1  0\n 20 54  1  0\n 20 55  1  0\n 20 56  1  0\n 22 57  1  0\n 25 58  1  0\n 26 59  1  0\n 30 60  1  0\n 31 61  1  0\n 32 62  1  0\n 34 63  1  0\n 35 64  1  0\n 36 65  1  0\n 36 66  1  0\n 37 67  1  0\n 37 68  1  0\nM  END\n$$$$\n",
  "success": true
}
```


### get_bulk_word_occurrences
* This API will provide the occurence of token in bulk
* Supports GET requests
*  https://pre-staging.nferx.com/api/get_bulk_word_occurrences?token=imatinib&servers=corpus&time_slice=2000

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|

```
{
result: {
corpus: {
count: 63,
input_token: "imatinib",
token: "imatinib"
}
},
success: true
}
```




### get_acronyms_for_token
* Returns acronym for a token
* Supports GET requests
* https://pre-staging.nferx.com/api/get_acronyms_for_token?token=imatinib

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |



### get_token_variants
* Returns a list of similar tokens and distance if enabled
* Supports GET requests
* https://pre-staging.nferx.com/api/get_token_variants?token=imatinib

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|
|disable_cosine	|bool |Disable/enavle cosine distance|





### bulk_get_doc_cooccurrences
* Returns document cooccurrece in bulk
* Supports GET requests
* https://pre-staging.nferx.com/api/bulk_get_doc_cooccurrences?tokens=imatinib,nilotinib&server=corpus

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|








### get_doc_cooccurrences
* Returns documents where tokens co occur
* Supports GET requests
* https://pre-staging.nferx.com/api/get_doc_cooccurrences?token1=imatinib&token2=nilotinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token1* | String | Input 1st Token |
| token2* | String | Input 2nd Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|


```
{
result: {
token2: "nilotinib",
token1: "imatinib",
cooccurrences: 220
},
success: true
}

```





### get_num_docs
* Returns number of document containing given token
* Supports GET requests
* https://pre-staging.nferx.com/api/get_num_docs?token=nilotinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|


```
{
result: {
token: "nilotinib",
occurrences: 313
},
success: true
}
```






### bulk_get_word_occurrences
* Returns number of document containing given tokens in bulk
* Supports GET requests
* https://pre-staging.nferx.com/api/bulk_get_word_occurrences?tokens=imatinib,nilotinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|


```
{
result: [
{
count: 54,
input_token: "imatinib/nilotinib",
token: "imatinib_nilotinib"
}
],
success: true
}
```





### get_vector_space_info
* Returns vector space information about server specified
* Supports GET requests
* https://pre-staging.nferx.com/api/get_vector_space_info?server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|

```
{
result: {
input_path: "/home/deepcompute/s3/nfer-server-data/nferx/w2v/corpus/20180110/output/slices/2010/w2v",
dt_creation: "2018-07-11T00:23:12.525948",
num_vecs_per_shard: 2000000,
num_vectors: 33043820,
manifest_info: {},
num_shards: 17,
dimension: 300,
num_words: 11596374861
},
success: true
}
```




### bulk_analogy
* Returns analogy in bulk
* Supports GET requests
* https://pre-staging.nferx.com/api/bulk_analogy?tokens=imatinib,nilotinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| tokens | String | Input Tokens |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|





### get_tanimoto_heatmap
* Returns molecular similarity between two drugs
* Supports GET requests
* https://pre-staging.nferx.com/api/get_tanimoto_heatmap?token=imatinib,nilotinib

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Two Tokens |
|additional_token|String|Input another Token|
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|

```

{
  "result": {
    "success": true,
    "input_token": [
      "imatinib"
    ],
    "response": {
      "data": [
        {
          "colorscale": "Viridis",
          "colorbar": {
            "len": 0.5,
            "title": "Tanimoto Index"
          },
          "y": [
            5.0,
            15.0
          ],
          "x": [
            5.0,
            15.0
          ],
          "z": [
            [
              1.0,
              0.52
            ],
            [
              0.52,
              1.0
            ]
          ],
          "type": "heatmap"
        },
        {
          "yaxis": "y2",
          "text": null,
          "marker": {
            "color": "rgb(0,116,217)"
          },
          "mode": "lines",
          "xaxis": "x",
          "hoverinfo": "text",
          "y": [
            0.0,
            0.6749655639,
            0.6749655639,
            0.0
          ],
          "x": [
            5.0,
            5.0,
            15.0,
            15.0
          ],
          "type": "scatter"
        }
      ],
      "layout": {
        "autosize": false,
        "title": "Click on the cell to render 3D structures",
        "yaxis": {
          "domain": [
            0,
            0.85
          ],
          "showticklabels": true,
          "tickmode": "array",
          "ticks": "",
          "showgrid": false,
          "mirror": false,
          "zeroline": false,
          "showline": false,
          "ticktext": [
            "nilotinib",
            "imatinib"
          ],
          "rangemode": "tozero",
          "type": "linear",
          "tickvals": [
            5.0,
            15.0
          ]
        },
        "xaxis2": {
          "domain": [
            0,
            0.15
          ],
          "showticklabels": false,
          "ticks": "",
          "showgrid": false,
          "mirror": false,
          "zeroline": false,
          "showline": false
        },
        "height": 600,
        "width": "100%",
        "yaxis2": {
          "domain": [
            0.825,
            0.975
          ],
          "showticklabels": false,
          "ticks": "",
          "showgrid": false,
          "mirror": false,
          "zeroline": false,
          "showline": false
        },
        "xaxis": {
          "domain": [
            0.15,
            1
          ],
          "showticklabels": true,
          "tickmode": "array",
          "tickangle": 45,
          "ticks": "",
          "showgrid": false,
          "mirror": false,
          "zeroline": false,
          "showline": false,
          "ticktext": [
            "nilotinib",
            "imatinib"
          ],
          "rangemode": "tozero",
          "type": "linear",
          "tickvals": [
            5.0,
            15.0
          ]
        },
        "hovermode": "closest",
        "showlegend": false
      }
    },
    "additional_tok": [
      ""
    ]
  },
  "success": true
}
```






### bulk_get_nearest
* Returns nearby tokens in bulk
* Supports GET requests
* https://pre-staging.nferx.com/api/bulk_get_nearest?token=nilotinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|






### bulk_compare
* Returns semantic association between tokens in bulk
* Supports GET requests
* https://pre-staging.nferx.com/api/bulk_compare?token=imatinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|




### get_word_occurrences
* It gives occurrence of a word in server
* Supports GET requests
* https://pre-staging.nferx.com/api/get_word_occurrences?token=imatinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|

```
{
result: {
count: 29373,
input_token: "imatinib",
token: "imatinib"
},
success: true
}
```




### get_cosine_distance_distribution
* Returns cosine distance between all tokens and the specified token
* Supports GET requests
* https://pre-staging.nferx.com/api/get_cosine_distance_distribution?tcol=root-drugs&token=imatinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
|tcol*|String|Input token column|
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|

```
{
result: [
{
percentile: {
25: 0.3024454117,
95: 0.5279471517
},
negative_log_pvalue: 5.9999224026,
mean: 0.3669654429
}
],
success: true
}
```




### compute_association_novelty
*Returns associaton between two tokens in a server
* Supports GET requests
*https://pre-staging.nferx.com/api/compute_association_novelty?token1=imatinib&token2=nilotinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token1 | String | Input 1st Token |
| token2 | String | Input 2nd Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|

```
{
result: {
transformed_token1: "imatinib",
token2_documents_count: 604,
transformed_token2: "nilotinib",
cooccurrences: 529,
token2_occurences: 6114,
cosine_dist: 0.84,
novelty: 0.0026599453,
token1_occurences: 29373,
token2: "nilotinib",
token1: "imatinib",
token1_documents_count: 3350
},
success: true
}
```



### get_vocab_prefix_matches
* Returns magnitude and occurrence of a token
* Supports GET requests
* https://pre-staging.nferx.com/api/get_vocab_prefix_matches?query=imatinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| query | String | Input Query |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|



### get_word_vectors
* It will give the vectors for words in bulk
* Supports GET requests
* https://pre-staging.nferx.com/api/get_word_vectors?tokens=imatinib,nilotinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| tokens* | String | Input Tokens |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|




### get_word_vector
* It will give the vectors for words
* Supports GET requests
* https://pre-staging.nferx.com/api/get_word_vector?token=imatinib&server=corpus&time_slice=2010

|  Positional Parameter | Type | Description |
| ------------- | ------------- | ---- |
| token* | String | Input Token |
| server | String | Enter Server|
| timeslice | Year | Enter Timeslice in years|

--- 


# Document API's

## get_articles

#### Supports: GET and POST request

#### GET request:
Ref:
- https://staging.nferx.com/api/get_articles?term1=imatinib&server=corpus
- https://staging.nferx.com/api/get_articles?term1=imatinib&server=corpus&term2=nilotinib
- https://staging.nferx.com/api/get_articles?term1=imatinib&server=corpus&term2=nilotinib&company=novartis%20ag
- https://staging.nferx.com/api/get_articles?term1=imatinib&server=corpus&sort=score
- https://staging.nferx.com/api/get_articles?term1=imatinib&server=corpus&sort=score&year=2000
- https://staging.nferx.com/api/get_articles?term1=imatinib&server=corpus&sort=score&source=patent_filed
- https://staging.nferx.com/api/get_articles?term1=ImaTInib&server=corpus&sort=score&source=patent_filed&raw=true
- https://staging.nferx.com/api/get_articles?term1=imatinib&server=media&source=biopharmadive

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| term1 | String | enter the token to look for documents |
| server | String | Default (corpus) Specifies the source to be queried for the tokens (eg. pubmed) |

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| sort | String | specifies the parameter to sort the docs |
| year | Integer | Specifies the year in which the document was released |
| server | String | Specifies the source of the document eg. patent_filed |
| source | String | Specifies a particular sub source within a source eg. biopharmadive |
| raw | Boolean | When set to true queries the exact token without droping "_" , "-" , " " |
| term2 | String | enter the token to look for documents |
| company | String | specify the name of the company where you want to look for the token |
| facets | String | Specifies the category of data to be shown eg. company,language,author |
| is_compare | Boolean | specifies if it's on compare page or not, defaults to false |
| skip_query | Boolean | when set to true then queries are not appended with AND |

#### Brief:
- Provides the documents where a token is present
```json
{
  "result": {
    "num_results_conj": "68,764",
    "facets_data": {
      "years": {
        "buckets": []
      }
    },
    "no_compare_docs": false,
    "scroll_id": "DnF1ZXJ5VGhlbkZldGNoqAEAAAAAB5sTrxZxWVBVemdIblNXQ2p0bWJPclBNSl9RAAAAAAbCho0WZnFKREs4ejlUOFd5Z2FFOW9Vc1ZFZwAAAAAFncu3Fjc3Vk1fZFdZUjhtWWRjSkp5LUhzWVEAAAAABnWbtBY5RjhoYmxDQlE5V2FiNXJqMi1JaGNRAAAAAAdaXcsWN1M2STQ0NHpSdUdiUFR4QWltd3U5ZwAAAAAHIndIFjRGMlk0dnBaVDktb0FoOWtza1I5MFEAAAAAB1mOPxZqa05ENFFxNVRIUzJ2Ymt0MTN1UUpRAAAAAAcgFiAWX3d6QzNGajVUOWFfaF9DcjJxX2tzdwAAAAAG9P1BFlBuanNVOGkyUXgyMXVvTzVjNlNQVGcAAAAABqfHURZJZG92QXdXdVF2NlFhUzhMQ01EMUZ3AAAAAAZ1m7UWOUY4aGJsQ0JROVdhYjVyajItSWhjUQAAAAAFncu4Fjc3Vk1fZFdZUjhtWWRjSkp5LUhzWVEAAAAAByAWHxZfd3pDM0ZqNVQ5YV9oX0NyMnFfa3N3AAAAAAdaXcwWN1M2STQ0NHpSdUdiUFR4QWltd3U5ZwAAAAAGnuU-Fmo3akhhQ0hFUXJtRzlwSk1lNDZVT1EAAAAABmiU6hZOTm9BVkEwOFNTR2pjck05VTRGRnhBAAAAAAdN8DUWMnZ1cjV0YWRSMHFNZFF2N29MRTQtUQAAAAAHD9VVFmYwYTZSa3RyUlB1eDdIVmQ2SzRlM3cAAAAABp9CUxZvcHhSV1hNVlNCdWRjbWZEYkxMek5BAAAAAAbHrOEWN1pWWTVhN05RaTZ3TVNNUVFsck1qZwAAAAAG7itUFnJSTWFNVGU1UnlDelFsM2h4UmQxMUEAAAAABu4rUxZyUk1hTVRlNVJ5Q3pRbDNoeFJkMTFBAAAAAAdSQvQWakxVWVBTRmtTR2FFN3lJSGtXUGdKdwAAAAAGn0JUFm9weFJXWE1WU0J1ZGNtZkRiTEx6TkEAAAAABvtqexZwc2xRYXRXSlRDaWRGSFIzRmJhRGd3AAAAAAbHrOIWN1pWWTVhN05RaTZ3TVNNUVFsck1qZwAAAAAGp8dSFklkb3ZBd1d1UXY2UWFTOExDTUQxRncAAAAAB0fJuxZNNzNZOEJGV1N3SzNlMW5vWmlQX0RBAAAAAAdFztoWWk9UeDRKdm1Uc1dGdVlfVEdLZGVIUQAAAAAG4XTqFjU0bFhSVUV6VFFtX3dYeU5mR2c4dFEAAAAABw_VVhZmMGE2Umt0clJQdXg3SFZkNks0ZTN3AAAAAAcgFiEWX3d6QzNGajVUOWFfaF9DcjJxX2tzdwAAAAAHmxOwFnFZUFV6Z0huU1dDanRtYk9yUE1KX1EAAAAAB7f4ZxZoN1d3Ym5JaVN0bThzekdWZzYyb2pBAAAAAAcgFiIWX3d6QzNGajVUOWFfaF9DcjJxX2tzdwAAAAAHRc7bFlpPVHg0SnZtVHNXRnVZX1RHS2RlSFEAAAAAByAWIxZfd3pDM0ZqNVQ5YV9oX0NyMnFfa3N3AAAAAAd_jSUWcTNiRGZCVjZUNXVkejB5WTBUalhyQQAAAAAGTx6zFjhBWVdRMG9kVExLX0xGWjByQWMzZFEAAAAABjVpShZWd3ZfR3RRVFE2UzhPSTFvY2t2TFhBAAAAAAanx1MWSWRvdkF3V3VRdjZRYVM4TENNRDFGdwAAAAAGNWlLFlZ3dl9HdFFUUTZTOE9JMW9ja3ZMWEEAAAAABvT9QhZQbmpzVThpMlF4MjF1b081YzZTUFRnAAAAAAbuK1UWclJNYU1UZTVSeUN6UWwzaHhSZDExQQAAAAAG9P1DFlBuanNVOGkyUXgyMXVvTzVjNlNQVGcAAAAABjVpTBZWd3ZfR3RRVFE2UzhPSTFvY2t2TFhBAAAAAAcP1VcWZjBhNlJrdHJSUHV4N0hWZDZLNGUzdwAAAAAGTx6yFjhBWVdRMG9kVExLX0xGWjByQWMzZFEAAAAAB0XO2RZaT1R4NEp2bVRzV0Z1WV9UR0tkZUhRAAAAAAdZjkAWamtORDRRcTVUSFMydmJrdDEzdVFKUQAAAAAHRc7cFlpPVHg0SnZtVHNXRnVZX1RHS2RlSFEAAAAAByJ3SRY0RjJZNHZwWlQ5LW9BaDlrc2tSOTBRAAAAAAdHybwWTTczWThCRldTd0szZTFub1ppUF9EQQAAAAAGx6zjFjdaVlk1YTdOUWk2d01TTVFRbHJNamcAAAAAB1mOQRZqa05ENFFxNVRIUzJ2Ymt0MTN1UUpRAAAAAAZPHrQWOEFZV1Ewb2RUTEtfTEZaMHJBYzNkUQAAAAAG-2p8FnBzbFFhdFdKVENpZEZIUjNGYmFEZ3cAAAAAB7f4aBZoN1d3Ym5JaVN0bThzekdWZzYyb2pBAAAAAAdaXc0WN1M2STQ0NHpSdUdiUFR4QWltd3U5ZwAAAAAHR8m9Fk03M1k4QkZXU3dLM2Uxbm9aaVBfREEAAAAABvT9RBZQbmpzVThpMlF4MjF1b081YzZTUFRnAAAAAAdHyb4WTTczWThCRldTd0szZTFub1ppUF9EQQAAAAAGwoaOFmZxSkRLOHo5VDhXeWdhRTlvVXNWRWcAAAAABqfHVBZJZG92QXdXdVF2NlFhUzhMQ01EMUZ3AAAAAAdaXc4WN1M2STQ0NHpSdUdiUFR4QWltd3U5ZwAAAAAHmxOyFnFZUFV6Z0huU1dDanRtYk9yUE1KX1EAAAAABp7lPxZqN2pIYUNIRVFybUc5cEpNZTQ2VU9RAAAAAAd_jScWcTNiRGZCVjZUNXVkejB5WTBUalhyQQAAAAAHf40mFnEzYkRmQlY2VDV1ZHoweVkwVGpYckEAAAAABk8etRY4QVlXUTBvZFRMS19MRlowckFjM2RRAAAAAAdaXc8WN1M2STQ0NHpSdUdiUFR4QWltd3U5ZwAAAAAHWY5DFmprTkQ0UXE1VEhTMnZia3QxM3VRSlEAAAAABp9CVRZvcHhSV1hNVlNCdWRjbWZEYkxMek5BAAAAAAbHrOQWN1pWWTVhN05RaTZ3TVNNUVFsck1qZwAAAAAHUkL1FmpMVVlQU0ZrU0dhRTd5SUhrV1BnSncAAAAABvtqfxZwc2xRYXRXSlRDaWRGSFIzRmJhRGd3AAAAAAbhdOwWNTRsWFJVRXpUUW1fd1h5TmZHZzh0UQAAAAAGp8dVFklkb3ZBd1d1UXY2UWFTOExDTUQxRncAAAAABp9CVhZvcHhSV1hNVlNCdWRjbWZEYkxMek5BAAAAAAdgvAkWYzlUcHRvWEdTaFNFSThEaThFRWhOQQAAAAAGx6zlFjdaVlk1YTdOUWk2d01TTVFRbHJNamcAAAAAB3-NKRZxM2JEZkJWNlQ1dWR6MHlZMFRqWHJBAAAAAAae5UEWajdqSGFDSEVRcm1HOXBKTWU0NlVPUQAAAAAFncu5Fjc3Vk1fZFdZUjhtWWRjSkp5LUhzWVEAAAAAB0XO3RZaT1R4NEp2bVRzV0Z1WV9UR0tkZUhRAAAAAAe3-GkWaDdXd2JuSWlTdG04c3pHVmc2Mm9qQQAAAAAHf40oFnEzYkRmQlY2VDV1ZHoweVkwVGpYckEAAAAABmiU7RZOTm9BVkEwOFNTR2pjck05VTRGRnhBAAAAAAbhdO0WNTRsWFJVRXpUUW1fd1h5TmZHZzh0UQAAAAAHt_hqFmg3V3dibklpU3RtOHN6R1ZnNjJvakEAAAAABnWbuBY5RjhoYmxDQlE5V2FiNXJqMi1JaGNRAAAAAAcP1VkWZjBhNlJrdHJSUHV4N0hWZDZLNGUzdwAAAAAHD9VYFmYwYTZSa3RyUlB1eDdIVmQ2SzRlM3cAAAAAB1pd0BY3UzZJNDQ0elJ1R2JQVHhBaW13dTlnAAAAAAae5UMWajdqSGFDSEVRcm1HOXBKTWU0NlVPUQAAAAAHt_hrFmg3V3dibklpU3RtOHN6R1ZnNjJvakEAAAAABw_VWhZmMGE2Umt0clJQdXg3SFZkNks0ZTN3AAAAAAZ1m7kWOUY4aGJsQ0JROVdhYjVyajItSWhjUQAAAAAGx6zmFjdaVlk1YTdOUWk2d01TTVFRbHJNamcAAAAAB03wNhYydnVyNXRhZFIwcU1kUXY3b0xFNC1RAAAAAAanx1YWSWRvdkF3V3VRdjZRYVM4TENNRDFGdwAAAAAHf40qFnEzYkRmQlY2VDV1ZHoweVkwVGpYckEAAAAABvtqghZwc2xRYXRXSlRDaWRGSFIzRmJhRGd3AAAAAAdN8DcWMnZ1cjV0YWRSMHFNZFF2N29MRTQtUQAAAAAHIndLFjRGMlk0dnBaVDktb0FoOWtza1I5MFEAAAAAB1pd0RY3UzZJNDQ0elJ1R2JQVHhBaW13dTlnAAAAAAbHrOcWN1pWWTVhN05RaTZ3TVNNUVFsck1qZwAAAAAHt_hsFmg3V3dibklpU3RtOHN6R1ZnNjJvakEAAAAAB03wOBYydnVyNXRhZFIwcU1kUXY3b0xFNC1RAAAAAAdFzt4WWk9UeDRKdm1Uc1dGdVlfVEdLZGVIUQAAAAAHIBYkFl93ekMzRmo1VDlhX2hfQ3IycV9rc3cAAAAABp7lRBZqN2pIYUNIRVFybUc5cEpNZTQ2VU9RAAAAAAbHrOgWN1pWWTVhN05RaTZ3TVNNUVFsck1qZwAAAAAGTx62FjhBWVdRMG9kVExLX0xGWjByQWMzZFEAAAAAB0fJvxZNNzNZOEJGV1N3SzNlMW5vWmlQX0RBAAAAAAbhdO4WNTRsWFJVRXpUUW1fd1h5TmZHZzh0UQAAAAAGn0JXFm9weFJXWE1WU0J1ZGNtZkRiTEx6TkEAAAAABu4rWBZyUk1hTVRlNVJ5Q3pRbDNoeFJkMTFBAAAAAAdHycAWTTczWThCRldTd0szZTFub1ppUF9EQQAAAAAHIndMFjRGMlk0dnBaVDktb0FoOWtza1I5MFEAAAAAB3-NKxZxM2JEZkJWNlQ1dWR6MHlZMFRqWHJBAAAAAAcid00WNEYyWTR2cFpUOS1vQWg5a3NrUjkwUQAAAAAHWl3SFjdTNkk0NDR6UnVHYlBUeEFpbXd1OWcAAAAABuF07xY1NGxYUlVFelRRbV93WHlOZkdnOHRRAAAAAAdSQvcWakxVWVBTRmtTR2FFN3lJSGtXUGdKdwAAAAAHTfA5FjJ2dXI1dGFkUjBxTWRRdjdvTEU0LVEAAAAABnWbuhY5RjhoYmxDQlE5V2FiNXJqMi1JaGNRAAAAAAdZjkQWamtORDRRcTVUSFMydmJrdDEzdVFKUQAAAAAG4XTwFjU0bFhSVUV6VFFtX3dYeU5mR2c4dFEAAAAAB1mORRZqa05ENFFxNVRIUzJ2Ymt0MTN1UUpRAAAAAAe3-G0WaDdXd2JuSWlTdG04c3pHVmc2Mm9qQQAAAAAHUkL4FmpMVVlQU0ZrU0dhRTd5SUhrV1BnSncAAAAABvtqgxZwc2xRYXRXSlRDaWRGSFIzRmJhRGd3AAAAAAafQlgWb3B4UldYTVZTQnVkY21mRGJMTHpOQQAAAAAHWmboFmJkVnN2Ml95U3ZhNXY1RFRMZE1famcAAAAABnWbvBY5RjhoYmxDQlE5V2FiNXJqMi1JaGNRAAAAAAdSQvkWakxVWVBTRmtTR2FFN3lJSGtXUGdKdwAAAAAGp8dXFklkb3ZBd1d1UXY2UWFTOExDTUQxRncAAAAABnWbuxY5RjhoYmxDQlE5V2FiNXJqMi1JaGNRAAAAAAb0_UUWUG5qc1U4aTJReDIxdW9PNWM2U1BUZwAAAAAGaJTrFk5Ob0FWQTA4U1NHamNyTTlVNEZGeEEAAAAABvtqfhZwc2xRYXRXSlRDaWRGSFIzRmJhRGd3AAAAAAdZjkIWamtORDRRcTVUSFMydmJrdDEzdVFKUQAAAAAG-2p9FnBzbFFhdFdKVENpZEZIUjNGYmFEZ3cAAAAABsKGjxZmcUpESzh6OVQ4V3lnYUU5b1VzVkVnAAAAAAZolO4WTk5vQVZBMDhTU0dqY3JNOVU0RkZ4QQAAAAAHUkL2FmpMVVlQU0ZrU0dhRTd5SUhrV1BnSncAAAAABuF06xY1NGxYUlVFelRRbV93WHlOZkdnOHRRAAAAAAZ1m7YWOUY4aGJsQ0JROVdhYjVyajItSWhjUQAAAAAHD9VbFmYwYTZSa3RyUlB1eDdIVmQ2SzRlM3cAAAAAB5sTsxZxWVBVemdIblNXQ2p0bWJPclBNSl9RAAAAAAdaZuUWYmRWc3YyX3lTdmE1djVEVExkTV9qZwAAAAAHYLwLFmM5VHB0b1hHU2hTRUk4RGk4RUVoTkEAAAAABmiU7BZOTm9BVkEwOFNTR2pjck05VTRGRnhBAAAAAAebE7EWcVlQVXpnSG5TV0NqdG1iT3JQTUpfUQAAAAAGnuVAFmo3akhhQ0hFUXJtRzlwSk1lNDZVT1EAAAAABvtqgBZwc2xRYXRXSlRDaWRGSFIzRmJhRGd3AAAAAAbuK1YWclJNYU1UZTVSeUN6UWwzaHhSZDExQQAAAAAGdZu3FjlGOGhibENCUTlXYWI1cmoyLUloY1EAAAAAByJ3ShY0RjJZNHZwWlQ5LW9BaDlrc2tSOTBRAAAAAAZolO8WTk5vQVZBMDhTU0dqY3JNOVU0RkZ4QQAAAAAHWmbmFmJkVnN2Ml95U3ZhNXY1RFRMZE1famcAAAAABu4rVxZyUk1hTVRlNVJ5Q3pRbDNoeFJkMTFBAAAAAAdaZucWYmRWc3YyX3lTdmE1djVEVExkTV9qZwAAAAAFncu6Fjc3Vk1fZFdZUjhtWWRjSkp5LUhzWVEAAAAABp7lQhZqN2pIYUNIRVFybUc5cEpNZTQ2VU9RAAAAAAdgvAoWYzlUcHRvWEdTaFNFSThEaThFRWhOQQAAAAAG-2qBFnBzbFFhdFdKVENpZEZIUjNGYmFEZ3c=",
    "name": "\"imatinib\"",
    "sources_count": {},
    "disjunction_results": [],
    "conjunction_name": "\"imatinib\"",
    "docs_count": "68,764",
    "years_count": {},
    "server": "corpus",
    "num_results_disj": "0",
    "company": "",
    "google_q": "imatinib",
    "date": "",
    "is_sort": false,
    "conjunction_results": [
      {
        "index": "wiki_20180625",
        "score": 71.572,
        "language": {
          "percentage": 99,
          "name": "ENGLISH"
        },
        "title": "Imatinib",
        "url": "https://www.wikidoc.org/index.php/Gleevec",
        "dt_published": 0,
        "source": "wikidoc",
        "synonyms": [],
        "infobox_text": "",
        "reference_text": "↑ \"Gleevec (imatinib mesylate) tablet\" .",
        "highlight": {
          "text": "of <span class=\"highlight\">Imatinib</span> were studied....and 647 without <span class=\"highlight\">Imatinib</span>....<span class=\"highlight\">Imatinib</span> was teratogenic in animals....<span class=\"highlight\">Imatinib</span> film-coated tablets contain <span class=\"highlight\">imatinib</span> mesylate...and should not receive <span class=\"highlight\">Imatinib</span>.",
          "title": "<span class=\"highlight\">Imatinib</span>"
        },
        "type": "document",
        "id": "Article-wikidoc-743e908025a92196682babf854846907",
        "categories": [
          "Drug"
        ]
      }
    ],
    "disjunction_name": "\"imatinib\" OR "
  },
  "success": true
}
```

## get_doc_cooccurrences

#### Supports: GET and POST request

#### GET request:
Ref: 
- https://staging.nferx.com/api/get_doc_cooccurrences?token1=imatinib&token2=nilotinib
- https://staging.nferx.com/api/get_doc_cooccurrences?token1=imatinib&token2=nilotinib&server=pubmed

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| token1 | String | Specify the search token |
| token2 | String | Specify the search token |

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| server | String | Default (corpus) Specifies the source to be queried for the tokens (eg. pubmed)|
| time_slice | Integer | Queries for docs released in that specific year (eg. 2010)|

#### Brief:
- Provides the documents co-occurrences where two documents co-occurred together.
```json
    {
        "result": {
            "token2": "nilotinib",
            "token1": "imatinib",
            "cooccurrences": 4209
        },
        "success": true
    }
```

## get_documents

#### Supports: GET and POST request

#### GET request:
Ref: 
- https://staging.nferx.com/api/get_documents?query=imatinib
- https://staging.nferx.com/api/get_documents?query=imatinib&server=media&sub_source=biopharmadive
- https://staging.nferx.com/api/get_documents?query=imatinib&server=media&sub_source=biopharmadive&sort=date
- https://staging.nferx.com/api/get_documents?query=imatinib&server=media&sub_source=biopharmadive&raw=true
- https://staging.nferx.com/api/get_documents?query=imatinib&server=corpus&sort=score&facets=language.name

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| query | String | specify the token whose document needs to be retrieved |

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| server | String | Default (corpus) Specifies the source to be queried for the tokens (eg. pubmed)|
| time_slice | Integer | Queries for docs released in that specific year (eg. 2010)|
| sub_source | String | Specifies a particular sub source within a source eg. biopharmadive |
| sort | String | Specifies constraint to sort the data (eg. date,score) |
| facets | String | Specifies the category of data to be shown eg. company,language,author |
| raw | Boolean | When set to true queries the exact token without droping "_" , "-" , " " |

#### Brief:
- Provides the documents where a token is present
```json
    {
        "result": {
            "hits": {
                "hits": [
                    {
                        "sort": [
                            1532442780000
                        ],
                        "_type": "document",
                        "_source": {
                            "title": "Investigation Report on China's Imatinib Market, 2018-2022 - ResearchAndMarkets.com",
                            "url": "http://www.businesswire.com/news/home/20180724005628/en/Investigation-Report-Chinas-Imatinib-Market-2018-2022--",
                            "text": "DUBLIN--( BUSINESS WIRE )--The "Investigation Report on Chinese Imatinib Market, 2018-2022" report has been added to ResearchAndMarkets.com's offering. Leukemia ranks the sixth in China's cancer mortality rate, and the first in morbidity and mortality among teenagers' malignant tumors. People aged from 0 to 9 and over 60 are the most vulnerable to leukemia. Imatinib is a tyrosine kinase inhibitor developed by Novartis. On May 10, 2001, Imatinib received FDA's express approval for its "ground-breaking anti-tumor mechanism" in the trade name Gleevec. On Dec. 23, 2002, it was approved by the FDA to be used in the first-line treatment of chronic myeloid leukemia. So far, its use in the treatment of chronic myeloid leukemia has been approved by over 80 countries around the world. The annual sales value has been growing since Imatinib entered China on Apr. 17, 2002. It reached about CNY 700 million in 2017. At present, the Chinese Imatinib market is dominated by three enterprises' products. As an imported product, Novartis' Gleevec takes up the largest share. According to the research, the price of Gleevec is so high that it is beyond the affordability of many patients. There are three manufacturers of generic Imatinib in China. They are Chia Tai Tianqing Pharmaceutical Group Co., Ltd., Jiangsu Hansoh Pharmaceutical Co., Ltd. and CSPC Zhongqi Pharmaceutical Technology Co., Ltd. The average price of China-made Imatinib is less than 10% of that of Gleevec. However, some hospitals are reluctant to recommend China-made Imatinib to patients because of its poor efficacy and low profitability. Therefore, Gleevec has the major market share of the Imatinib legally sold in China. In 2017, its market share was 81% by sales value and 31% by sales volume. Despite its obvious curative effect, Imatinib is much more expensive than other drugs for chronic myeloid leukemia. Some low-income patients in China were prosecuted for purchasing smuggled India-made Imatinib whose price was only 5% or less of Gleevec's price in China and lower than that of China-made generics. This case was even rearranged into the movie Dying to Survive which has a happy ending that the low-income patients were offered free treatment. But this is not the case in China. More and more patients will be able to afford Imatinib with China's economic development and residents' increasing income and purchasing power. It is estimated that the Imatinib market will grow ever larger in China. Key Topics Covered: 1 Basic Concepts of Imatinib 1.1 Indications for Imatinib 1.2 Development History of Imatinib in China 1.3 Governmental Approval of Imatinib in China 2 Sales of Imatinib in China, 2013-2017 2.1 Overall Sales of Imatinib 2.2 Sales of Imatinib in Key Regions of China 2.3 Sales of Imatinib by Dosage Form 2.4 Imatinib Smuggled to China 3 Analysis of Major Imatinib Manufacturers in China 3.1 Overview of Major Competitors 3.2 Novartis 3.3 Jiangsu Hansoh Pharmaceutical Co., Ltd. 3.4 Chia Tai Tianqing Pharmaceutical Group Co., Ltd. 3.5 CSPC Zhongqi Pharmaceutical Technology (Shijiazhuang) Co., Ltd. 4 Prices of Imatinib in China, 2017-2018 4.1 Analysis on Average Price of Imatinib in China 4.2 Imatinib Price by Enterprise 5 Prospects of Chinese Imatinib Market, 2018-2022 5.1 Analysis on Factors Influencing Imatinib Development 5.1.1 Driving Forces 5.1.2 Unfavorable Factors 5.2 Forecast on Competition Pattern 5.3 Forecast on Market Size Companies Mentioned CSPC Zhongqi Pharmaceutical Technology (Shijiazhuang) Co., Ltd. Chia Tai Tianqing Pharmaceutical Group Co., Ltd. Jiangsu Hansoh Pharmaceutical Co., Ltd. Novartis For more information about this report visit https://www.researchandmarkets.com/research/6x5vjf/investigation?w=4",
                            "image": "https://mms.businesswire.com/media/20180724005628/en/371054/22/ResearchAndMarkets_800px.jpg",
                            "author": [],
                            "dt_published": 1532442780000,
                            "source": "businesswire",
                            "iso_date": "2018-07-24T14:33:00+00:00"
                        },
                        "_score": null,
                        "_index": "media_corpus_refresh",
                        "highlight": {
                            "text": [],
                            "title": [],

                    },
                    "_id": "Article-businesswire-f12758af6664ed4bffa52dbbaef64bda"
                },
                ],
                "total": 124011,
                "max_score": null
            },
            "_shards": {
                "successful": 205,
                "failed": 24,
                "skipped": 0,
                "total": 229,
                "failures": [3 items]
            },
            "took": 43,
            "_scroll_id" : "HpcTFFmpMVVlQU0ZrU0dhRTd5SUhrV1BnSncAAAAAB32MWBZoN1d3Ym5JaVN0bThzekdWZzYyb2pBAAAAAAd1FgYWcHNsUWF0V0pUQ2lkRkhSM0ZiYURndwAAAAAHfYxZFmg3V3dibklpU3RtOHN6R1ZnNjJvakEAAAAAB7UEBBZWd3ZfR3RRVFE2UzhPSTFvY2t2TFh",
            "timed_out": false
        },
        "success": true
    }
```

## get_documents_count

#### Supports: GET and POST request

#### GET request:
Ref: 
- https://staging.nferx.com/api/get_documents_count?query=imatinib
- https://staging.nferx.com/api/get_documents_count?query=imatinib&server=corpus
- https://staging.nferx.com/api/get_documents_count?query=imatinib&raw=true
- https://staging.nferx.com/api/get_documents_count?query=imatinib&time_slice=2000

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| query | String | specify the token whose document needs to be retrieved |

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| server | String | Default (corpus) Specifies the source to be queried for the tokens (eg. pubmed)|
| time_slice | Integer | Queries for docs released in that specific year (eg. 2010)|
| raw | Boolean | When set to true queries the exact token without droping "_" , "-" , " " |

#### Brief:
- Provides the documents count for a given query
- If raw=false(default):
```json
        {
            "result": {
                "count": 124011,
                "query": "imatinib",
                "_query": ""imatinib""
                },
            "success": true
        }
```

- If raw=true:
```json
        {
            "result": {
                "count": 124011,
                "query": "imatinib",
                "_query": "imatinib"
            },
            "success": true
        }
```

## get_num_docs

#### Supports: GET and POST request

#### GET request:
Ref: https://staging.nferx.com/api/get_num_docs?token=imatinib

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| token | String | specify the token to lookup for documents|

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| server | String | Default (corpus) Specifies the source to be queried for the tokens (eg. pubmed)|
| time_slice | Integer | Queries for docs released in that specific year (eg. 2010)|

#### Brief:
- Gives the total count of docs having the queried token in it.
- Provides the documents count a token is present in the given corpus
```json
    {
        "result": {
            "token": "imatinib",
            "occurrences": 32625
        },
        "success": true
    }
```

## bulk_get_doc_cooccurrences

#### Supports: POST request

#### Positional arguments
| input argument | Type | Description |
| ------- | ------- | -------|
| tokens | String | Specifies tuple of list of tokens eg. (['a', 'x'], ['b', 'x'], ['c', 'x'])|

#### Optional arguments
| input argument | Type | Description |
| ------- | ------- | -------|
| server | String | Default (corpus) Specifies the source to be queried for the tokens (eg. pubmed) | 
| time_slice | Integer | eg. 2000,2010 |

#### Query format
```
import sys
import json
import requests

from nferx import HmacAuth

USER = 'xxxx' # put valid username here
SECRET = 'xxxx' # put valid secret here


tokens = (['hormofemin', 'malaria_falciparum'], ['invega_sustenna', 'deafferentation_pain'], ['chloroguanide', 'lung_diseases'])

auth = HmacAuth(USER, SECRET)


response = requests.post('https://staging.nferx.com/api/bulk_get_doc_cooccurrences',
                auth=auth,
                data=json.dumps(dict(tokens=tokens)))
print json.dumps(response.json())
```

#### Brief:
- Provides the document where two tokens co-occurred for n number of token pairs
```json
    {
  "result": [
    {
      "token2": "hormofemin",
      "token1": "malaria_falciparum",
      "coccurrences": 0
    },
    {
      "token2": "invega_sustenna",
      "token1": "deafferentation_pain",
      "cooccurrences": 0
    },
    {
      "token2": "chloroguanide",
      "token1": "lung_diseases",
      "cooccurrences": 0
    }
  ],
  "success": true
    }
```

## bulk_get_documents_count

#### Supports: POST and GET request

#### GET request

Ref: https://staging.nferx.com/api/bulk_get_documents_count?queries=%27imatinib%20AND%20nilotinib%27

#### Positional arguments
| input argument | Type | Description |
| ------- | ------- | -------|
| queries | String | eg. 'imatinib AND nilotinib', 'imatinib', 'imatinib OR nilotinib'|

#### Optional arguments
| input argument | Type | Description |
| ------- | ------- | -------|
| server | String | Default (corpus) Specifies the source to be queried for the tokens (eg. pubmed) | 
| time_slice | Integer | eg. 2000,2010 |

#### Query format
```
import sys
import json
import requests

from nferx import HmacAuth

USER = 'xxxx' # put valid username here
SECRET = 'xxxx' # put valid secret here


tokens = []
f = open(sys.argv[1])
#append the tokens with AND or OR query eg. 'imatinib AND nilotinib', 'imatinib', 'imatinib OR nilotinib'
for token in f:
    tokens.append(token.strip())

auth = HmacAuth(USER, SECRET)


response = requests.post('https://staging.nferx.com/api/bulk_get_documents_count',
                auth=auth,
                data=json.dumps(dict(queries=tokens)))
print json.dumps(response.json())
```

#### Brief:
Provides the documents count of different tokens in bulk
```json
    {
        "result": [
        {
            "count": 12443,
            "query": "('imatinib AND nilotinib'",
            "_query": "\"('imatinib\" AND \"nilotinib'\""
        },
        {
            "count": 74858,
            "query": "'imatinib'",
            "_query": "\"'imatinib'\""
         },
         {
            "count": 77763,
            "query": "'imatinib OR nilotinib')",
            "_query": "\"'imatinib\" OR \"nilotinib')\""
        }
      ],
      "success": true
    }
    
```

## bulk_get_num_docs

#### Supports: POST and GET request

#### GET request

Ref: https://staging.nferx.com/api/bulk_get_num_docs?tokens=imatinib,nilotinib

#### Positional arguments
| input argument | Type | Description |
| ------- | ------- | -------|
| tokens | String | Specifies tokens to get docs |

#### Optional arguments
| input argument | Type | Description |
| ------- | ------- | -------|
| server | String | Default (corpus) Specifies the source to be queried for the tokens (eg. pubmed) | 
| time_slice | Integer | eg. 2000,2010 |

#### Query format
```
import sys
import json
import requests

from nferx import HmacAuth

USER = 'xxxx' # put valid username here
SECRET = 'xxxx' # put valid secret here


tokens = []
f = open(sys.argv[1])
for token in f:
    tokens.append(token.strip())

auth = HmacAuth(USER, SECRET)


response = requests.post('https://staging.nferx.com/api/bulk_get_num_docs',
                auth=auth,
                data=json.dumps(dict(tokens=tokens)))
print json.dumps(response.json())
```

#### Brief:
- Provides the documents count for n number of tokens.
```json
    {
        "result": [
            {
                "token": "imatinib",
                "occurrences": 32625
            },
            {
                "token": "nilotinib",
                "occurrences": 6633
            },
            {
                "token": "dasatinib",
                "occurrences": 11945
            },
            {
                "token": "fedratinib",
                "occurrences": 212
            }
        ],
        "success": true
    }
```

## get_documents_count_for_time_slices

#### Supports: POST and GET request

#### GET request
Ref: 
- https://staging.nferx.com/api/get_documents_count_for_time_slices?token1="apical+membrane"+AND+"nhe3"&server=pubmed
- https://staging.nferx.com/api/get_documents_count_for_time_slices?token1=%22apical+membrane%22+AND+%22nhe3%22&server=pubmed,uspto


#### Positional arguments
| input argument | Type | Description |
| ------- | ------- | -------|
| token1 | String | Specifies the first token whose count is required |

#### Optional arguments
| input argument | Type | Description |
| ------- | ------- | -------|
| token2 | String | Specifies the second token whose co-occurrences count with the token1 is required  |
| server | String | Can specify a corpus or multiple corpora separated by a comma(eg. `pubmed` or `pubmed,uspto,wiki`  ) |
| window_size | integer | Specifies the window size when local context window is selected | 
| filter_by | string | Specifies the count with respective a field[`title`, `text`, `abstract`] |

#### Brief:
- Provides the info about documents count for timeslices for the requested corpus.
- Raises an error if the selected corpora doesn't have any time_slices
```json
{
  "result": {
    "1971": 0,
    "1972": 0,
    "1973": 0,
    "1974": 0,
    "1975": 0,
    "1976": 0,
    "1977": 0,
    "1978": 0,
    "1979": 0,
    "1980": 0,
    "1981": 0,
    "1982": 0,
    "1983": 0,
    "1984": 0,
    "1985": 0,
    "1986": 0,
    "1987": 0,
    "1988": 0,
    "1989": 0,
    "1990": 0,
    "1991": 0,
    "1992": 0,
    "1993": 0,
    "1994": 0,
    "1995": 0,
    "1996": 0,
    "1997": 0,
    "1998": 0,
    "1999": 0,
    "2000": 0,
    "2001": 2,
    "2002": 3,
    "2003": 6,
    "2004": 9,
    "2005": 18,
    "2006": 15,
    "2007": 31,
    "2008": 53,
    "2009": 83,
    "2010": 86,
    "2011": 62,
    "2012": 83,
    "2013": 112,
    "2014": 102,
    "2015": 82,
    "2016": 70,
    "2017": 25,
    "2018": 1,
    "2019": 0,
    "before_1990": 0
  },
  "success": true
}
```
# Elastic search APIs

## get_es_indexes

#### Supports: GET and POST request

#### GET request:
Ref: https://staging.nferx.com/api/get_es_indexes

#### Brief:
- Provides all the indexes available for each corpus
```json
    {
        "result": {
            "wiki": "wiki_20180625",
            "corpus_wo_uspto": "corpus_without_uspto_20180625",
            "grants_and_arxivs": "grants_arxivs_20180622",
            "npi": "npi_20180622",
            "uspto_filed": "uspto_filed_20180622",
            "clinical_case_reports": "clinical_case_reports_pubmed_20180622,clinical_case_reports_others_20180622",
            "clinical_case_reports_others": "clinical_case_reports_others_20180622",
            "aao": "aao_20180622",
            "drug_patient": "drug_context_corpus",
            "fda_cdc": "fda_cdc_20180622",
            "uspto": "uspto_grants_20180622,uspto_filed_20180622",
            "pubmed": "pubmed_20180723",
            "sec": "sec_20180622",
            "aaic": "aaic_20180622",
            "doaj": "doaj_20180622",
            "bookshelf": "bookshelf_20180625",
            "rare_diseases": "rare_diseases_20180622",
            "eyewiki": "eyewiki_20180622",
            "media_update": "media_corpus_refresh",
            "ctrials_sec": "ctrials_20180622,sec_20180622",
            "uspto_grants": "uspto_grants_20180622",
            "procedure_patient": "procedure_context_corpus",
            "cui2vec_500": "cui2vec",
            "media": "media_corpus_20180630",
            "clinicaltrials": "ctrials_20180622",
            "cui2vec_300": "cui2vec",
            "pdb": "pdb_20180622",
            "omim": "omim_20180622",
            "disease_patient": "disease_context_corpus",
            "diagnostics": "diagnostics_20180622",
            "clinical_case_reports_pubmed": "clinical_case_reports_pubmed_20180622",
            "corpus": "ctrials_20180622",
            "companies_corpus": "companies_20180622",
            "blogs": "blogs_20180625"
        },
        "success": true
    }
```

## get_es_server_urls

#### Supports: GET and POST request

#### GET request:
Ref: https://staging.nferx.com/api/get_es_server_urls

#### Brief:
- To get the server urls of ElasticSearch
```json
    {
        "result": [
            "http://ssd.search17.servers.nferx.com:9200",
            "http://ssd.search18.servers.nferx.com:9200",
            "http://ssd.search19.servers.nferx.com:9200"
        ],
        "success": true
    }
```
# Incremental search

#### Supports: GET and POST request

#### Get request
     Ref: https://incremental-search-dev.nferx.com/rpc/json?fn=get_vocab_prefix_matches&query=phi

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| query | STRING | Specify the token to be searched |

#### Brief:
This service supports auto-suggestion of tokens while querying.
#### API's Supported

```
get_vocab_prefix_matches
```

Below is a result of suggestions for the query alpha:

```json
{
  "result": [
    {
      "magnitude": 6.57,
      "word": "alpha",
      "occurrences": 4206426,
      "rebased_magnitude": 0.28
    },
    {
      "magnitude": 6.12,
      "word": "α_synuclein",
      "occurrences": 270842,
      "rebased_magnitude": 0.32
    }
  ]
}
```
# Lexical Service
#### Supports: GET and POST request

#### GET request
Ref: 
- https://lexical-server.nferx.com/rpc/json?fn=lexical&token=egfr
- https://lexical-server.nferx.com/rpc/json?fn=lexical&token=egfr&source=lexical
- https://lexical-server.nferx.com/rpc/json?fn=lexical&token=egfr&source=spell_check

#### Positional arguments
| Input argument | Type | Description |
| -------------- | ---- | ----------- |
| token          | String | Specify token to be queried |

#### Optional arguments
| Input argument | Type | Description |
| -------------- | ---- | ----------- |
| source | String | eg. lexical or spell_check |

#### Brief

#### This service is mainly for the following purpose:
- Suggesting the correct spelling if user misspells the token unknowingly.
- Provides the unigrams, ngrams, acronyms and spellings for the given token.

# Meta Info service
## APIs supported:

- get_meta_info
- add_meta_info
- del_meta_info
- validate_data
- get_sources

## get_meta_info

#### Supports: GET and POST request

#### GET request
Ref: 
- https://meta-info.nferx.com/api/meta_info/v1/get_meta_info?token=eosinophilia&server=corpus
- https://meta-info.nferx.com/api/meta_info/v1/get_meta_info?token=eosinophilia&raw=True

#### Arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| token | String |takes token |
| server | String | takes server Eg: corpus/pubmed/wiki Default(corpus) |
| raw | Boolean | takes boolean value |
| metainfo_whitelist_source | String | takes source names either single source or comma separated sources |
| metainfo_blacklist_source | String | takes source names either single source or comma separated sources |
| synm_whitelist_source | String | takes source names either single source or comma separated sources |
| synm_blacklist_source | String | takes source names either single source or comma separated sources |
| num | Integer | takes integer, by default 20 |
| page | Integer | takes integer, by default 0 |
|exclude_misc|Boolean| by default False if exclude_misc is given True, the misc field gets excluded from response |

#### Brief
- get_meta_info API works in 2 ways based in raw flag
#### Type1
When token is given by disabling the raw flag, results will be sorted in the descending order of their final_score
where the final_score is based upon the adjacency overlap count and score given by ElasticSearch.

#### Type2
When token is given by enabling the raw flag, results will be sorted in descending order of scores of the record
given by Elasticsearch.(No adjacency overlap happens)


###### For source-specific results, the user can provide source name to metainfo_whitelist_source, metainfo_blacklist_source.
###### MetaInfo internally uses Synonyms Service, for source-specific synonyms user can provide synonym source names to synm_whitelist_source, synm_blacklist_source.

#### Response format
```json
{
  "result": {
    "total": 233,
    "matches": [
      {
        "description": "Eosinophilia is a condition in which the eosinophil count in the peripheral blood exceeds 4.5×109/L (4.5×103/μL). Eosinophils usually account for less than 7% of the circulating leukocytes. A marked increase in non-blood tissue eosinophil count noticed upon histopathologic examination is diagnostic for tissue eosinophilia. Several causes are known, with the most common being some form of allergic reaction or parasitic infection. Diagnosis of eosinophilia is via a complete blood count (CBC), but diagnostic procedures directed at the underlying cause vary depending on the suspected condition(s). An absolute eosinophil count is not generally needed if the CBC shows marked eosinophilia. The location of the causal factor can be used to classify eosinophilia into two general types: extrinsic, in which the factor lies outside the eosinophil cell lineage; and intrinsic eosinophilia, which denotes etiologies within the eosiniphil cell line. Specific treatments are dictated by the causative condition, though in idiopathic eosinophilia, the disease may be controlled with corticosteroids. Eosinophilia is not a disorder (rather, only a sign) unless it is idiopathic.",
        "entity_type": "",
        "_id": "wikipedia:06c62d0df0f10f4b9e5ea8b9a3a6249e",
        "source": "wikipedia",
        "token": "Eosinophilia",
        "meta": {
          "search_query": "pulmonary eosinophilia",
          "score": {
            "overlap_count_norm": 0.094,
            "modified_record_score_by_max_score": 52.506,
            "overlap_count": 9,
            "group_max_score": 85.383,
            "boosted_record_score": 525.06,
            "low_max_score": 52.506,
            "record_score": 85.383,
            "record_score_norm": 1,
            "final_score": 0.547
          },
          "match_type": "exact match"
        },
        "type_info": {
          "linkouts": {
            "diseasesdb": [
              "http://www.diseasesdatabase.com/ddb4328.htm"
            ],
            "mesh": [
              "https://meshb.nlm.nih.gov/record/ui?ui=D004802"
            ]
          }
        },
        "misc": {
          "emedicinetopic": [
            "685"
          ],
          "diseasesdb": [
            "4328"
          ],
          "name": [
            "ICD10          ="
          ],
          "emedicinesubj": [
            "med"
          ],
          "caption": [
            "Eosinophils in the peripheral blood of a patient with Idiopathic Eosinophilia"
          ],
          "meshid": [
            "D004802"
          ]
        },
        "url": "https://en.wikipedia.org/wiki/Eosinophilia"
      }
    ],
    "num": 1,
    "page": 0
  },
  "success": true
}
```

## add_meta

#### Input arguments
- metainfo_records---------------------takes list of records

#### The schema of record should be as given below
```json
{
 "description": "Description goes here",
 "entity_type": "gene/drug/disease/company",
 "url": "url goes here",
 "misc": {},
 "type_info": {},
 "source": "source name",
 "token": "token name"
}
```
#### Example code for loading

```
import sys
import json
import requests
f = open(sys.argv[1])
META_INFO_ADD_URL = "https://meta-info.nferx.com/api/meta_info/v1/add_meta"
records_list = []
for rec in f:
 rec = json.loads(rec)
 records_list.append(rec)
data = json.dumps({'metainfo_records': json.dumps(records_list)})
response = requests.post(url=META_INFO_ADD_URL, data=data)
print response.json()
```
#### Response format

```json
{
 "result": {
 "message": "Inserted 10 records"
 },
 "success": true
}
```
##  del_meta

#### Input arguments
- token
- source

#### del_meta_info API works in 2 ways
#### Type1
- When only source name is given, then that particular source records get deleted in Elasticsearch.

#### Type 2
- When both source name and token is given, then that particular record gets deleted in
Elasticsearch.

#### Example code for deleting
```
import json
import requests
META_INFO_DEL_URL = "https://meta-info.nferx.com/api/meta_info/v1/del_meta"
data = json.dumps({'token':'token name', 'source': 'source name'})
response = requests.post(url=META_INFO_DEL_URL, data=data)
print response.json()
```
#### Response Format

```
{
 "result": {
 "message": "Deleted 1 records"
 },
 "success": true
}
```

## validate_data
#### Input arguments
- metainfo_records

#### The schema of record should be as given below:
```
{
 "description": "Description goes here",
 "entity_type": "gene/drug/disease/company",
 "url": "url goes here",
 "misc": {},
 "type_info": {},
 "source": "source name",
 "token": "token name"
}
```
#### Brief
-  validate_data confirms user whether the data is in schema or not.

####  Example code for validating
```
import sys
import json
import requests
f = open(sys.argv[1])
META_INFO_VALIDATE_URL =
"https://meta-info.nferx.com/api/meta_info/v1/validate_data"
records_list = []
for rec in f:
 rec = json.loads(rec)
 records_list.append(rec)
data = json.dumps({'metainfo_records': json.dumps(records_list)})
response = requests.post(url=META_INFO_VALIDATE_URL, data=data)
print response.json()
```

#### Response format
```json
{
 "result": {
 "message": "Bad schema records: 0"
 },
 "success": true
}
```
## get_sources:
Returns list of sources that are there in Meta Info Service.

Ref: https://meta-info.nferx.com/api/meta_info/v1/get_sources

# Sentence highlight service
#### Supports: GET and POST request

#### Get request:

Ref:
- https://sentences-api.nferx.com/api/search_highlight/v1/get_matched_sentences?tokens=chronic_kidney_disease,fgf23&source=corpus
- https://sentences-api.nferx.com/api/search_highlight/v1/get_matched_sentences?tokens=chronic_kidney_disease,fgf23&source=corpus&num=10
- https://sentences-api.nferx.com/api/search_highlight/v1/get_matched_sentences?tokens=chronic_kidney_disease,fgf23&complete_sentence=true
- https://sentences-api.nferx.com/api/search_highlight/v1/get_matched_sentences?tokens=chronic_kidney_disease,fgf23&surrounding_sentence=true
- https://sentences-api.nferx.com/api/search_highlight/v1/get_matched_sentences?tokens=chronic_kidney_disease,fgf23&window_size=10
- https://sentences-api.nferx.com/api/search_highlight/v1/get_matched_sentences?tokens=imatinib,nilotinib&language=spanish
- https://sentences-api.nferx.com/api/search_highlight/v1/get_more_matched_sentences?scroll_id=[scroll_id]

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| tokens | string | specify two tokens each separated by comma |

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| window_size | integer | This parameter is used to get the queried words, adjacent to each other in the same sentence within some window size eg. 50|
| Source | string | This field specifies the source where you want to look for the tokens, if not specified the default is corpus |
| num | integer | This parameter specifies the number of documents to look for the matched sentences in every page, if not specified will be set to 20 by default |
| complete_sentence | boolean | This parameter specifies that the sentences should be a complete sentence or not, set to false by default |
| surrounding_sentence | boolean | Setting this to true will return sentences around the highlighted sentence as well, set to false by default |
| language | string | Specifies the language of the docs to look for, set to English by default |
| scroll_id | string | id used to scroll to the next page |

## API's supported:
```
get_matched_sentences
get_more_matched_sentences
```

#### Brief:
This service shows sentences from documents that has the specified tokens present in it.

Below is a result of sentences for token = cricket.
```json
{
  "result": {
    "_query": "\"cricket\"",
    "total": 75669,
    "sentences": [
      {
        "_index": "diagnostics_20180622",
        "url": "https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K955304",
        "_id": "9288f5d9c15bdc88cfb6e2eeafaece7c",
        "sentences": [
          "Summary 55110-5426 US 1996-05-16 DQX WHITE BEAR LAKE 870.1330 1000563940 3020778 3002468371 3010425778 3005011024 3013596024 3005987240 1047429 1417485 1000138054 1000121071 3012050423 2017865 1048735 3004859241 3006082230 2518433 1317056 1221806 3002806624 3004091615 3005805710 3003382061 3006097687 3006942602 3008363989 1720929 2183744 2025587 1038445 1000121050 3006010712 1000112877 3002913962 3007329020 3008452825 1048014 3003094851 3007361214 3013666336 3002807314 3001451463 3002808761 1016427 3002808327 3002947440 3002710305 1293141 3005737652 3004785273 3005737257 3010131137 1220948 2828 2020394 3007635982 3002827704 1820334 2523676 3013556777 3001436772 3007113487 1450293 3003637635 3002806500 3002808331 3002973487 3002244583 3006425876 3012179728 1450662 3010933622 1036844 3010041511 3003775027 3003631559 1721676 1118880 3006891611 3000718472 3006283319 3009121749 3003712030 3003084417 3010291427 3004161418 3003767881 3007064586 3010273872 3007138831 3005580113 2527072 3013510102 3010432890 3013552433 3009211636 3009756153 2219920 3000335778 2182208 3002902735 2183870 2182269 3003289691 3008264254 3004365956 1000512168 1000132370 1000123180 1000393132 3004143769 3013023134 2523003 2939520 3013595987 1000139754 3007202623 1043214 2124215 3002095335 3003407487 3009526575 3002807111 1625425 1018233 3001632632 3004122598 1028232 3007738736 3008853977 3012931345 3009073017 3004111573 3013552412 3003780911 3000717902 3002807622 2024168 1000137702 3000247873 1000111025 3010510475 3005334138 1000222374 3003737899 2518902 1000306431 3006482885 3006260740 2011171 3004784537 3009970887 3002808486 3003949440 1000220862 3002808050 3004063494 3002917664 3010532612 1824619 1313046 3013041594 3009018440 3003523199 3002807439 3007628272 3000157372 1000117748 2126666 1038185 1220452 3008307705 1721504 3009039068 3002806603 3008880413 3009490946 2246552 3004635528 2522007 3007695959 3002287318 3005364322 3005395947 3003915875 2024024 1000523114 3005960685 3009092139 3010665433 1721686 3008061490 3004193842 3011050570 3002807725 1319211 3008627763 Wire, Guide, Catheter 2 Cardiovascular 1000563940 3020778 9612071 3010425778 3005011024 3012931345 3005987240 1047429 1417485 2135147 3012050423 3010882065 2017865 1048735 3004859241 3006082230 2518433 3003289691 1221806 2939561 2248146 2134812 3004091615 2184149 3005805710 9611022 2134265 2032092 3006942602 3008363989 1720929 2183744 2025587 2032493 3006010712 1450662 3007329020 3008452825 1048014 3007361214 1055754 9610139 3013666336 1065831 3002807314 9616684 1820334 1016427 1293141 3005737652 3004785273 3005802238 9681834 3010131137 1220948 2518902 2020394 9680794 3007635982 1056553 1649869 9710452 2523676 3013556777 3007113487 1450293 3003637635 2135342 3013596024 1317056 3002244583 9616067 3006425876 3012179728 1061124 3010933622 9612812 1036844 3010041511 8010026 8020864 3003775027 1721676 1118880 2133928 3006283319 3009121749 3005941719 3003084417 3010291427 3009211636 3007064586 2134285 3010273872 3007138831"
        ],
        "language": "ENGLISH"
      }
    ],
    "query": "cricket",
    "num": 1
  },
  "success": true
}
```
# Synonyms Service
## APIs available:
- get_synonyms
- add_synonyms
- del_synonyms
- validate_data
- check_synonyms
- get_sources

##  get_synonyms

#### Supports: GET and POST request

Ref:  https://synonyms.nferx.com/api/synonyms/v1/get_synonyms?token=pd1

#### Arguments:

|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| token | String | takes token |
| synm_whitelist_source | String | takes source names either a single source or comma(,) separated source names |
| synm_blacklist_source | String | takes source names either a single source or comma(,) separated source names |
| num | Integer | takes integer, by default 20 |
| page | Integer | takes integer, by default 0 |


#### Brief
Results will be based upon the ElasticSearch boosting given to the sources.

- Boosting is given to the sources in following order:

| Source | Percentage (%) | 
 | -------- | -------- | 
 | nferx.curated | 30 | 
 |wiki.synonyms| 20|
 |wiki.aliases | 20 |
 | wiki.tradenames |20 |
|rna_seq| 5
 |wiki.outgoing_link | 3|
 |wiki.redirects| 2|

- search_score is based on the boosting given to sources. 
- For source-specific results user can provide source names in synm_whitelist_source, synm_blacklist_source (where source weightage is not applicable) 
- Response format:
```json
{
"meta": {
"scores": {
"search_score": 10004.317,
"search_score_norm": 1,
}
},
"entity_type": "gene",
"score": 0.3,
"_id": "964111e17ed8e1447ce091dd22c04c35",
"token": "abl",
"source": "nferx.curated",
"variant": "mttp",
}
```

## add_synonyms

#### Supports: GET and POST request

#### Input arguments:

|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| synonym_records | list | takes list of records |

#### The schema of record should be as given below:
```json
{
 "source": "source name",
 "token": "token name",
 "score": 0,
 "variant": "synonym name",
 "entity_type": "drug/gene/disease/company"
}
```
- Example code for loading:

```
import sys
import json
import requests
f = open(sys.argv[1])
SYNONYMS_ADD_URL = "https://synonyms.nferx.com/api/synonyms/v1/add_synonyms"
records_list = []
for rec in f:
 rec = json.loads(rec)
 records_list.append(rec)
data = json.dumps({'synonym_records': json.dumps(records_list)})
response = requests.post(url=SYNONYMS_ADD_URL, data=data)
print response.json()
```
- Response format:
```json
{
 "result": {
 "message": "Inserted 1 records"
 },
 "success": true
}
```

## del_synonyms

#### Supports: GET and POST request

#### Input arguments:

|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| token | String | Takes input token |
| source | String | Specify the server to be searched Default(corpus) |

#### Supports deletion in 2 ways

#### Type1
- When only source name is given, then that particular source records get deleted in ElasticSearch.

#### Type2
- When both source name and token is given, then that particular record gets deleted.

##### Example code for deleting

```
import json
import requests
SYNONYMS_DEL_URL = "https://synonyms.nferx.com/api/synonyms/v1/del_synonyms"
data = json.dumps({'token':'token name', 'source': 'source name'})
response = requests.post(url=SYNONYMS_DEL_URL, data=data)
print response.json()
```
#### Response Format

```json
{
 "result": {
 "message": "Deleted 1 records"
 },
 "success": true
}
```
## validate_data

#### Supports: GET and POST request

#### Input arguments
- synonym_records

##### The schema of record should be as given below:

```json
{
 "source": "source name",
 "token": "token name",
 "score": 0,
 "variant": "synonym name",
 "entity_type": "drug/gene/disease/company"
}
```
#### Example code for validating:
```
import sys
import json
import requests
f = open(sys.argv[1])
SYNONYMS_VALIDATE_URL = "https://synonyms.nferx.com/api/synonyms/v1/validate_data"
records_list = []
for rec in f:
 rec = json.loads(rec)
 records_list.append(rec)
data = json.dumps({'synonym_records': json.dumps(records_list)})
response = requests.post(url=SYNONYMS_VALIDATE_URL, data=data)
print response.json()
```

#### Brief
- validate_data confirms user whether the data is in schema or not.

#### Response format
```json
{
 "result": {
 "message": "Bad schema records: 0"
 },
 "success": true
}
```

## check_synonyms

#### Supports: GET and POST request

#### Input arguments

|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| token | String | Takes input tokens |
| variant | String | Specify the variants |

#### Example code for checking:

```
import json
import requests
SYNONYMS_CHECK_URL = "https://synonyms.nferx.com/api/synonyms/v1/check_synonyms"
data = json.dumps({'token':'pd1', 'variant': 'tamo'})
response = requests.post(url=SYNONYMS_CHECK_URL, data=data)
print response.json()
```
#### Brief
- check_synonyms says whether the given variant is synonym for token or not.

#### Response Format
```json
{
 "result": {
 "message": "tamo is synonym for pd1",
 "is_synonym": true
 },
 "success": true
}
```
## get_sources:
Returns list of sources that are there in Meta Info Service.

Ref: https://synonyms.nferx.com/api/synonyms/v1/get_sources

# Token variants and prefix matches
## get_token_variants

#### Supports: GET and POST request

#### GET request:
Ref: 
- https://staging.nferx.com/api/get_token_variants?token=imatinib
- https://staging.nferx.com/api/get_token_variants?token=imatinib&type=synonyms
- https://staging.nferx.com/api/get_token_variants?token=imatinib&type=spellings
- https://staging.nferx.com/api/get_token_variants?token=imatinib&type=acronyms
- https://staging.nferx.com/api/get_token_variants?token=imatinib&type=related

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| token | String | Specify the token to be looked for variants |

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| type | String | eg. synonyms, spellings, acronyms, related |

#### Brief:
- Provides the different variants available for a given token like synonyms, acronyms, spellings, related.
```json
{
  "result": {
    "synonyms": [
      {
        "category": "gene_family",
        "source": "nferx.curated",
        "token": "egfr",
        "score": 1,
        "distance": 1
      }
    ],
    "spellings": [
      {
        "source": "lexical",
        "token": "egfr",
        "score": 1
      },
      {
        "source": "spell_check",
        "token": "egfp",
        "score": 0.8
      }
    ],
    "related": [],
    "acronyms": [
      {
        "source": "lexical",
        "token": "epidermal_growth_factor_receptor",
        "score": 147443
      }
    ]
  },
  "success": true
}

```
##### Description about the fields.
###### Synonyms: 
Which we consider from the Synonyms service 

Ref Link: https://synonyms.nferx.com/api/synonyms/v1/get_synonyms?token=imatinib&synm_whitelist_source=nferx.curated

```json 
      {
        "category": "gene_family",
        "source": "nferx.curated",
        "token": "egfr",
        "score": 1,
        "distance": 1
      }
```

- Category: Provides info about the entity type.
- Source: Gives the info about the source from where the synonym is considered.
- Score: The score here is updated ourselves based upon the reliability of the source considered.
- Distance: It is the cosine distance between the queried token and the synonym variant.

###### Spellings:

```json
      {
        "source": "lexical",
        "token": "egfr",
        "score": 1
      },
      {
        "source": "spell_check",
        "token": "egfp",
        "score": 0.8
      }
```
If the source is lexical, 
- Score: It represents the score of the variant from the Ajit's lexical service.

If the source is spell_check, 
- Score: It represents the score of the variant given by the Elastic Search which will be based upon the relevance. 

###### Acronyms: (which we consider from the Ajit's acronym service)
```json
      {
        "source": "lexical",
        "token": "epidermal_growth_factor_receptor",
        "score": 147443
      }

```
- Score: It represents the total occurrence of this acronym in the input during the acronyms gen.
Generally, vocab.txt will be the input.

###### Related:
- This is for the future purpose to add more variants. For now, we can ignore this.
## get_vocab_prefix_matches

#### Supports: GET and POST request

#### GET request:
Ref: 
- https://staging.nferx.com/api/get_vocab_prefix_matches?query=imatinib
- https://staging.nferx.com/api/get_vocab_prefix_matches?query=ima&n=2
- https://staging.nferx.com/api/get_vocab_prefix_matches?query=ima&weight_magnitude=100
- https://staging.nferx.com/api/get_vocab_prefix_matches?query=ima&weight_occurrences=100000
- https://staging.nferx.com/api/get_vocab_prefix_matches?query=ima&mag_base=2

#### Positional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| query | String | provide the word to get prefix for it eg. ima gives the image as its prefix |

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| n | Integer | specifies the number of results to be shown |
| weight_magnitude | Integer | eg. 100 |
| weight_occurrences | Integer | eg. 1000 |
| mag_base | Float | eg. 2 |

#### Brief:
Returns prefix matches for the input query
```json
{
  "result": [
    {
      "index": 469,
      "magnitude": 4.7577271461,
      "word": "cancer",
      "occurrences": 52722458,
      "rebased_magnitude": 0.5689165137
    },
    {
      "index": 4269,
      "magnitude": 4.8490533829,
      "word": "cancers",
      "occurrences": 4368019,
      "rebased_magnitude": 0.5408172686
    },
    {
      "index": 10149,
      "magnitude": 4.6393384933,
      "word": "cancer_cells",
      "occurrences": 1178290,
      "rebased_magnitude": 0.6100021466
    }
  ],
  "success": true
}
```
# Source APIs

## get_sources

#### Supports: GET and POST request

#### GET request:
Ref: https://staging.nferx.com/api/get_sources

#### Brief:
- Provides the information of all the sources available.
```json
{
  "result": [
    {
      "source_id": "corpus",
      "count": 96748246,
      "source_name": "Core Corpus"
    },
    {
      "source_id": "pubmed",
      "count": 34503359,
      "source_name": "PubMed"
    },
    {
      "source_id": "grants_and_arxivs",
      "count": 3151257,
      "source_name": "Grants & Preprints"
    },
    {
      "source_id": "clinicaltrials",
      "count": 262674,
      "source_name": "Clinical Trials"
    },
    {
      "source_id": "sec",
      "count": 735592,
      "source_name": "SEC"
    },
    {
      "source_id": "uspto",
      "count": 11551356,
      "source_name": "Patents & Applications"
    },
    {
      "source_id": "uspto_grants",
      "count": 6640962,
      "source_name": "Patents Granted"
    },
    {
      "source_id": "uspto_filed",
      "count": 4910394,
      "source_name": "Patent Applications"
    },
    {
      "source_id": "media",
      "count": 4682062,
      "source_name": "Media Corpus"
    },
    {
      "source_id": "media_update",
      "count": 4882201,
      "source_name": "Media Corpus Update"
    },
    {
      "source_id": "diagnostics",
      "count": 8372001,
      "source_name": "Devices & Diagnostics"
    },
    {
      "source_id": "fda_cdc",
      "count": 1590561,
      "source_name": "FDA + CDC"
    },
    {
      "source_id": "wiki",
      "count": 5820423,
      "source_name": "Wikipedia"
    },
    {
      "source_id": "blogs",
      "count": 72626,
      "source_name": "Blogs & Conferences"
    },
    {
      "source_id": "pdb",
      "count": 135777,
      "source_name": "PDB Corpus"
    },
    {
      "source_id": "doaj",
      "count": 2809658,
      "source_name": "DOAJ"
    },
    {
      "source_id": "companies_corpus",
      "count": 1229788,
      "source_name": "Companies"
    },
    {
      "source_id": "cui2vec_500",
      "count": 0,
      "source_name": "Cui2vec 500"
    },
    {
      "source_id": "cui2vec_300",
      "count": 0,
      "source_name": "Cui2vec 300"
    },
    {
      "source_id": "clinical_case_reports",
      "count": 570092,
      "source_name": "Clinical Case Reports"
    },
    {
      "source_id": "clinical_case_reports_pubmed",
      "count": 531127,
      "source_name": "Clinical Case Reports PubMed"
    },
    {
      "source_id": "clinical_case_reports_others",
      "count": 38965,
      "source_name": "Clinical Case Reports Others"
    },
    {
      "source_id": "bookshelf",
      "count": 104724,
      "source_name": "Bookshelf"
    }
  ],
  "success": true
}
```

## get_subsources

#### Supports: GET and POST request

#### GET request:
Ref: 
- https://staging.nferx.com/api/get_subsources
- https://staging.nferx.com/api/get_subsources?server=media

#### Optional arguments
|  Input argument | Type | Description |
| ------------- | ------------- | ---- |
| server | String | Specifies the source to be queried for the tokens (eg. pubmed)|

#### Brief:
- Provides all the sub sources.
```json
    {
  "result": {
    "wiki": [
      "wikipedia",
      "wikidoc"
    ],
    "grants_and_arxivs": [
      "biorxiv",
      "exporter",
      "arxiv",
      "grants"
    ],
    "uspto_filed": [
      "patent_filed"
    ]
  }
}

```
## get_adagram_server_urls

#### Supports: GET and POST request

#### Get request
Ref: https://staging.nferx.com/api/get_adagram_server_urls

#### Brief:
- To get the urls of available adagram servers
```json
{
    "result": [
        "http://n9-r1.w2v.servers.nferx.com:10001",
        "http://n9-r2.w2v.servers.nferx.com:10001",
    ],
    "success": true,
}
```

## list_adagram_servers

#### Supports: GET and POST request

#### GET request:
Ref: https://staging.nferx.com/api/list_adagram_servers

#### Brief:
- To get the versions of adagram servers available .
```json
{
  "result": [
    "20170221",
    "20170221"
  ],
  "success": true
}
```

## adjacency_gen

#### Supports: Only POST request
Ref: https://staging.nferx.com/api/adjacency_gen?query=imatinb&job_name=kumar_testing1234567

#### Arguments:
|   Input argument |  type  | Description | 
|------------------|--------|-------------|
|   query          | String | Takes token | 
|   job_name       | String | Provide jobname to uniquely identify the job| 


#### Brief:
- To create new corpora and adjacency run dynamically

```
{
result: {
status: "ready",
query: "imatinb",
dt_created: "2019-01-31T10:23:43.341169",
job_id: "081bd4e1436af32c1a376a13a7cca939"
},
success: true
}
```