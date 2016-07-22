# Straas API Documentation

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

