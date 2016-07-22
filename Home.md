# Straas Documentation

## AccountService

* [Create Token](accountservice/create_token.markdown)

## AdBanner

* [Create an Ad Banner](adbanner/create_an_ad_banner.markdown)
* [Delete an Ad Banner](adbanner/delete_an_ad_banner.markdown)
* [Get Ad Banners](adbanner/get_ad_banners.markdown)
* [Get Ad Banners for editors](adbanner/get_ad_banners_for_editors.markdown)
* [Get an Ad Banner](adbanner/get_an_ad_banner.markdown)
* [Get an Ad Banner for editors](adbanner/get_an_ad_banner_for_editors.markdown)
* [Update an Ad Banner](adbanner/update_an_ad_banner.markdown)

## AdTag

* [Create an Ad Tag](adtag/create_an_ad_tag.markdown)
* [Delete an Ad Tag](adtag/delete_an_ad_tag.markdown)
* [Get Ad Tags](adtag/get_ad_tags.markdown)
* [Return an Ad Tag](adtag/return_an_ad_tag.markdown)
* [Update an Ad Tag](adtag/update_an_ad_tag.markdown)

## Cateogry

* [Get Categories](cateogry/get_categories.markdown)

## Editor

* [Create a token](editor/create_a_token.markdown)

## Live

* [Get Live Details](live/get_live_details.markdown)
* [Get Lives](live/get_lives.markdown)

## Member

* [Create New Member](member/create_new_member.markdown)
* [Get Member Information](member/get_member_information.markdown)

## MemberToken

* [Create Member Token](membertoken/create_member_token.markdown)

## MonetizationRules

##Paywall: Monetization Rules
 Please note the concept of `monetization_rules` is different from the concept of `video` and `playlist`. Each video or playlist asset may own multiple `monetization_rules` to support flexible monetization strategy.  StraaS paywall system provides a variety of video asset monetization strategies, from time limited package, such as 3-days rental, 7-days rental, subscription model which automatically renew the package, etc.

* [Get Monetization Rules](monetizationrules/get_monetization_rules.markdown)

## Order

