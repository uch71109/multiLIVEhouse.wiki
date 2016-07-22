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