### Before Create Payment

  Before starting a payment, you must:

  1. Register a payment gateway account such as pay2go.
  2. Enable the monetization module.
  3. Enter the StraaS CMS (Content Management System) and setup the payment gateway information (i.e. __key__ and __secret__).
  4. Setup the monetization for your assets.

  Now the monetization rules are available by [`GET /api/v1/account/monetization_rules`](#monetizationrules-get-monetization-rules).

  
### How to Begin Payment

  The payment procedure is divided into 2 parts.
  The first part is the communication between a client device (denoted as CILENT in the following section), which is your customer from browser or mobile App, and your server (denoted as SERVER in the following section).
  The second part is between SERVER and your StraaS CMS (denoted as CMS in following section).
  
  1. [CLIENT <-> SERVER] CLIENT invokes payment procedure through UI
     * e.g. An User clicks the purchase button in the web page and then send a request to SERVER to create an order.

  2. [SERVER <-> CMS] Create an order
     * After SERVER received CLIENT's request, SERVER creates an order by the [`API POST /api/v1/account/orders`](#order-create-order) with the monetization rule.
     * Note that:
       * The `return_url` should be provided in the API request by SERVER.
       * The `redirect_url` is provided in the API response by CMS.
  3. [CLIENT <-> SERVER] redirect user to the payment page
     * After SERVER received the response from CMS, SERVER MUST redirect CLIENT to `redirect_rul` provided by CMS (Http status 302).
     * All the transaction and data model will be handled in the page of `redirect_url`.
  4. After the transaction is accomplished, CLIENT will be redirected to the `return_url` provided by SERVER, and the whole procedure is accomplished.

  

* [Create Order](order/create_order.markdown)
* [Get Order](order/get_order.markdown)
* [Get Orders](order/get_orders.markdown)

## Playlist

* [Get Playlist Details](playlist/get_playlist_details.markdown)
* [Get Playlist Details for End Users](playlist/get_playlist_details_for_end_users.markdown)
* [Get Playlists](playlist/get_playlists.markdown)

## Video

* [Get Video Details](video/get_video_details.markdown)
* [Get Video Details for End Users](video/get_video_details_for_end_users.markdown)
* [Get Videos](video/get_videos.markdown)

# AccountService API

## Create Token

### POST /api/v1/service/token

Create an account service token.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| uid | Application uid | true |  |
| secret | Application secret | true |  |
| type | Please use account_service to get an account token for account APIs. {account_service, internal_service} | true |  |


### Response Fields

Name : token
Description : JSON Web Token. A token can be alive in 24 hours. After it is expired or invalid, you have to get a new one.

### Request

#### Headers

<pre>Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>POST /api/v1/service/token</pre>

#### Body

<pre>{"uid":"tester","secret":"secret","type":"account_service"}</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 133
ETag: W/&quot;1cba11ac1c5d220d1ad6e8ec6e5523c5&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 6da82376-a2a3-4aef-a046-b94c9da96fba
X-Runtime: 0.604242</pre>

#### Status

<pre>201 Created</pre>

#### Body

<pre>{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjQzLCJleHAiOjE0Njg5ODYwODd9.TiUcol4kRTqVJHkICb8JlcE4NXX_9o5EG30UBl7nRyA"
}</pre>

# AdBanner API

## Get Ad Banners

### GET /api/v1/account/ad_banners

Return a list of ad_banners of current account.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| page | Page of results to fetch. | false |  |
| per_page | Number of results to return per page. | false |  |


### Response Fields

Name : id
Description : Ad banner id

Name : name
Description : Ad banner name

Name : url
Description : Ad banner image url.

Name : link
Description : Ad banner link

Name : created_at
Description : Ad banner create time

Name : updated_at
Description : Ad banner update time

Name : error
Description : Error

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjQ0LCJleHAiOjE0Njg5ODYwODd9.VVkE8zdmD71N4D2ttqv03tuC21R9M8H_1vF9nE39l8k
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/ad_banners</pre>

### Response

#### Headers

<pre>Total: 1
Per-Page: 10
Content-Type: application/json
Content-Length: 195
ETag: W/&quot;733f011c7128be7a503b276d7b3938fc&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: a0366d7e-696d-4564-8426-f6f69ad0c54c
X-Runtime: 0.009552</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>[
  {
    "id": 17,
    "account_id": "straas-dev-2",
    "name": "ad-banner-1",
    "image": {
      "url": null
    },
    "link": "http://douglasoconnell.io/lilyan",
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  }
]</pre>

## Get an Ad Banner

### GET /api/v1/account/ad_banners/:id

Return an ad_banner of current account.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | Ad Banner id | true |  |


### Response Fields

Name : id
Description : Ad banner id

Name : account_id
Description : Ad banner account Id

Name : name
Description : Ad banner name

Name : url
Description : Ad banner image url.

Name : link
Description : Ad banner link

Name : created_at
Description : Ad banner create time

Name : updated_at
Description : Ad banner update time

Name : error
Description : Error

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjQ1LCJleHAiOjE0Njg5ODYwODd9.ohDoRKYiea4nzOEIHor2ujsMC7Uu792FWFkKXihb7q4
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/ad_banners/18</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 194
ETag: W/&quot;a0d2ac2f99f5651be0509eb8099cd311&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 176bc505-eb4d-4d3b-86a2-6a19b4c225c5
X-Runtime: 0.006920</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>{
  "id": 18,
  "account_id": "straas-dev-3",
  "name": "ad-banner-2",
  "image": {
    "url": null
  },
  "link": "http://murazik.info/eve.bashirian",
  "created_at": "2016-07-19T03:41:27Z",
  "updated_at": "2016-07-19T03:41:27Z"
}</pre>

# Cateogry API

## Get Categories

### GET /api/v1/account/categories

Get the video categories.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| page | Page of results to fetch | false |  |
| per_page | Number of results to return per page | false |  |


### Response Fields

Name : id
Description : Category id

Name : default
Description : This category is a default category if this field is true. Every account has a default category.

Name : name
Description : Category name

Name : description
Description : Category description

Name : videos_count
Description : The number of videos which is contained in the category

Name : parent_id
Description : The id of the category which contains this category. If this category has no parent_id, then it is not a subcategory.

Name : created_at
Description : Timestamp the category is created at

Name : updated_at
Description : Timestamp the category is updated at

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjQ2LCJleHAiOjE0Njg5ODYwODd9.C1EHZ3xN7Ka81WnOmbXOz2fZQcqgkwTrq07X8LIpksg
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/categories?page=2&amp;per_page=5</pre>

#### Query Parameters

<pre>page: 2
per_page: 5</pre>

### Response

#### Headers

<pre>Link: &lt;http://example.org/api/v1/account/categories?page=1&amp;per_page=5&gt;; rel=&quot;first&quot;, &lt;http://example.org/api/v1/account/categories?page=1&amp;per_page=5&gt;; rel=&quot;prev&quot;, &lt;http://example.org/api/v1/account/categories?page=5&amp;per_page=5&gt;; rel=&quot;last&quot;, &lt;http://example.org/api/v1/account/categories?page=3&amp;per_page=5&gt;; rel=&quot;next&quot;
Total: 21
Per-Page: 5
Content-Type: application/json
Content-Length: 1147
ETag: W/&quot;f3a3ddb37dc2c0a9e7a26a3afb70ddc8&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 40dcc9a6-cef6-42b4-8a83-2dcc5cd14d80
X-Runtime: 0.008007</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>[
  {
    "id": 157,
    "default": false,
    "name": "category-5",
    "description": "Ipsam quasi dolor quia dolorem dignissimos earum fugiat.",
    "videos_count": 1,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  },
  {
    "id": 158,
    "default": false,
    "name": "category-6",
    "description": "Voluptatem qui sapiente exercitationem modi.",
    "videos_count": 1,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  },
  {
    "id": 159,
    "default": false,
    "name": "category-7",
    "description": "Rerum labore autem odio quae quasi.",
    "videos_count": 1,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  },
  {
    "id": 160,
    "default": false,
    "name": "category-8",
    "description": "Molestiae repudiandae error nihil quia.",
    "videos_count": 1,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  },
  {
    "id": 161,
    "default": false,
    "name": "category-9",
    "description": "Neque aut doloribus eveniet dolore labore.",
    "videos_count": 1,
    "lives_count": 0,
    "parent_id": null,
    "created_at": "2016-07-19T03:41:27Z",
    "updated_at": "2016-07-19T03:41:27Z"
  }
]</pre>

# Live API

## Get Live Details

### GET /api/v1/account/lives/:id

Get the live details.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | The live id | true |  |


### Response Fields

Name : id
Description : live id

Name : account_id
Description : 

Name : title
Description : 

Name : synopsis
Description : 

Name : listed
Description : 

Name : available
Description : 

Name : highest_resolution
Description : 

Name : full_hd_enabled
Description : 

Name : embed_url
Description : 

Name : poster_url
Description : 

Name : cover_url
Description :  cover url

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : id
Description : 

Name : custom
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : current
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : poster_type
Description : Thumbnail set poster type

Name : thumbnail_urls
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : update_at
Description : Thumbnail set update at

Name : id
Description : Category id

Name : default
Description : 

Name : name
Description : 

Name : description
Description : 

Name : videos_count
Description : 

Name : parent_id
Description : 

Name : created_at
Description : 

Name : updated_at
Description : 

Name : id
Description : ad tag id

Name : name
Description : 

Name : url
Description : 

Name : default
Description : 

Name : created_at
Description : 

Name : updated_at
Description : 

Name : user
Description : user item

Name : videos
Description : related live vod video items

Name : created_at
Description : 

Name : updated_at
Description : 

## Get Lives

### GET /api/v1/account/lives

Get the live list.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| page | Page of results to fetch | false |  |
| per_page | Number of results to return per page | false |  |


### Response Fields

Name : id
Description : live id

Name : account_id
Description : 

Name : title
Description : 

Name : synopsis
Description : 

Name : listed
Description : 

Name : available
Description : 

Name : highest_resolution
Description : 

Name : full_hd_enabled
Description : 

Name : embed_url
Description : 

Name : poster_url
Description : 

Name : cover_url
Description :  cover url

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : id
Description : 

Name : custom
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : current
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : poster_type
Description : Thumbnail set poster type

Name : thumbnail_urls
Description : 

Name : _720x405
Description : 

Name : _480x270
Description : 

Name : _128x72
Description : 

Name : update_at
Description : Thumbnail set update at

Name : id
Description : Category id

Name : default
Description : 

Name : name
Description : 

Name : description
Description : 

Name : videos_count
Description : 

Name : parent_id
Description : 

Name : created_at
Description : 

Name : updated_at
Description : 

Name : id
Description : ad tag id

Name : name
Description : 

Name : url
Description : 

Name : default
Description : 

Name : created_at
Description : 

Name : updated_at
Description : 

Name : user
Description : user item

Name : videos
Description : related live vod video items

Name : created_at
Description : 

Name : updated_at
Description : 

# Member API

## Create New Member

### POST /api/v1/account/members

Create a new member. This API is used to create a cms user when your member sign up completely.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | Your member&#39;s id | true |  |
| email | Your member&#39;s email | true |  |


### Response Fields

Name : id
Description : Your member&#39;s id

Name : email
Description : Your member&#39; email

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjUwLCJleHAiOjE0Njg5ODYwODd9.7BrfQuAiy5jLpAYxGalXMqomBCy22yrsT8xkKZNCV44
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>POST /api/v1/account/members</pre>

#### Body

<pre>{"id":"cp_member","email":"cp_member@gamil.com"}</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 48
ETag: W/&quot;c3d946b869a989576f7bfd17eba545e7&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: cb427f45-ec34-4011-8a0f-7acb88895dcc
X-Runtime: 0.006251</pre>

#### Status

<pre>201 Created</pre>

#### Body

<pre>{
  "id": "cp_member",
  "email": "cp_member@gmail.com"
}</pre>


## Get Member Information

### GET /api/v1/account/members/:id

Get the member information.

### Parameters

| Name | Description | Required | Scope |
|------|-------------|----------|-------|
| id | The member id | true |  |


### Response Fields

Name : id
Description : Your member&#39;s id

Name : email
Description : Your member&#39;s email

Name : membership
Description : Indicates this member has which membership. If the member has subscribed, his has a vip membership.  {vip, free}

### Request

#### Headers

<pre>Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjQ5LCJleHAiOjE0Njg5ODYwODd9.Y65rY6Dp2GhoDpTn0PKdSjncSgSoNURYC-pL5gLbNPU
Content-Type: application/json
Host: example.org
Cookie: </pre>

#### Route

<pre>GET /api/v1/account/members/cp_member</pre>

### Response

#### Headers

<pre>Content-Type: application/json
Content-Length: 67
ETag: W/&quot;4a48e62977a40df788e88a34e1c3fa0e&quot;
Cache-Control: max-age=0, private, must-revalidate
X-Request-Id: 00103291-7353-4f0c-8fb6-264de7dc65cb
X-Runtime: 0.004502</pre>

#### Status

<pre>200 OK</pre>

#### Body

<pre>{
  "id": "cp_member",
  "email": "cp_member@gamil.com",
  "membership": "vip"
}</pre>
