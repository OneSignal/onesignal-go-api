# BasicNotification

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IncludedSegments** | Pointer to **[]string** | The segment names you want to target. Users in these segments will receive a notification. This targeting parameter is only compatible with excluded_segments. Example: [\&quot;Active Users\&quot;, \&quot;Inactive Users\&quot;] &#x60;\&quot;All\&quot;&#x60; is a shorthand for every subscribed user: if the array includes the string &#x60;\&quot;All\&quot;&#x60; and the app has no segment actually named &#x60;All&#x60;, it targets all subscribers instead of a literal segment lookup.  | [optional] 
**ExcludedSegments** | Pointer to **[]string** | Segment that will be excluded when sending. Users in these segments will not receive a notification, even if they were included in included_segments. This targeting parameter is only compatible with included_segments. Example: [\&quot;Active Users\&quot;, \&quot;Inactive Users\&quot;]  | [optional] 
**IncludeSubscriptionIds** | Pointer to **[]string** | Specific subscription ids to send your notification to. _Does not require API Auth Key._ Not compatible with any other targeting parameters. Example: [\&quot;1dd608f2-c6a1-11e3-851d-000c2940e62c\&quot;] Limit of 2,000 entries per REST API call  | [optional] 
**IncludeEmailTokens** | Pointer to **[]string** | Deprecated alias for &#x60;email_to&#x60;. Target specific email addresses. If an email does not correspond to an existing user, a new user will be created. Example: nick@catfac.ts. Limit of 2,000 entries per REST API call. Prefer &#x60;email_to&#x60; in new integrations.  | [optional] 
**EmailTo** | Pointer to **[]string** | Recommended for Sending Emails - Target specific email addresses. If an email does not correspond to an existing user, a new user will be created. Example: nick@catfac.ts. Limit of 2,000 entries per REST API call. Supersedes the deprecated &#x60;include_email_tokens&#x60; field.  | [optional] 
**IncludePhoneNumbers** | Pointer to **[]string** | Recommended for Sending SMS - Target specific phone numbers. The phone number should be in the E.164 format. Phone number should be an existing subscriber on OneSignal. Refer our docs to learn how to add phone numbers to OneSignal. Example phone number: +1999999999 Limit of 2,000 entries per REST API call  | [optional] 
**IncludeIosTokens** | Pointer to **[]string** | Not Recommended: Please consider using include_subscription_ids or include_aliases instead. Target using iOS device tokens. Warning: Only works with Production tokens. All non-alphanumeric characters must be removed from each token. If a token does not correspond to an existing user, a new user will be created. Example: ce777617da7f548fe7a9ab6febb56cf39fba6d38203... Limit of 2,000 entries per REST API call  | [optional] 
**IncludeWpWnsUris** | Pointer to **[]string** | Not Recommended: Please consider using include_subscription_ids or include_aliases instead. Target using Windows URIs. If a token does not correspond to an existing user, a new user will be created. Example: http://s.notify.live.net/u/1/bn1/HmQAAACPaLDr-... Limit of 2,000 entries per REST API call  | [optional] 
**IncludeAmazonRegIds** | Pointer to **[]string** | Not Recommended: Please consider using include_subscription_ids or include_aliases instead. Target using Amazon ADM registration IDs. If a token does not correspond to an existing user, a new user will be created. Example: amzn1.adm-registration.v1.XpvSSUk0Rc3hTVVV... Limit of 2,000 entries per REST API call  | [optional] 
**IncludeChromeRegIds** | Pointer to **[]string** | Not Recommended: Please consider using include_subscription_ids or include_aliases instead. Target using Chrome App registration IDs. If a token does not correspond to an existing user, a new user will be created. Example: APA91bEeiUeSukAAUdnw3O2RB45FWlSpgJ7Ji_... Limit of 2,000 entries per REST API call  | [optional] 
**IncludeChromeWebRegIds** | Pointer to **[]string** | Not Recommended: Please consider using include_subscription_ids or include_aliases instead. Target using Chrome Web Push registration IDs. If a token does not correspond to an existing user, a new user will be created. Example: APA91bEeiUeSukAAUdnw3O2RB45FWlSpgJ7Ji_... Limit of 2,000 entries per REST API call  | [optional] 
**IncludeAndroidRegIds** | Pointer to **[]string** | Not Recommended: Please consider using include_subscription_ids or include_aliases instead. Target using Android device registration IDs. If a token does not correspond to an existing user, a new user will be created. Example: APA91bEeiUeSukAAUdnw3O2RB45FWlSpgJ7Ji_... Limit of 2,000 entries per REST API call  | [optional] 
**IncludeAliases** | Pointer to **map[string][]string** | Target specific users by aliases assigned via API. An alias can be an external_id, onesignal_id, or a custom alias. Accepts an object where keys are alias labels and values are arrays of alias IDs to include Example usage: { \&quot;external_id\&quot;: [\&quot;exId1\&quot;, \&quot;extId2\&quot;], \&quot;internal_label\&quot;: [\&quot;id1\&quot;, \&quot;id2\&quot;] } Keys must match API spellings exactly (for example the label for External ID is the string &#x60;external_id&#x60;; arbitrary keys such as camelCase variants are not aliases and may yield no recipients). Not compatible with any other targeting parameters. REQUIRED: REST API Key Authentication Limit of 2,000 entries per REST API call Note: If targeting push, email, or sms subscribers with same ids, use with target_channel to indicate you are sending a push or email or sms. | [optional] 
**TargetChannel** | Pointer to **string** |  | [optional] 
**Id** | Pointer to **string** |  | [optional] 
**Value** | Pointer to **int32** |  | [optional] [readonly] 
**Name** | Pointer to **NullableString** | Required for SMS Messages. An identifier for tracking message within the OneSignal dashboard or export analytics. Not shown to end user. | [optional] 
**Aggregation** | Pointer to **string** |  | [optional] [readonly] 
**IsIos** | Pointer to **NullableBool** | Indicates whether to send to all devices registered under your app&#39;s Apple iOS platform. | [optional] 
**IsAndroid** | Pointer to **NullableBool** | Indicates whether to send to all devices registered under your app&#39;s Google Android platform. | [optional] 
**IsHuawei** | Pointer to **NullableBool** | Indicates whether to send to all devices registered under your app&#39;s Huawei Android platform. | [optional] 
**IsAnyWeb** | Pointer to **NullableBool** | Indicates whether to send to all subscribed web browser users, including Chrome, Firefox, and Safari. You may use this instead as a combined flag instead of separately enabling isChromeWeb, isFirefox, and isSafari, though the three options are equivalent to this one.  | [optional] 
**IsChromeWeb** | Pointer to **NullableBool** | Indicates whether to send to all Google Chrome, Chrome on Android, and Mozilla Firefox users registered under your Chrome &amp; Firefox web push platform. | [optional] 
**IsFirefox** | Pointer to **NullableBool** | Indicates whether to send to all Mozilla Firefox desktop users registered under your Firefox web push platform. | [optional] 
**IsSafari** | Pointer to **NullableBool** | Does not support iOS Safari. Indicates whether to send to all Apple&#39;s Safari desktop users registered under your Safari web push platform. Read more iOS Safari | [optional] 
**IsWPWNS** | Pointer to **NullableBool** | Indicates whether to send to all devices registered under your app&#39;s Windows platform. | [optional] 
**IsAdm** | Pointer to **NullableBool** | Indicates whether to send to all devices registered under your app&#39;s Amazon Fire platform. | [optional] 
**IsChrome** | Pointer to **NullableBool** | This flag is not used for web push Please see isChromeWeb for sending to web push users. This flag only applies to Google Chrome Apps &amp; Extensions. Indicates whether to send to all devices registered under your app&#39;s Google Chrome Apps &amp; Extension platform.  | [optional] 
**AppId** | **string** | Required: Your OneSignal Application ID, which can be found in Keys &amp; IDs. It is a UUID and looks similar to 8250eaf6-1a58-489e-b136-7c74a864b434.  | 
**ExternalId** | Pointer to **NullableString** | This field does **not** target users by their External ID. To send to External IDs, use &#x60;include_aliases&#x60; with the label &#x60;external_id&#x60; plus &#x60;target_channel&#x60; as documented for alias-based targeting.  [DEPRECATED] Correlation and idempotency key. A request received with this parameter will first look for another notification with the same external_id. If one exists, a notification will not be sent, and result of the previous operation will instead be returned. Therefore, if you plan on using this feature, it&#39;s important to use a good source of randomness to generate the UUID passed here. This key is only idempotent for 30 days. After 30 days, the notification could be removed from our system and a notification with the same external_id will be sent again.   See Idempotent Notification Requests for more details writeOnly: true  | [optional] 
**IdempotencyKey** | Pointer to **NullableString** | Correlation and idempotency key. A request received with this parameter will first look for another notification with the same idempotency key. If one exists, a notification will not be sent, and result of the previous operation will instead be returned. Therefore, if you plan on using this feature, it&#39;s important to use a good source of randomness to generate the UUID passed here. This key is only idempotent for 30 days. After 30 days, the notification could be removed from our system and a notification with the same idempotency key will be sent again.   See Idempotent Notification Requests for more details writeOnly: true  | [optional] 
**Contents** | Pointer to [**NullableLanguageStringMap**](LanguageStringMap.md) |  | [optional] 
**Headings** | Pointer to [**NullableLanguageStringMap**](LanguageStringMap.md) |  | [optional] 
**Subtitle** | Pointer to [**NullableLanguageStringMap**](LanguageStringMap.md) |  | [optional] 
**Data** | Pointer to **map[string]interface{}** | Channel: Push Notifications Platform: Huawei A custom map of data that is passed back to your app. Same as using Additional Data within the dashboard. Can use up to 2048 bytes of data. Example: {\&quot;abc\&quot;: 123, \&quot;foo\&quot;: \&quot;bar\&quot;, \&quot;event_performed\&quot;: true, \&quot;amount\&quot;: 12.1}  | [optional] 
**HuaweiMsgType** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei Use \&quot;data\&quot; or \&quot;message\&quot; depending on the type of notification you are sending. More details in Data &amp; Background Notifications.  | [optional] 
**Url** | Pointer to **NullableString** | Channel: Push Notifications Platform: All The URL to open in the browser when a user clicks on the notification. Note: iOS needs https or updated NSAppTransportSecurity in plist This field supports inline substitutions. Omit if including web_url or app_url Example: https://onesignal.com  | [optional] 
**WebUrl** | Pointer to **NullableString** | Channel: Push Notifications Platform: All Browsers Same as url but only sent to web push platforms. Including Chrome, Firefox, Safari, Opera, etc. Example: https://onesignal.com  | [optional] 
**AppUrl** | Pointer to **NullableString** | Channel: Push Notifications Platform: All Browsers Same as url but only sent to web push platforms. Including iOS, Android, macOS, Windows, ChromeApps, etc. Example: https://onesignal.com  | [optional] 
**IosAttachments** | Pointer to **map[string]interface{}** | Channel: Push Notifications Platform: iOS 10+ Adds media attachments to notifications. Set as JSON object, key as a media id of your choice and the value as a valid local filename or URL. User must press and hold on the notification to view. Do not set mutable_content to download attachments. The OneSignal SDK does this automatically Example: {\&quot;id1\&quot;: \&quot;https://domain.com/image.jpg\&quot;}  | [optional] 
**TemplateId** | Pointer to **NullableString** | Channel: Push Notifications Platform: All Use a template you setup on our dashboard. The template_id is the UUID found in the URL when viewing a template on our dashboard. Example: be4a8044-bbd6-11e4-a581-000c2940e62c  | [optional] 
**ContentAvailable** | Pointer to **NullableBool** | Channel: Push Notifications Platform: iOS Sending true wakes your app from background to run custom native code (Apple interprets this as content-available&#x3D;1). Note: Not applicable if the app is in the \&quot;force-quit\&quot; state (i.e app was swiped away). Omit the contents field to prevent displaying a visible notification.  | [optional] 
**MutableContent** | Pointer to **bool** | Channel: Push Notifications Platform: iOS 10+ Always defaults to true and cannot be turned off. Allows tracking of notification receives and changing of the notification content in your app before it is displayed. Triggers didReceive(_:withContentHandler:) on your UNNotificationServiceExtension.  | [optional] 
**TargetContentIdentifier** | Pointer to **NullableString** | Channel: Push Notifications Platform: iOS 13+ Use to target a specific experience in your App Clip, or to target your notification to a specific window in a multi-scene App.  | [optional] 
**BigPicture** | Pointer to **NullableString** | Channel: Push Notifications Platform: Android Picture to display in the expanded view. Can be a drawable resource name or a URL.  | [optional] 
**GlobalImage** | Pointer to **NullableString** | Channel: Push Notifications Platform: All Picture to display on all platforms that support it. Must be a URL to an image file. Platform-specific picture fields (big_picture, huawei_big_picture, adm_big_picture, chrome_web_image, ios_attachments, firefox_icon) take precedence over this value when set.  | [optional] 
**HuaweiBigPicture** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei Picture to display in the expanded view. Can be a drawable resource name or a URL.  | [optional] 
**AdmBigPicture** | Pointer to **NullableString** | Channel: Push Notifications Platform: Amazon Picture to display in the expanded view. Can be a drawable resource name or a URL.  | [optional] 
**ChromeBigPicture** | Pointer to **NullableString** | Channel: Push Notifications Platform: ChromeApp Large picture to display below the notification text. Must be a local URL.  | [optional] 
**ChromeWebImage** | Pointer to **NullableString** | Channel: Push Notifications Platform: Chrome 56+ Sets the web push notification&#39;s large image to be shown below the notification&#39;s title and text. Please see Web Push Notification Icons.  | [optional] 
**Buttons** | Pointer to [**[]Button**](Button.md) | Channel: Push Notifications Platform: iOS 8.0+, Android 4.1+, and derivatives like Amazon Buttons to add to the notification. Icon only works for Android. Buttons show in reverse order of array position i.e. Last item in array shows as first button on device. Example: [{\&quot;id\&quot;: \&quot;id2\&quot;, \&quot;text\&quot;: \&quot;second button\&quot;, \&quot;icon\&quot;: \&quot;ic_menu_share\&quot;}, {\&quot;id\&quot;: \&quot;id1\&quot;, \&quot;text\&quot;: \&quot;first button\&quot;, \&quot;icon\&quot;: \&quot;ic_menu_send\&quot;}]  | [optional] 
**WebButtons** | Pointer to [**[]WebButton**](WebButton.md) | Channel: Push Notifications Platform: Chrome 48+ Add action buttons to the notification. The id field is required. Example: [{\&quot;id\&quot;: \&quot;like-button\&quot;, \&quot;text\&quot;: \&quot;Like\&quot;, \&quot;icon\&quot;: \&quot;http://i.imgur.com/N8SN8ZS.png\&quot;, \&quot;url\&quot;: \&quot;https://yoursite.com\&quot;}, {\&quot;id\&quot;: \&quot;read-more-button\&quot;, \&quot;text\&quot;: \&quot;Read more\&quot;, \&quot;icon\&quot;: \&quot;http://i.imgur.com/MIxJp1L.png\&quot;, \&quot;url\&quot;: \&quot;https://yoursite.com\&quot;}]  | [optional] 
**IosCategory** | Pointer to **NullableString** | Channel: Push Notifications Platform: iOS Category APS payload, use with registerUserNotificationSettings:categories in your Objective-C / Swift code. Example: calendar category which contains actions like accept and decline iOS 10+ This will trigger your UNNotificationContentExtension whose ID matches this category.  | [optional] 
**AndroidChannelId** | Pointer to **NullableString** | Channel: Push Notifications Platform: Android The Android Oreo Notification Category to send the notification under. See the Category documentation on creating one and getting it&#39;s id.  | [optional] 
**HuaweiChannelId** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei The Android Oreo Notification Category to send the notification under. See the Category documentation on creating one and getting it&#39;s id.  | [optional] 
**ExistingAndroidChannelId** | Pointer to **NullableString** | Channel: Push Notifications Platform: Android Use this if you have client side Android Oreo Channels you have already defined in your app with code.  | [optional] 
**HuaweiExistingChannelId** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei Use this if you have client side Android Oreo Channels you have already defined in your app with code.  | [optional] 
**AndroidBackgroundLayout** | Pointer to [**BasicNotificationAllOfAndroidBackgroundLayout**](BasicNotificationAllOfAndroidBackgroundLayout.md) |  | [optional] 
**SmallIcon** | Pointer to **NullableString** | Channel: Push Notifications Platform: Android Icon shown in the status bar and on the top left of the notification. If not set a bell icon will be used or ic_stat_onesignal_default if you have set this resource name. See: How to create small icons  | [optional] 
**HuaweiSmallIcon** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei Icon shown in the status bar and on the top left of the notification. Use an Android resource path (E.g. /drawable/small_icon). Defaults to your app icon if not set.  | [optional] 
**LargeIcon** | Pointer to **NullableString** | Channel: Push Notifications Platform: Android Can be a drawable resource name or a URL. See: How to create large icons  | [optional] 
**HuaweiLargeIcon** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei Can be a drawable resource name or a URL. See: How to create large icons  | [optional] 
**AdmSmallIcon** | Pointer to **NullableString** | Channel: Push Notifications Platform: Amazon If not set a bell icon will be used or ic_stat_onesignal_default if you have set this resource name. See: How to create small icons  | [optional] 
**AdmLargeIcon** | Pointer to **NullableString** | Channel: Push Notifications Platform: Amazon If blank the small_icon is used. Can be a drawable resource name or a URL. See: How to create large icons  | [optional] 
**ChromeWebIcon** | Pointer to **NullableString** | Channel: Push Notifications Platform: Chrome Sets the web push notification&#39;s icon. An image URL linking to a valid image. Common image types are supported; GIF will not animate. We recommend 256x256 (at least 80x80) to display well on high DPI devices. Firefox will also use this icon, unless you specify firefox_icon.  | [optional] 
**ChromeWebBadge** | Pointer to **NullableString** | Channel: Push Notifications Platform: Chrome Sets the web push notification icon for Android devices in the notification shade. Please see Web Push Notification Badge.  | [optional] 
**FirefoxIcon** | Pointer to **NullableString** | Channel: Push Notifications Platform: Firefox Not recommended Few people need to set Firefox-specific icons. We recommend setting chrome_web_icon instead, which Firefox will also use. Sets the web push notification&#39;s icon for Firefox. An image URL linking to a valid image. Common image types are supported; GIF will not animate. We recommend 256x256 (at least 80x80) to display well on high DPI devices.  | [optional] 
**ChromeIcon** | Pointer to **NullableString** | Channel: Push Notifications Platform: ChromeApp This flag is not used for web push For web push, please see chrome_web_icon instead. The local URL to an icon to use. If blank, the app icon will be used.  | [optional] 
**IosSound** | Pointer to **NullableString** | Channel: Push Notifications Platform: iOS Sound file that is included in your app to play instead of the default device notification sound. Pass nil to disable vibration and sound for the notification. Example: \&quot;notification.wav\&quot;  | [optional] 
**AndroidSound** | Pointer to **NullableString** | Channel: Push Notifications Platform: Android &amp;#9888;&amp;#65039;Deprecated, this field doesn&#39;t work on Android 8 (Oreo) and newer devices! Please use Notification Categories / Channels noted above instead to support ALL versions of Android. Sound file that is included in your app to play instead of the default device notification sound. Pass nil to disable sound for the notification. NOTE: Leave off file extension for Android. Example: \&quot;notification\&quot;  | [optional] 
**HuaweiSound** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei &amp;#9888;&amp;#65039;Deprecated, this field ONLY works on EMUI 5 (Android 7 based) and older devices. Please also set Notification Categories / Channels noted above to support EMUI 8 (Android 8 based) devices. Sound file that is included in your app to play instead of the default device notification sound. NOTE: Leave off file extension for and include the full path.  Example: \&quot;/res/raw/notification\&quot;  | [optional] 
**AdmSound** | Pointer to **NullableString** | Channel: Push Notifications Platform: Amazon &amp;#9888;&amp;#65039;Deprecated, this field doesn&#39;t work on Android 8 (Oreo) and newer devices! Please use Notification Categories / Channels noted above instead to support ALL versions of Android. Sound file that is included in your app to play instead of the default device notification sound. Pass nil to disable sound for the notification. NOTE: Leave off file extension for Android. Example: \&quot;notification\&quot;  | [optional] 
**WpWnsSound** | Pointer to **NullableString** | Channel: Push Notifications Platform: Windows Sound file that is included in your app to play instead of the default device notification sound. Example: \&quot;notification.wav\&quot;  | [optional] 
**AndroidLedColor** | Pointer to **NullableString** | Channel: Push Notifications Platform: Android &amp;#9888;&amp;#65039;Deprecated, this field doesn&#39;t work on Android 8 (Oreo) and newer devices! Please use Notification Categories / Channels noted above instead to support ALL versions of Android. Sets the devices LED notification light if the device has one. ARGB Hex format. Example(Blue): \&quot;FF0000FF\&quot;  | [optional] 
**HuaweiLedColor** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei &amp;#9888;&amp;#65039;Deprecated, this field ONLY works on EMUI 5 (Android 7 based) and older devices. Please also set Notification Categories / Channels noted above to support EMUI 8 (Android 8 based) devices. Sets the devices LED notification light if the device has one. RGB Hex format. Example(Blue): \&quot;0000FF\&quot;  | [optional] 
**AndroidAccentColor** | Pointer to **NullableString** | Channel: Push Notifications Platform: Android Sets the background color of the notification circle to the left of the notification text. Only applies to apps targeting Android API level 21+ on Android 5.0+ devices. Example(Red): \&quot;FFFF0000\&quot;  | [optional] 
**HuaweiAccentColor** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei Accent Color used on Action Buttons and Group overflow count. Uses RGB Hex value (E.g. #9900FF). Defaults to device&#39;s theme color if not set.  | [optional] 
**AndroidVisibility** | Pointer to **NullableInt32** | Channel: Push Notifications Platform: Android 5.0_ &amp;#9888;&amp;#65039;Deprecated, this field doesn&#39;t work on Android 8 (Oreo) and newer devices! Please use Notification Categories / Channels noted above instead to support ALL versions of Android. 1 &#x3D; Public (default) (Shows the full message on the lock screen unless the user has disabled all notifications from showing on the lock screen. Please consider the user and mark private if the contents are.) 0 &#x3D; Private (Hides message contents on lock screen if the user set \&quot;Hide sensitive notification content\&quot; in the system settings) -1 &#x3D; Secret (Notification does not show on the lock screen at all)  | [optional] 
**HuaweiVisibility** | Pointer to **NullableInt32** | Channel: Push Notifications Platform: Huawei &amp;#9888;&amp;#65039;Deprecated, this field ONLY works on EMUI 5 (Android 7 based) and older devices. Please also set Notification Categories / Channels noted above to support EMUI 8 (Android 8 based) devices. 1 &#x3D; Public (default) (Shows the full message on the lock screen unless the user has disabled all notifications from showing on the lock screen. Please consider the user and mark private if the contents are.) 0 &#x3D; Private (Hides message contents on lock screen if the user set \&quot;Hide sensitive notification content\&quot; in the system settings) -1 &#x3D; Secret (Notification does not show on the lock screen at all)  | [optional] 
**IosBadgeType** | Pointer to **NullableString** | Channel: Push Notifications Platform: iOS Describes whether to set or increase/decrease your app&#39;s iOS badge count by the ios_badgeCount specified count. Can specify None, SetTo, or Increase. &#x60;None&#x60; leaves the count unaffected. &#x60;SetTo&#x60; directly sets the badge count to the number specified in ios_badgeCount. &#x60;Increase&#x60; adds the number specified in ios_badgeCount to the total. Use a negative number to decrease the badge count.  | [optional] 
**IosBadgeCount** | Pointer to **NullableInt32** | Channel: Push Notifications Platform: iOS Used with ios_badgeType, describes the value to set or amount to increase/decrease your app&#39;s iOS badge count by. You can use a negative number to decrease the badge count when used with an ios_badgeType of Increase.  | [optional] 
**CollapseId** | Pointer to **string** | Channel: Push Notifications Platform: iOS 10+, Android Only one notification with the same id will be shown on the device. Use the same id to update an existing notification instead of showing a new one. Limit of 64 characters.  | [optional] 
**WebPushTopic** | Pointer to **NullableString** | Channel: Push Notifications Platform: All Browsers Display multiple notifications at once with different topics.  | [optional] 
**ApnsAlert** | Pointer to **map[string]interface{}** | Channel: Push Notifications Platform: iOS 10+ iOS can localize push notification messages on the client using special parameters such as loc-key. When using the Create Notification endpoint, you must include these parameters inside of a field called apns_alert. Please see Apple&#39;s guide on localizing push notifications to learn more.  | [optional] 
**DelayedOption** | Pointer to **NullableString** | Channel: All Possible values are: timezone (Deliver at a specific time-of-day in each users own timezone) last-active Same as Intelligent Delivery . (Deliver at the same time of day as each user last used your app). If send_after is used, this takes effect after the send_after time has elapsed.  | [optional] 
**DeliveryTimeOfDay** | Pointer to **NullableString** | Channel: All Use with delayed_option&#x3D;timezone. Examples: \&quot;9:00AM\&quot; \&quot;21:45\&quot; \&quot;9:45:30\&quot;  | [optional] 
**Ttl** | Pointer to **NullableInt32** | Channel: Push Notifications Platform: iOS, Android, Chrome, Firefox, Safari, ChromeWeb Time To Live - In seconds. The notification will be expired if the device does not come back online within this time. The default is 259,200 seconds (3 days). Max value to set is 2419200 seconds (28 days).  | [optional] 
**Priority** | Pointer to **NullableInt32** | Channel: Push Notifications Platform: Android, Chrome, ChromeWeb Delivery priority through the push server (example GCM/FCM). Pass 10 for high priority or any other integer for normal priority. Defaults to normal priority for Android and high for iOS. For Android 6.0+ devices setting priority to high will wake the device out of doze mode.  | [optional] 
**ApnsPushTypeOverride** | Pointer to **string** | Channel: Push Notifications Platform: iOS valid values: voip Set the value to voip for sending VoIP Notifications This field maps to the APNS header apns-push-type. Note: alert and background are automatically set by OneSignal  | [optional] 
**ThrottleRatePerMinute** | Pointer to **NullableString** | Channel: All Apps with throttling enabled:   - the parameter value will be used to override the default application throttling value set from the dashboard settings.   - parameter value 0 indicates not to apply throttling to the notification.   - if the parameter is not passed then the default app throttling value will be applied to the notification. Apps with throttling disabled:   - this parameter can be used to throttle delivery for the notification even though throttling is not enabled at the application level. Refer to throttling for more details.  | [optional] 
**AndroidGroup** | Pointer to **NullableString** | Channel: Push Notifications Platform: Android Notifications with the same group will be stacked together using Android&#39;s Notification Grouping feature.  | [optional] 
**AndroidGroupMessage** | Pointer to **NullableString** | Channel: Push Notifications Platform: Android Note: This only works for Android 6 and older. Android 7+ allows full expansion of all message. Summary message to display when 2+ notifications are stacked together. Default is \&quot;# new messages\&quot;. Include $[notif_count] in your message and it will be replaced with the current number. Languages - The value of each key is the message that will be sent to users for that language. \&quot;en\&quot; (English) is required. The key of each hash is either a a 2 character language code or one of zh-Hans/zh-Hant for Simplified or Traditional Chinese. Read more: supported languages. Example: {\&quot;en\&quot;: \&quot;You have $[notif_count] new messages\&quot;}  | [optional] 
**AdmGroup** | Pointer to **NullableString** | Channel: Push Notifications Platform: Amazon Notifications with the same group will be stacked together using Android&#39;s Notification Grouping feature.  | [optional] 
**AdmGroupMessage** | Pointer to **map[string]interface{}** | Channel: Push Notifications Platform: Amazon Summary message to display when 2+ notifications are stacked together. Default is \&quot;# new messages\&quot;. Include $[notif_count] in your message and it will be replaced with the current number. \&quot;en\&quot; (English) is required. The key of each hash is either a a 2 character language code or one of zh-Hans/zh-Hant for Simplified or Traditional Chinese. The value of each key is the message that will be sent to users for that language. Example: {\&quot;en\&quot;: \&quot;You have $[notif_count] new messages\&quot;}  | [optional] 
**ThreadId** | Pointer to **NullableString** | Channel: Push Notifications Platform: iOS 12+ This parameter is supported in iOS 12 and above. It allows you to group related notifications together. If two notifications have the same thread-id, they will both be added to the same group.  | [optional] 
**SummaryArg** | Pointer to **string** | Channel: Push Notifications Platform: iOS 12+ When using thread_id to create grouped notifications in iOS 12+, you can also control the summary. For example, a grouped notification can say \&quot;12 more notifications from John Doe\&quot;. The summary_arg lets you set the name of the person/thing the notifications are coming from, and will show up as \&quot;X more notifications from summary_arg\&quot;  | [optional] 
**SummaryArgCount** | Pointer to **int32** | Channel: Push Notifications Platform: iOS 12+ When using thread_id, you can also control the count of the number of notifications in the group. For example, if the group already has 12 notifications, and you send a new notification with summary_arg_count &#x3D; 2, the new total will be 14 and the summary will be \&quot;14 more notifications from summary_arg\&quot;  | [optional] 
**IosRelevanceScore** | Pointer to **NullableFloat32** | Channel: Push Notifications Platform: iOS 15+ A score to be set per notification to indicate how it should be displayed when grouped. Use a float between 0-1.  | [optional] 
**IosInterruptionLevel** | Pointer to **NullableString** | Channel: Push Notifications Platform: iOS 15+ Focus Modes and Interruption Levels indicate the priority and delivery timing of a notification, to \&quot;interrupt\&quot; the user. Can choose from options: [&#39;active&#39;, &#39;passive&#39;, &#39;time_sensitive&#39;, &#39;critical&#39;]. Default is active.  | [optional] 
**EmailSubject** | Pointer to **NullableString** | Channel: Email Required. The subject of the email.  | [optional] 
**EmailBody** | Pointer to **string** | Channel: Email Required unless template_id is set. HTML suported The body of the email you wish to send. Typically, customers include their own HTML templates here. Must include [unsubscribe_url] in an &lt;a&gt; tag somewhere in the email. Note: any malformed HTML content will be sent to users. Please double-check your HTML is valid.  | [optional] 
**EmailFromName** | Pointer to **NullableString** | Channel: Email The name the email is sent from. Defaults to the Sender Name in the OneSignal Dashboard Email Settings. Supports Message Personalization (Liquid).  | [optional] 
**EmailFromAddress** | Pointer to **NullableString** | Channel: Email The email address the email is from. If not specified, will default to \&quot;from email\&quot; set in the OneSignal Dashboard Email Settings.  | [optional] 
**EmailReplyToAddress** | Pointer to **NullableString** | Channel: Email The email address where replies should be sent. If not specified, replies will go to the from address.  | [optional] 
**EmailPreheader** | Pointer to **NullableString** | Channel: Email The preheader text of the email. Preheader is the preview text displayed immediately after an email subject that provides additional context about the email content. If not specified, will default to null.  | [optional] 
**DisableEmailClickTracking** | Pointer to **NullableBool** | Channel: Email Default is &#x60;false&#x60;. If set to &#x60;true&#x60;, the URLs sent within the email will not include link tracking and will be the same as originally set; otherwise, all the URLs in the email will be tracked. | [optional] 
**IncludeUnsubscribed** | Pointer to **NullableBool** | Channel: Email Default is &#x60;false&#x60;. This field is used to send transactional notifications. If set to &#x60;true&#x60;, this notification will also be sent to unsubscribed emails. If a &#x60;template_id&#x60; is provided, the &#x60;include_unsubscribed&#x60; value from the template will be inherited. If you are using a third-party ESP, this field requires the ESP&#39;s list of unsubscribed emails to be cleared. | [optional] 
**EmailBcc** | Pointer to **[]string** | Channel: Email BCC recipients for the email. Maximum 5 addresses. Only supported when the email service provider is OneSignal Email.  | [optional] 
**EmailSenderDomain** | Pointer to **NullableString** | Channel: Email Sender domain to use for the email message. Overrides the default sender domain configured for the app. Only supported when the email service provider is OneSignal Email.  | [optional] 
**Kind** | Pointer to **NullableString** | Channel: Email Set to \&quot;warmup\&quot; to send this as an Auto Warm Up campaign: a single campaign delivered gradually to your audience over several days, so you don&#39;t have to pace sends manually. OneSignal generates a sending schedule based on your past delivery volumes, scheduled Auto Warm Up emails, and the size of your current audience. When set, &#x60;email_warm_up&#x60; is required and describes the campaign&#39;s stages and (optionally) its scheduling strategy. &#x60;send_after&#x60; cannot be combined with &#x60;kind: \&quot;warmup\&quot;&#x60;. The campaign will be scheduled to begin at its first stage&#39;s &#x60;start&#x60; time. Only supported for Email notifications.  | [optional] 
**EmailWarmUp** | Pointer to [**NullableEmailWarmUpRequest**](EmailWarmUpRequest.md) |  | [optional] 
**SmsFrom** | Pointer to **NullableString** | Channel: SMS The ID of the sender used to send the SMS or MMS. The ID shows in parentheses next to the name of the sender in Settings &gt; SMS / RCS setup &gt; Senders. Depending on the sender, the ID is a UUID, a Messaging Service ID (e.g. &#x60;MGxxxxxxxxxxxxxxx&#x60;), or a phone number in E.164 format (e.g. &#x60;+12065550123&#x60;). Defaults to your default sender. If you use per-sender opt-out with a Messaging Service, use the Messaging Service ID, so that opt-outs from any of its numbers apply.  | [optional] 
**SmsMediaUrls** | Pointer to **[]string** | Channel: SMS URLs for the media files to be attached to the SMS content. Limit: 10 media urls with a total max. size of 5MBs.  | [optional] 
**Filters** | Pointer to [**[]FilterExpression**](FilterExpression.md) |  | [optional] 
**CustomData** | Pointer to **map[string]interface{}** | Channel: All JSON object that can be used as a source of message personalization data for fields that support tag variable substitution. Push, SMS: Can accept up to 2048 bytes of valid JSON. Email: Can accept up to 10000 bytes of valid JSON. Example: {\&quot;order_id\&quot;: 123, \&quot;currency\&quot;: \&quot;USD\&quot;, \&quot;amount\&quot;: 25}  | [optional] 
**HuaweiBadgeClass** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei Full path of the app entry activity class | [optional] 
**HuaweiBadgeAddNum** | Pointer to **NullableInt32** | Channel: Push Notifications Platform: Huawei Accumulative badge number, which is an integer ranging from 1 to 99 | [optional] 
**HuaweiBadgeSetNum** | Pointer to **NullableInt32** | Channel: Push Notifications Platform: Huawei Badge number, which is an integer ranging from 0 to 99 | [optional] 
**HuaweiCategory** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei Category of the push notification for HMS classification. | [optional] 
**HuaweiBiTag** | Pointer to **NullableString** | Channel: Push Notifications Platform: Huawei A tag used for Huawei business intelligence and analytics. | [optional] 

## Methods

### NewBasicNotification

`func NewBasicNotification(appId string, ) *BasicNotification`

NewBasicNotification instantiates a new BasicNotification object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBasicNotificationWithDefaults

`func NewBasicNotificationWithDefaults() *BasicNotification`

NewBasicNotificationWithDefaults instantiates a new BasicNotification object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIncludedSegments

`func (o *BasicNotification) GetIncludedSegments() []string`

GetIncludedSegments returns the IncludedSegments field if non-nil, zero value otherwise.

### GetIncludedSegmentsOk

`func (o *BasicNotification) GetIncludedSegmentsOk() (*[]string, bool)`

GetIncludedSegmentsOk returns a tuple with the IncludedSegments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedSegments

`func (o *BasicNotification) SetIncludedSegments(v []string)`

SetIncludedSegments sets IncludedSegments field to given value.

### HasIncludedSegments

`func (o *BasicNotification) HasIncludedSegments() bool`

HasIncludedSegments returns a boolean if a field has been set.

### GetExcludedSegments

`func (o *BasicNotification) GetExcludedSegments() []string`

GetExcludedSegments returns the ExcludedSegments field if non-nil, zero value otherwise.

### GetExcludedSegmentsOk

`func (o *BasicNotification) GetExcludedSegmentsOk() (*[]string, bool)`

GetExcludedSegmentsOk returns a tuple with the ExcludedSegments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedSegments

`func (o *BasicNotification) SetExcludedSegments(v []string)`

SetExcludedSegments sets ExcludedSegments field to given value.

### HasExcludedSegments

`func (o *BasicNotification) HasExcludedSegments() bool`

HasExcludedSegments returns a boolean if a field has been set.

### GetIncludeSubscriptionIds

`func (o *BasicNotification) GetIncludeSubscriptionIds() []string`

GetIncludeSubscriptionIds returns the IncludeSubscriptionIds field if non-nil, zero value otherwise.

### GetIncludeSubscriptionIdsOk

`func (o *BasicNotification) GetIncludeSubscriptionIdsOk() (*[]string, bool)`

GetIncludeSubscriptionIdsOk returns a tuple with the IncludeSubscriptionIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeSubscriptionIds

`func (o *BasicNotification) SetIncludeSubscriptionIds(v []string)`

SetIncludeSubscriptionIds sets IncludeSubscriptionIds field to given value.

### HasIncludeSubscriptionIds

`func (o *BasicNotification) HasIncludeSubscriptionIds() bool`

HasIncludeSubscriptionIds returns a boolean if a field has been set.

### SetIncludeSubscriptionIdsNil

`func (o *BasicNotification) SetIncludeSubscriptionIdsNil(b bool)`

 SetIncludeSubscriptionIdsNil sets the value for IncludeSubscriptionIds to be an explicit nil

### UnsetIncludeSubscriptionIds
`func (o *BasicNotification) UnsetIncludeSubscriptionIds()`

UnsetIncludeSubscriptionIds ensures that no value is present for IncludeSubscriptionIds, not even an explicit nil
### GetIncludeEmailTokens

`func (o *BasicNotification) GetIncludeEmailTokens() []string`

GetIncludeEmailTokens returns the IncludeEmailTokens field if non-nil, zero value otherwise.

### GetIncludeEmailTokensOk

`func (o *BasicNotification) GetIncludeEmailTokensOk() (*[]string, bool)`

GetIncludeEmailTokensOk returns a tuple with the IncludeEmailTokens field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeEmailTokens

`func (o *BasicNotification) SetIncludeEmailTokens(v []string)`

SetIncludeEmailTokens sets IncludeEmailTokens field to given value.

### HasIncludeEmailTokens

`func (o *BasicNotification) HasIncludeEmailTokens() bool`

HasIncludeEmailTokens returns a boolean if a field has been set.

### GetEmailTo

`func (o *BasicNotification) GetEmailTo() []string`

GetEmailTo returns the EmailTo field if non-nil, zero value otherwise.

### GetEmailToOk

`func (o *BasicNotification) GetEmailToOk() (*[]string, bool)`

GetEmailToOk returns a tuple with the EmailTo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailTo

`func (o *BasicNotification) SetEmailTo(v []string)`

SetEmailTo sets EmailTo field to given value.

### HasEmailTo

`func (o *BasicNotification) HasEmailTo() bool`

HasEmailTo returns a boolean if a field has been set.

### GetIncludePhoneNumbers

`func (o *BasicNotification) GetIncludePhoneNumbers() []string`

GetIncludePhoneNumbers returns the IncludePhoneNumbers field if non-nil, zero value otherwise.

### GetIncludePhoneNumbersOk

`func (o *BasicNotification) GetIncludePhoneNumbersOk() (*[]string, bool)`

GetIncludePhoneNumbersOk returns a tuple with the IncludePhoneNumbers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludePhoneNumbers

`func (o *BasicNotification) SetIncludePhoneNumbers(v []string)`

SetIncludePhoneNumbers sets IncludePhoneNumbers field to given value.

### HasIncludePhoneNumbers

`func (o *BasicNotification) HasIncludePhoneNumbers() bool`

HasIncludePhoneNumbers returns a boolean if a field has been set.

### GetIncludeIosTokens

`func (o *BasicNotification) GetIncludeIosTokens() []string`

GetIncludeIosTokens returns the IncludeIosTokens field if non-nil, zero value otherwise.

### GetIncludeIosTokensOk

`func (o *BasicNotification) GetIncludeIosTokensOk() (*[]string, bool)`

GetIncludeIosTokensOk returns a tuple with the IncludeIosTokens field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeIosTokens

`func (o *BasicNotification) SetIncludeIosTokens(v []string)`

SetIncludeIosTokens sets IncludeIosTokens field to given value.

### HasIncludeIosTokens

`func (o *BasicNotification) HasIncludeIosTokens() bool`

HasIncludeIosTokens returns a boolean if a field has been set.

### GetIncludeWpWnsUris

`func (o *BasicNotification) GetIncludeWpWnsUris() []string`

GetIncludeWpWnsUris returns the IncludeWpWnsUris field if non-nil, zero value otherwise.

### GetIncludeWpWnsUrisOk

`func (o *BasicNotification) GetIncludeWpWnsUrisOk() (*[]string, bool)`

GetIncludeWpWnsUrisOk returns a tuple with the IncludeWpWnsUris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeWpWnsUris

`func (o *BasicNotification) SetIncludeWpWnsUris(v []string)`

SetIncludeWpWnsUris sets IncludeWpWnsUris field to given value.

### HasIncludeWpWnsUris

`func (o *BasicNotification) HasIncludeWpWnsUris() bool`

HasIncludeWpWnsUris returns a boolean if a field has been set.

### GetIncludeAmazonRegIds

`func (o *BasicNotification) GetIncludeAmazonRegIds() []string`

GetIncludeAmazonRegIds returns the IncludeAmazonRegIds field if non-nil, zero value otherwise.

### GetIncludeAmazonRegIdsOk

`func (o *BasicNotification) GetIncludeAmazonRegIdsOk() (*[]string, bool)`

GetIncludeAmazonRegIdsOk returns a tuple with the IncludeAmazonRegIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeAmazonRegIds

`func (o *BasicNotification) SetIncludeAmazonRegIds(v []string)`

SetIncludeAmazonRegIds sets IncludeAmazonRegIds field to given value.

### HasIncludeAmazonRegIds

`func (o *BasicNotification) HasIncludeAmazonRegIds() bool`

HasIncludeAmazonRegIds returns a boolean if a field has been set.

### GetIncludeChromeRegIds

`func (o *BasicNotification) GetIncludeChromeRegIds() []string`

GetIncludeChromeRegIds returns the IncludeChromeRegIds field if non-nil, zero value otherwise.

### GetIncludeChromeRegIdsOk

`func (o *BasicNotification) GetIncludeChromeRegIdsOk() (*[]string, bool)`

GetIncludeChromeRegIdsOk returns a tuple with the IncludeChromeRegIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeChromeRegIds

`func (o *BasicNotification) SetIncludeChromeRegIds(v []string)`

SetIncludeChromeRegIds sets IncludeChromeRegIds field to given value.

### HasIncludeChromeRegIds

`func (o *BasicNotification) HasIncludeChromeRegIds() bool`

HasIncludeChromeRegIds returns a boolean if a field has been set.

### GetIncludeChromeWebRegIds

`func (o *BasicNotification) GetIncludeChromeWebRegIds() []string`

GetIncludeChromeWebRegIds returns the IncludeChromeWebRegIds field if non-nil, zero value otherwise.

### GetIncludeChromeWebRegIdsOk

`func (o *BasicNotification) GetIncludeChromeWebRegIdsOk() (*[]string, bool)`

GetIncludeChromeWebRegIdsOk returns a tuple with the IncludeChromeWebRegIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeChromeWebRegIds

`func (o *BasicNotification) SetIncludeChromeWebRegIds(v []string)`

SetIncludeChromeWebRegIds sets IncludeChromeWebRegIds field to given value.

### HasIncludeChromeWebRegIds

`func (o *BasicNotification) HasIncludeChromeWebRegIds() bool`

HasIncludeChromeWebRegIds returns a boolean if a field has been set.

### GetIncludeAndroidRegIds

`func (o *BasicNotification) GetIncludeAndroidRegIds() []string`

GetIncludeAndroidRegIds returns the IncludeAndroidRegIds field if non-nil, zero value otherwise.

### GetIncludeAndroidRegIdsOk

`func (o *BasicNotification) GetIncludeAndroidRegIdsOk() (*[]string, bool)`

GetIncludeAndroidRegIdsOk returns a tuple with the IncludeAndroidRegIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeAndroidRegIds

`func (o *BasicNotification) SetIncludeAndroidRegIds(v []string)`

SetIncludeAndroidRegIds sets IncludeAndroidRegIds field to given value.

### HasIncludeAndroidRegIds

`func (o *BasicNotification) HasIncludeAndroidRegIds() bool`

HasIncludeAndroidRegIds returns a boolean if a field has been set.

### GetIncludeAliases

`func (o *BasicNotification) GetIncludeAliases() map[string][]string`

GetIncludeAliases returns the IncludeAliases field if non-nil, zero value otherwise.

### GetIncludeAliasesOk

`func (o *BasicNotification) GetIncludeAliasesOk() (*map[string][]string, bool)`

GetIncludeAliasesOk returns a tuple with the IncludeAliases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeAliases

`func (o *BasicNotification) SetIncludeAliases(v map[string][]string)`

SetIncludeAliases sets IncludeAliases field to given value.

### HasIncludeAliases

`func (o *BasicNotification) HasIncludeAliases() bool`

HasIncludeAliases returns a boolean if a field has been set.

### SetIncludeAliasesNil

`func (o *BasicNotification) SetIncludeAliasesNil(b bool)`

 SetIncludeAliasesNil sets the value for IncludeAliases to be an explicit nil

### UnsetIncludeAliases
`func (o *BasicNotification) UnsetIncludeAliases()`

UnsetIncludeAliases ensures that no value is present for IncludeAliases, not even an explicit nil
### GetTargetChannel

`func (o *BasicNotification) GetTargetChannel() string`

GetTargetChannel returns the TargetChannel field if non-nil, zero value otherwise.

### GetTargetChannelOk

`func (o *BasicNotification) GetTargetChannelOk() (*string, bool)`

GetTargetChannelOk returns a tuple with the TargetChannel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetChannel

`func (o *BasicNotification) SetTargetChannel(v string)`

SetTargetChannel sets TargetChannel field to given value.

### HasTargetChannel

`func (o *BasicNotification) HasTargetChannel() bool`

HasTargetChannel returns a boolean if a field has been set.

### GetId

`func (o *BasicNotification) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BasicNotification) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BasicNotification) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *BasicNotification) HasId() bool`

HasId returns a boolean if a field has been set.

### GetValue

`func (o *BasicNotification) GetValue() int32`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *BasicNotification) GetValueOk() (*int32, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *BasicNotification) SetValue(v int32)`

SetValue sets Value field to given value.

### HasValue

`func (o *BasicNotification) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetName

`func (o *BasicNotification) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BasicNotification) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BasicNotification) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *BasicNotification) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *BasicNotification) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *BasicNotification) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetAggregation

`func (o *BasicNotification) GetAggregation() string`

GetAggregation returns the Aggregation field if non-nil, zero value otherwise.

### GetAggregationOk

`func (o *BasicNotification) GetAggregationOk() (*string, bool)`

GetAggregationOk returns a tuple with the Aggregation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAggregation

`func (o *BasicNotification) SetAggregation(v string)`

SetAggregation sets Aggregation field to given value.

### HasAggregation

`func (o *BasicNotification) HasAggregation() bool`

HasAggregation returns a boolean if a field has been set.

### GetIsIos

`func (o *BasicNotification) GetIsIos() bool`

GetIsIos returns the IsIos field if non-nil, zero value otherwise.

### GetIsIosOk

`func (o *BasicNotification) GetIsIosOk() (*bool, bool)`

GetIsIosOk returns a tuple with the IsIos field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsIos

`func (o *BasicNotification) SetIsIos(v bool)`

SetIsIos sets IsIos field to given value.

### HasIsIos

`func (o *BasicNotification) HasIsIos() bool`

HasIsIos returns a boolean if a field has been set.

### SetIsIosNil

`func (o *BasicNotification) SetIsIosNil(b bool)`

 SetIsIosNil sets the value for IsIos to be an explicit nil

### UnsetIsIos
`func (o *BasicNotification) UnsetIsIos()`

UnsetIsIos ensures that no value is present for IsIos, not even an explicit nil
### GetIsAndroid

`func (o *BasicNotification) GetIsAndroid() bool`

GetIsAndroid returns the IsAndroid field if non-nil, zero value otherwise.

### GetIsAndroidOk

`func (o *BasicNotification) GetIsAndroidOk() (*bool, bool)`

GetIsAndroidOk returns a tuple with the IsAndroid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsAndroid

`func (o *BasicNotification) SetIsAndroid(v bool)`

SetIsAndroid sets IsAndroid field to given value.

### HasIsAndroid

`func (o *BasicNotification) HasIsAndroid() bool`

HasIsAndroid returns a boolean if a field has been set.

### SetIsAndroidNil

`func (o *BasicNotification) SetIsAndroidNil(b bool)`

 SetIsAndroidNil sets the value for IsAndroid to be an explicit nil

### UnsetIsAndroid
`func (o *BasicNotification) UnsetIsAndroid()`

UnsetIsAndroid ensures that no value is present for IsAndroid, not even an explicit nil
### GetIsHuawei

`func (o *BasicNotification) GetIsHuawei() bool`

GetIsHuawei returns the IsHuawei field if non-nil, zero value otherwise.

### GetIsHuaweiOk

`func (o *BasicNotification) GetIsHuaweiOk() (*bool, bool)`

GetIsHuaweiOk returns a tuple with the IsHuawei field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsHuawei

`func (o *BasicNotification) SetIsHuawei(v bool)`

SetIsHuawei sets IsHuawei field to given value.

### HasIsHuawei

`func (o *BasicNotification) HasIsHuawei() bool`

HasIsHuawei returns a boolean if a field has been set.

### SetIsHuaweiNil

`func (o *BasicNotification) SetIsHuaweiNil(b bool)`

 SetIsHuaweiNil sets the value for IsHuawei to be an explicit nil

### UnsetIsHuawei
`func (o *BasicNotification) UnsetIsHuawei()`

UnsetIsHuawei ensures that no value is present for IsHuawei, not even an explicit nil
### GetIsAnyWeb

`func (o *BasicNotification) GetIsAnyWeb() bool`

GetIsAnyWeb returns the IsAnyWeb field if non-nil, zero value otherwise.

### GetIsAnyWebOk

`func (o *BasicNotification) GetIsAnyWebOk() (*bool, bool)`

GetIsAnyWebOk returns a tuple with the IsAnyWeb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsAnyWeb

`func (o *BasicNotification) SetIsAnyWeb(v bool)`

SetIsAnyWeb sets IsAnyWeb field to given value.

### HasIsAnyWeb

`func (o *BasicNotification) HasIsAnyWeb() bool`

HasIsAnyWeb returns a boolean if a field has been set.

### SetIsAnyWebNil

`func (o *BasicNotification) SetIsAnyWebNil(b bool)`

 SetIsAnyWebNil sets the value for IsAnyWeb to be an explicit nil

### UnsetIsAnyWeb
`func (o *BasicNotification) UnsetIsAnyWeb()`

UnsetIsAnyWeb ensures that no value is present for IsAnyWeb, not even an explicit nil
### GetIsChromeWeb

`func (o *BasicNotification) GetIsChromeWeb() bool`

GetIsChromeWeb returns the IsChromeWeb field if non-nil, zero value otherwise.

### GetIsChromeWebOk

`func (o *BasicNotification) GetIsChromeWebOk() (*bool, bool)`

GetIsChromeWebOk returns a tuple with the IsChromeWeb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsChromeWeb

`func (o *BasicNotification) SetIsChromeWeb(v bool)`

SetIsChromeWeb sets IsChromeWeb field to given value.

### HasIsChromeWeb

`func (o *BasicNotification) HasIsChromeWeb() bool`

HasIsChromeWeb returns a boolean if a field has been set.

### SetIsChromeWebNil

`func (o *BasicNotification) SetIsChromeWebNil(b bool)`

 SetIsChromeWebNil sets the value for IsChromeWeb to be an explicit nil

### UnsetIsChromeWeb
`func (o *BasicNotification) UnsetIsChromeWeb()`

UnsetIsChromeWeb ensures that no value is present for IsChromeWeb, not even an explicit nil
### GetIsFirefox

`func (o *BasicNotification) GetIsFirefox() bool`

GetIsFirefox returns the IsFirefox field if non-nil, zero value otherwise.

### GetIsFirefoxOk

`func (o *BasicNotification) GetIsFirefoxOk() (*bool, bool)`

GetIsFirefoxOk returns a tuple with the IsFirefox field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsFirefox

`func (o *BasicNotification) SetIsFirefox(v bool)`

SetIsFirefox sets IsFirefox field to given value.

### HasIsFirefox

`func (o *BasicNotification) HasIsFirefox() bool`

HasIsFirefox returns a boolean if a field has been set.

### SetIsFirefoxNil

`func (o *BasicNotification) SetIsFirefoxNil(b bool)`

 SetIsFirefoxNil sets the value for IsFirefox to be an explicit nil

### UnsetIsFirefox
`func (o *BasicNotification) UnsetIsFirefox()`

UnsetIsFirefox ensures that no value is present for IsFirefox, not even an explicit nil
### GetIsSafari

`func (o *BasicNotification) GetIsSafari() bool`

GetIsSafari returns the IsSafari field if non-nil, zero value otherwise.

### GetIsSafariOk

`func (o *BasicNotification) GetIsSafariOk() (*bool, bool)`

GetIsSafariOk returns a tuple with the IsSafari field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsSafari

`func (o *BasicNotification) SetIsSafari(v bool)`

SetIsSafari sets IsSafari field to given value.

### HasIsSafari

`func (o *BasicNotification) HasIsSafari() bool`

HasIsSafari returns a boolean if a field has been set.

### SetIsSafariNil

`func (o *BasicNotification) SetIsSafariNil(b bool)`

 SetIsSafariNil sets the value for IsSafari to be an explicit nil

### UnsetIsSafari
`func (o *BasicNotification) UnsetIsSafari()`

UnsetIsSafari ensures that no value is present for IsSafari, not even an explicit nil
### GetIsWPWNS

`func (o *BasicNotification) GetIsWPWNS() bool`

GetIsWPWNS returns the IsWPWNS field if non-nil, zero value otherwise.

### GetIsWPWNSOk

`func (o *BasicNotification) GetIsWPWNSOk() (*bool, bool)`

GetIsWPWNSOk returns a tuple with the IsWPWNS field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsWPWNS

`func (o *BasicNotification) SetIsWPWNS(v bool)`

SetIsWPWNS sets IsWPWNS field to given value.

### HasIsWPWNS

`func (o *BasicNotification) HasIsWPWNS() bool`

HasIsWPWNS returns a boolean if a field has been set.

### SetIsWPWNSNil

`func (o *BasicNotification) SetIsWPWNSNil(b bool)`

 SetIsWPWNSNil sets the value for IsWPWNS to be an explicit nil

### UnsetIsWPWNS
`func (o *BasicNotification) UnsetIsWPWNS()`

UnsetIsWPWNS ensures that no value is present for IsWPWNS, not even an explicit nil
### GetIsAdm

`func (o *BasicNotification) GetIsAdm() bool`

GetIsAdm returns the IsAdm field if non-nil, zero value otherwise.

### GetIsAdmOk

`func (o *BasicNotification) GetIsAdmOk() (*bool, bool)`

GetIsAdmOk returns a tuple with the IsAdm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsAdm

`func (o *BasicNotification) SetIsAdm(v bool)`

SetIsAdm sets IsAdm field to given value.

### HasIsAdm

`func (o *BasicNotification) HasIsAdm() bool`

HasIsAdm returns a boolean if a field has been set.

### SetIsAdmNil

`func (o *BasicNotification) SetIsAdmNil(b bool)`

 SetIsAdmNil sets the value for IsAdm to be an explicit nil

### UnsetIsAdm
`func (o *BasicNotification) UnsetIsAdm()`

UnsetIsAdm ensures that no value is present for IsAdm, not even an explicit nil
### GetIsChrome

`func (o *BasicNotification) GetIsChrome() bool`

GetIsChrome returns the IsChrome field if non-nil, zero value otherwise.

### GetIsChromeOk

`func (o *BasicNotification) GetIsChromeOk() (*bool, bool)`

GetIsChromeOk returns a tuple with the IsChrome field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsChrome

`func (o *BasicNotification) SetIsChrome(v bool)`

SetIsChrome sets IsChrome field to given value.

### HasIsChrome

`func (o *BasicNotification) HasIsChrome() bool`

HasIsChrome returns a boolean if a field has been set.

### SetIsChromeNil

`func (o *BasicNotification) SetIsChromeNil(b bool)`

 SetIsChromeNil sets the value for IsChrome to be an explicit nil

### UnsetIsChrome
`func (o *BasicNotification) UnsetIsChrome()`

UnsetIsChrome ensures that no value is present for IsChrome, not even an explicit nil
### GetAppId

`func (o *BasicNotification) GetAppId() string`

GetAppId returns the AppId field if non-nil, zero value otherwise.

### GetAppIdOk

`func (o *BasicNotification) GetAppIdOk() (*string, bool)`

GetAppIdOk returns a tuple with the AppId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppId

`func (o *BasicNotification) SetAppId(v string)`

SetAppId sets AppId field to given value.


### GetExternalId

`func (o *BasicNotification) GetExternalId() string`

GetExternalId returns the ExternalId field if non-nil, zero value otherwise.

### GetExternalIdOk

`func (o *BasicNotification) GetExternalIdOk() (*string, bool)`

GetExternalIdOk returns a tuple with the ExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalId

`func (o *BasicNotification) SetExternalId(v string)`

SetExternalId sets ExternalId field to given value.

### HasExternalId

`func (o *BasicNotification) HasExternalId() bool`

HasExternalId returns a boolean if a field has been set.

### SetExternalIdNil

`func (o *BasicNotification) SetExternalIdNil(b bool)`

 SetExternalIdNil sets the value for ExternalId to be an explicit nil

### UnsetExternalId
`func (o *BasicNotification) UnsetExternalId()`

UnsetExternalId ensures that no value is present for ExternalId, not even an explicit nil
### GetIdempotencyKey

`func (o *BasicNotification) GetIdempotencyKey() string`

GetIdempotencyKey returns the IdempotencyKey field if non-nil, zero value otherwise.

### GetIdempotencyKeyOk

`func (o *BasicNotification) GetIdempotencyKeyOk() (*string, bool)`

GetIdempotencyKeyOk returns a tuple with the IdempotencyKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdempotencyKey

`func (o *BasicNotification) SetIdempotencyKey(v string)`

SetIdempotencyKey sets IdempotencyKey field to given value.

### HasIdempotencyKey

`func (o *BasicNotification) HasIdempotencyKey() bool`

HasIdempotencyKey returns a boolean if a field has been set.

### SetIdempotencyKeyNil

`func (o *BasicNotification) SetIdempotencyKeyNil(b bool)`

 SetIdempotencyKeyNil sets the value for IdempotencyKey to be an explicit nil

### UnsetIdempotencyKey
`func (o *BasicNotification) UnsetIdempotencyKey()`

UnsetIdempotencyKey ensures that no value is present for IdempotencyKey, not even an explicit nil
### GetContents

`func (o *BasicNotification) GetContents() LanguageStringMap`

GetContents returns the Contents field if non-nil, zero value otherwise.

### GetContentsOk

`func (o *BasicNotification) GetContentsOk() (*LanguageStringMap, bool)`

GetContentsOk returns a tuple with the Contents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContents

`func (o *BasicNotification) SetContents(v LanguageStringMap)`

SetContents sets Contents field to given value.

### HasContents

`func (o *BasicNotification) HasContents() bool`

HasContents returns a boolean if a field has been set.

### SetContentsNil

`func (o *BasicNotification) SetContentsNil(b bool)`

 SetContentsNil sets the value for Contents to be an explicit nil

### UnsetContents
`func (o *BasicNotification) UnsetContents()`

UnsetContents ensures that no value is present for Contents, not even an explicit nil
### GetHeadings

`func (o *BasicNotification) GetHeadings() LanguageStringMap`

GetHeadings returns the Headings field if non-nil, zero value otherwise.

### GetHeadingsOk

`func (o *BasicNotification) GetHeadingsOk() (*LanguageStringMap, bool)`

GetHeadingsOk returns a tuple with the Headings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadings

`func (o *BasicNotification) SetHeadings(v LanguageStringMap)`

SetHeadings sets Headings field to given value.

### HasHeadings

`func (o *BasicNotification) HasHeadings() bool`

HasHeadings returns a boolean if a field has been set.

### SetHeadingsNil

`func (o *BasicNotification) SetHeadingsNil(b bool)`

 SetHeadingsNil sets the value for Headings to be an explicit nil

### UnsetHeadings
`func (o *BasicNotification) UnsetHeadings()`

UnsetHeadings ensures that no value is present for Headings, not even an explicit nil
### GetSubtitle

`func (o *BasicNotification) GetSubtitle() LanguageStringMap`

GetSubtitle returns the Subtitle field if non-nil, zero value otherwise.

### GetSubtitleOk

`func (o *BasicNotification) GetSubtitleOk() (*LanguageStringMap, bool)`

GetSubtitleOk returns a tuple with the Subtitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubtitle

`func (o *BasicNotification) SetSubtitle(v LanguageStringMap)`

SetSubtitle sets Subtitle field to given value.

### HasSubtitle

`func (o *BasicNotification) HasSubtitle() bool`

HasSubtitle returns a boolean if a field has been set.

### SetSubtitleNil

`func (o *BasicNotification) SetSubtitleNil(b bool)`

 SetSubtitleNil sets the value for Subtitle to be an explicit nil

### UnsetSubtitle
`func (o *BasicNotification) UnsetSubtitle()`

UnsetSubtitle ensures that no value is present for Subtitle, not even an explicit nil
### GetData

`func (o *BasicNotification) GetData() map[string]interface{}`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *BasicNotification) GetDataOk() (*map[string]interface{}, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *BasicNotification) SetData(v map[string]interface{})`

SetData sets Data field to given value.

### HasData

`func (o *BasicNotification) HasData() bool`

HasData returns a boolean if a field has been set.

### SetDataNil

`func (o *BasicNotification) SetDataNil(b bool)`

 SetDataNil sets the value for Data to be an explicit nil

### UnsetData
`func (o *BasicNotification) UnsetData()`

UnsetData ensures that no value is present for Data, not even an explicit nil
### GetHuaweiMsgType

`func (o *BasicNotification) GetHuaweiMsgType() string`

GetHuaweiMsgType returns the HuaweiMsgType field if non-nil, zero value otherwise.

### GetHuaweiMsgTypeOk

`func (o *BasicNotification) GetHuaweiMsgTypeOk() (*string, bool)`

GetHuaweiMsgTypeOk returns a tuple with the HuaweiMsgType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiMsgType

`func (o *BasicNotification) SetHuaweiMsgType(v string)`

SetHuaweiMsgType sets HuaweiMsgType field to given value.

### HasHuaweiMsgType

`func (o *BasicNotification) HasHuaweiMsgType() bool`

HasHuaweiMsgType returns a boolean if a field has been set.

### SetHuaweiMsgTypeNil

`func (o *BasicNotification) SetHuaweiMsgTypeNil(b bool)`

 SetHuaweiMsgTypeNil sets the value for HuaweiMsgType to be an explicit nil

### UnsetHuaweiMsgType
`func (o *BasicNotification) UnsetHuaweiMsgType()`

UnsetHuaweiMsgType ensures that no value is present for HuaweiMsgType, not even an explicit nil
### GetUrl

`func (o *BasicNotification) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BasicNotification) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BasicNotification) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *BasicNotification) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *BasicNotification) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *BasicNotification) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetWebUrl

`func (o *BasicNotification) GetWebUrl() string`

GetWebUrl returns the WebUrl field if non-nil, zero value otherwise.

### GetWebUrlOk

`func (o *BasicNotification) GetWebUrlOk() (*string, bool)`

GetWebUrlOk returns a tuple with the WebUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebUrl

`func (o *BasicNotification) SetWebUrl(v string)`

SetWebUrl sets WebUrl field to given value.

### HasWebUrl

`func (o *BasicNotification) HasWebUrl() bool`

HasWebUrl returns a boolean if a field has been set.

### SetWebUrlNil

`func (o *BasicNotification) SetWebUrlNil(b bool)`

 SetWebUrlNil sets the value for WebUrl to be an explicit nil

### UnsetWebUrl
`func (o *BasicNotification) UnsetWebUrl()`

UnsetWebUrl ensures that no value is present for WebUrl, not even an explicit nil
### GetAppUrl

`func (o *BasicNotification) GetAppUrl() string`

GetAppUrl returns the AppUrl field if non-nil, zero value otherwise.

### GetAppUrlOk

`func (o *BasicNotification) GetAppUrlOk() (*string, bool)`

GetAppUrlOk returns a tuple with the AppUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppUrl

`func (o *BasicNotification) SetAppUrl(v string)`

SetAppUrl sets AppUrl field to given value.

### HasAppUrl

`func (o *BasicNotification) HasAppUrl() bool`

HasAppUrl returns a boolean if a field has been set.

### SetAppUrlNil

`func (o *BasicNotification) SetAppUrlNil(b bool)`

 SetAppUrlNil sets the value for AppUrl to be an explicit nil

### UnsetAppUrl
`func (o *BasicNotification) UnsetAppUrl()`

UnsetAppUrl ensures that no value is present for AppUrl, not even an explicit nil
### GetIosAttachments

`func (o *BasicNotification) GetIosAttachments() map[string]interface{}`

GetIosAttachments returns the IosAttachments field if non-nil, zero value otherwise.

### GetIosAttachmentsOk

`func (o *BasicNotification) GetIosAttachmentsOk() (*map[string]interface{}, bool)`

GetIosAttachmentsOk returns a tuple with the IosAttachments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIosAttachments

`func (o *BasicNotification) SetIosAttachments(v map[string]interface{})`

SetIosAttachments sets IosAttachments field to given value.

### HasIosAttachments

`func (o *BasicNotification) HasIosAttachments() bool`

HasIosAttachments returns a boolean if a field has been set.

### SetIosAttachmentsNil

`func (o *BasicNotification) SetIosAttachmentsNil(b bool)`

 SetIosAttachmentsNil sets the value for IosAttachments to be an explicit nil

### UnsetIosAttachments
`func (o *BasicNotification) UnsetIosAttachments()`

UnsetIosAttachments ensures that no value is present for IosAttachments, not even an explicit nil
### GetTemplateId

`func (o *BasicNotification) GetTemplateId() string`

GetTemplateId returns the TemplateId field if non-nil, zero value otherwise.

### GetTemplateIdOk

`func (o *BasicNotification) GetTemplateIdOk() (*string, bool)`

GetTemplateIdOk returns a tuple with the TemplateId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplateId

`func (o *BasicNotification) SetTemplateId(v string)`

SetTemplateId sets TemplateId field to given value.

### HasTemplateId

`func (o *BasicNotification) HasTemplateId() bool`

HasTemplateId returns a boolean if a field has been set.

### SetTemplateIdNil

`func (o *BasicNotification) SetTemplateIdNil(b bool)`

 SetTemplateIdNil sets the value for TemplateId to be an explicit nil

### UnsetTemplateId
`func (o *BasicNotification) UnsetTemplateId()`

UnsetTemplateId ensures that no value is present for TemplateId, not even an explicit nil
### GetContentAvailable

`func (o *BasicNotification) GetContentAvailable() bool`

GetContentAvailable returns the ContentAvailable field if non-nil, zero value otherwise.

### GetContentAvailableOk

`func (o *BasicNotification) GetContentAvailableOk() (*bool, bool)`

GetContentAvailableOk returns a tuple with the ContentAvailable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentAvailable

`func (o *BasicNotification) SetContentAvailable(v bool)`

SetContentAvailable sets ContentAvailable field to given value.

### HasContentAvailable

`func (o *BasicNotification) HasContentAvailable() bool`

HasContentAvailable returns a boolean if a field has been set.

### SetContentAvailableNil

`func (o *BasicNotification) SetContentAvailableNil(b bool)`

 SetContentAvailableNil sets the value for ContentAvailable to be an explicit nil

### UnsetContentAvailable
`func (o *BasicNotification) UnsetContentAvailable()`

UnsetContentAvailable ensures that no value is present for ContentAvailable, not even an explicit nil
### GetMutableContent

`func (o *BasicNotification) GetMutableContent() bool`

GetMutableContent returns the MutableContent field if non-nil, zero value otherwise.

### GetMutableContentOk

`func (o *BasicNotification) GetMutableContentOk() (*bool, bool)`

GetMutableContentOk returns a tuple with the MutableContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMutableContent

`func (o *BasicNotification) SetMutableContent(v bool)`

SetMutableContent sets MutableContent field to given value.

### HasMutableContent

`func (o *BasicNotification) HasMutableContent() bool`

HasMutableContent returns a boolean if a field has been set.

### GetTargetContentIdentifier

`func (o *BasicNotification) GetTargetContentIdentifier() string`

GetTargetContentIdentifier returns the TargetContentIdentifier field if non-nil, zero value otherwise.

### GetTargetContentIdentifierOk

`func (o *BasicNotification) GetTargetContentIdentifierOk() (*string, bool)`

GetTargetContentIdentifierOk returns a tuple with the TargetContentIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetContentIdentifier

`func (o *BasicNotification) SetTargetContentIdentifier(v string)`

SetTargetContentIdentifier sets TargetContentIdentifier field to given value.

### HasTargetContentIdentifier

`func (o *BasicNotification) HasTargetContentIdentifier() bool`

HasTargetContentIdentifier returns a boolean if a field has been set.

### SetTargetContentIdentifierNil

`func (o *BasicNotification) SetTargetContentIdentifierNil(b bool)`

 SetTargetContentIdentifierNil sets the value for TargetContentIdentifier to be an explicit nil

### UnsetTargetContentIdentifier
`func (o *BasicNotification) UnsetTargetContentIdentifier()`

UnsetTargetContentIdentifier ensures that no value is present for TargetContentIdentifier, not even an explicit nil
### GetBigPicture

`func (o *BasicNotification) GetBigPicture() string`

GetBigPicture returns the BigPicture field if non-nil, zero value otherwise.

### GetBigPictureOk

`func (o *BasicNotification) GetBigPictureOk() (*string, bool)`

GetBigPictureOk returns a tuple with the BigPicture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBigPicture

`func (o *BasicNotification) SetBigPicture(v string)`

SetBigPicture sets BigPicture field to given value.

### HasBigPicture

`func (o *BasicNotification) HasBigPicture() bool`

HasBigPicture returns a boolean if a field has been set.

### SetBigPictureNil

`func (o *BasicNotification) SetBigPictureNil(b bool)`

 SetBigPictureNil sets the value for BigPicture to be an explicit nil

### UnsetBigPicture
`func (o *BasicNotification) UnsetBigPicture()`

UnsetBigPicture ensures that no value is present for BigPicture, not even an explicit nil
### GetGlobalImage

`func (o *BasicNotification) GetGlobalImage() string`

GetGlobalImage returns the GlobalImage field if non-nil, zero value otherwise.

### GetGlobalImageOk

`func (o *BasicNotification) GetGlobalImageOk() (*string, bool)`

GetGlobalImageOk returns a tuple with the GlobalImage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGlobalImage

`func (o *BasicNotification) SetGlobalImage(v string)`

SetGlobalImage sets GlobalImage field to given value.

### HasGlobalImage

`func (o *BasicNotification) HasGlobalImage() bool`

HasGlobalImage returns a boolean if a field has been set.

### SetGlobalImageNil

`func (o *BasicNotification) SetGlobalImageNil(b bool)`

 SetGlobalImageNil sets the value for GlobalImage to be an explicit nil

### UnsetGlobalImage
`func (o *BasicNotification) UnsetGlobalImage()`

UnsetGlobalImage ensures that no value is present for GlobalImage, not even an explicit nil
### GetHuaweiBigPicture

`func (o *BasicNotification) GetHuaweiBigPicture() string`

GetHuaweiBigPicture returns the HuaweiBigPicture field if non-nil, zero value otherwise.

### GetHuaweiBigPictureOk

`func (o *BasicNotification) GetHuaweiBigPictureOk() (*string, bool)`

GetHuaweiBigPictureOk returns a tuple with the HuaweiBigPicture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiBigPicture

`func (o *BasicNotification) SetHuaweiBigPicture(v string)`

SetHuaweiBigPicture sets HuaweiBigPicture field to given value.

### HasHuaweiBigPicture

`func (o *BasicNotification) HasHuaweiBigPicture() bool`

HasHuaweiBigPicture returns a boolean if a field has been set.

### SetHuaweiBigPictureNil

`func (o *BasicNotification) SetHuaweiBigPictureNil(b bool)`

 SetHuaweiBigPictureNil sets the value for HuaweiBigPicture to be an explicit nil

### UnsetHuaweiBigPicture
`func (o *BasicNotification) UnsetHuaweiBigPicture()`

UnsetHuaweiBigPicture ensures that no value is present for HuaweiBigPicture, not even an explicit nil
### GetAdmBigPicture

`func (o *BasicNotification) GetAdmBigPicture() string`

GetAdmBigPicture returns the AdmBigPicture field if non-nil, zero value otherwise.

### GetAdmBigPictureOk

`func (o *BasicNotification) GetAdmBigPictureOk() (*string, bool)`

GetAdmBigPictureOk returns a tuple with the AdmBigPicture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdmBigPicture

`func (o *BasicNotification) SetAdmBigPicture(v string)`

SetAdmBigPicture sets AdmBigPicture field to given value.

### HasAdmBigPicture

`func (o *BasicNotification) HasAdmBigPicture() bool`

HasAdmBigPicture returns a boolean if a field has been set.

### SetAdmBigPictureNil

`func (o *BasicNotification) SetAdmBigPictureNil(b bool)`

 SetAdmBigPictureNil sets the value for AdmBigPicture to be an explicit nil

### UnsetAdmBigPicture
`func (o *BasicNotification) UnsetAdmBigPicture()`

UnsetAdmBigPicture ensures that no value is present for AdmBigPicture, not even an explicit nil
### GetChromeBigPicture

`func (o *BasicNotification) GetChromeBigPicture() string`

GetChromeBigPicture returns the ChromeBigPicture field if non-nil, zero value otherwise.

### GetChromeBigPictureOk

`func (o *BasicNotification) GetChromeBigPictureOk() (*string, bool)`

GetChromeBigPictureOk returns a tuple with the ChromeBigPicture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChromeBigPicture

`func (o *BasicNotification) SetChromeBigPicture(v string)`

SetChromeBigPicture sets ChromeBigPicture field to given value.

### HasChromeBigPicture

`func (o *BasicNotification) HasChromeBigPicture() bool`

HasChromeBigPicture returns a boolean if a field has been set.

### SetChromeBigPictureNil

`func (o *BasicNotification) SetChromeBigPictureNil(b bool)`

 SetChromeBigPictureNil sets the value for ChromeBigPicture to be an explicit nil

### UnsetChromeBigPicture
`func (o *BasicNotification) UnsetChromeBigPicture()`

UnsetChromeBigPicture ensures that no value is present for ChromeBigPicture, not even an explicit nil
### GetChromeWebImage

`func (o *BasicNotification) GetChromeWebImage() string`

GetChromeWebImage returns the ChromeWebImage field if non-nil, zero value otherwise.

### GetChromeWebImageOk

`func (o *BasicNotification) GetChromeWebImageOk() (*string, bool)`

GetChromeWebImageOk returns a tuple with the ChromeWebImage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChromeWebImage

`func (o *BasicNotification) SetChromeWebImage(v string)`

SetChromeWebImage sets ChromeWebImage field to given value.

### HasChromeWebImage

`func (o *BasicNotification) HasChromeWebImage() bool`

HasChromeWebImage returns a boolean if a field has been set.

### SetChromeWebImageNil

`func (o *BasicNotification) SetChromeWebImageNil(b bool)`

 SetChromeWebImageNil sets the value for ChromeWebImage to be an explicit nil

### UnsetChromeWebImage
`func (o *BasicNotification) UnsetChromeWebImage()`

UnsetChromeWebImage ensures that no value is present for ChromeWebImage, not even an explicit nil
### GetButtons

`func (o *BasicNotification) GetButtons() []Button`

GetButtons returns the Buttons field if non-nil, zero value otherwise.

### GetButtonsOk

`func (o *BasicNotification) GetButtonsOk() (*[]Button, bool)`

GetButtonsOk returns a tuple with the Buttons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetButtons

`func (o *BasicNotification) SetButtons(v []Button)`

SetButtons sets Buttons field to given value.

### HasButtons

`func (o *BasicNotification) HasButtons() bool`

HasButtons returns a boolean if a field has been set.

### SetButtonsNil

`func (o *BasicNotification) SetButtonsNil(b bool)`

 SetButtonsNil sets the value for Buttons to be an explicit nil

### UnsetButtons
`func (o *BasicNotification) UnsetButtons()`

UnsetButtons ensures that no value is present for Buttons, not even an explicit nil
### GetWebButtons

`func (o *BasicNotification) GetWebButtons() []WebButton`

GetWebButtons returns the WebButtons field if non-nil, zero value otherwise.

### GetWebButtonsOk

`func (o *BasicNotification) GetWebButtonsOk() (*[]WebButton, bool)`

GetWebButtonsOk returns a tuple with the WebButtons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebButtons

`func (o *BasicNotification) SetWebButtons(v []WebButton)`

SetWebButtons sets WebButtons field to given value.

### HasWebButtons

`func (o *BasicNotification) HasWebButtons() bool`

HasWebButtons returns a boolean if a field has been set.

### SetWebButtonsNil

`func (o *BasicNotification) SetWebButtonsNil(b bool)`

 SetWebButtonsNil sets the value for WebButtons to be an explicit nil

### UnsetWebButtons
`func (o *BasicNotification) UnsetWebButtons()`

UnsetWebButtons ensures that no value is present for WebButtons, not even an explicit nil
### GetIosCategory

`func (o *BasicNotification) GetIosCategory() string`

GetIosCategory returns the IosCategory field if non-nil, zero value otherwise.

### GetIosCategoryOk

`func (o *BasicNotification) GetIosCategoryOk() (*string, bool)`

GetIosCategoryOk returns a tuple with the IosCategory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIosCategory

`func (o *BasicNotification) SetIosCategory(v string)`

SetIosCategory sets IosCategory field to given value.

### HasIosCategory

`func (o *BasicNotification) HasIosCategory() bool`

HasIosCategory returns a boolean if a field has been set.

### SetIosCategoryNil

`func (o *BasicNotification) SetIosCategoryNil(b bool)`

 SetIosCategoryNil sets the value for IosCategory to be an explicit nil

### UnsetIosCategory
`func (o *BasicNotification) UnsetIosCategory()`

UnsetIosCategory ensures that no value is present for IosCategory, not even an explicit nil
### GetAndroidChannelId

`func (o *BasicNotification) GetAndroidChannelId() string`

GetAndroidChannelId returns the AndroidChannelId field if non-nil, zero value otherwise.

### GetAndroidChannelIdOk

`func (o *BasicNotification) GetAndroidChannelIdOk() (*string, bool)`

GetAndroidChannelIdOk returns a tuple with the AndroidChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAndroidChannelId

`func (o *BasicNotification) SetAndroidChannelId(v string)`

SetAndroidChannelId sets AndroidChannelId field to given value.

### HasAndroidChannelId

`func (o *BasicNotification) HasAndroidChannelId() bool`

HasAndroidChannelId returns a boolean if a field has been set.

### SetAndroidChannelIdNil

`func (o *BasicNotification) SetAndroidChannelIdNil(b bool)`

 SetAndroidChannelIdNil sets the value for AndroidChannelId to be an explicit nil

### UnsetAndroidChannelId
`func (o *BasicNotification) UnsetAndroidChannelId()`

UnsetAndroidChannelId ensures that no value is present for AndroidChannelId, not even an explicit nil
### GetHuaweiChannelId

`func (o *BasicNotification) GetHuaweiChannelId() string`

GetHuaweiChannelId returns the HuaweiChannelId field if non-nil, zero value otherwise.

### GetHuaweiChannelIdOk

`func (o *BasicNotification) GetHuaweiChannelIdOk() (*string, bool)`

GetHuaweiChannelIdOk returns a tuple with the HuaweiChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiChannelId

`func (o *BasicNotification) SetHuaweiChannelId(v string)`

SetHuaweiChannelId sets HuaweiChannelId field to given value.

### HasHuaweiChannelId

`func (o *BasicNotification) HasHuaweiChannelId() bool`

HasHuaweiChannelId returns a boolean if a field has been set.

### SetHuaweiChannelIdNil

`func (o *BasicNotification) SetHuaweiChannelIdNil(b bool)`

 SetHuaweiChannelIdNil sets the value for HuaweiChannelId to be an explicit nil

### UnsetHuaweiChannelId
`func (o *BasicNotification) UnsetHuaweiChannelId()`

UnsetHuaweiChannelId ensures that no value is present for HuaweiChannelId, not even an explicit nil
### GetExistingAndroidChannelId

`func (o *BasicNotification) GetExistingAndroidChannelId() string`

GetExistingAndroidChannelId returns the ExistingAndroidChannelId field if non-nil, zero value otherwise.

### GetExistingAndroidChannelIdOk

`func (o *BasicNotification) GetExistingAndroidChannelIdOk() (*string, bool)`

GetExistingAndroidChannelIdOk returns a tuple with the ExistingAndroidChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExistingAndroidChannelId

`func (o *BasicNotification) SetExistingAndroidChannelId(v string)`

SetExistingAndroidChannelId sets ExistingAndroidChannelId field to given value.

### HasExistingAndroidChannelId

`func (o *BasicNotification) HasExistingAndroidChannelId() bool`

HasExistingAndroidChannelId returns a boolean if a field has been set.

### SetExistingAndroidChannelIdNil

`func (o *BasicNotification) SetExistingAndroidChannelIdNil(b bool)`

 SetExistingAndroidChannelIdNil sets the value for ExistingAndroidChannelId to be an explicit nil

### UnsetExistingAndroidChannelId
`func (o *BasicNotification) UnsetExistingAndroidChannelId()`

UnsetExistingAndroidChannelId ensures that no value is present for ExistingAndroidChannelId, not even an explicit nil
### GetHuaweiExistingChannelId

`func (o *BasicNotification) GetHuaweiExistingChannelId() string`

GetHuaweiExistingChannelId returns the HuaweiExistingChannelId field if non-nil, zero value otherwise.

### GetHuaweiExistingChannelIdOk

`func (o *BasicNotification) GetHuaweiExistingChannelIdOk() (*string, bool)`

GetHuaweiExistingChannelIdOk returns a tuple with the HuaweiExistingChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiExistingChannelId

`func (o *BasicNotification) SetHuaweiExistingChannelId(v string)`

SetHuaweiExistingChannelId sets HuaweiExistingChannelId field to given value.

### HasHuaweiExistingChannelId

`func (o *BasicNotification) HasHuaweiExistingChannelId() bool`

HasHuaweiExistingChannelId returns a boolean if a field has been set.

### SetHuaweiExistingChannelIdNil

`func (o *BasicNotification) SetHuaweiExistingChannelIdNil(b bool)`

 SetHuaweiExistingChannelIdNil sets the value for HuaweiExistingChannelId to be an explicit nil

### UnsetHuaweiExistingChannelId
`func (o *BasicNotification) UnsetHuaweiExistingChannelId()`

UnsetHuaweiExistingChannelId ensures that no value is present for HuaweiExistingChannelId, not even an explicit nil
### GetAndroidBackgroundLayout

`func (o *BasicNotification) GetAndroidBackgroundLayout() BasicNotificationAllOfAndroidBackgroundLayout`

GetAndroidBackgroundLayout returns the AndroidBackgroundLayout field if non-nil, zero value otherwise.

### GetAndroidBackgroundLayoutOk

`func (o *BasicNotification) GetAndroidBackgroundLayoutOk() (*BasicNotificationAllOfAndroidBackgroundLayout, bool)`

GetAndroidBackgroundLayoutOk returns a tuple with the AndroidBackgroundLayout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAndroidBackgroundLayout

`func (o *BasicNotification) SetAndroidBackgroundLayout(v BasicNotificationAllOfAndroidBackgroundLayout)`

SetAndroidBackgroundLayout sets AndroidBackgroundLayout field to given value.

### HasAndroidBackgroundLayout

`func (o *BasicNotification) HasAndroidBackgroundLayout() bool`

HasAndroidBackgroundLayout returns a boolean if a field has been set.

### GetSmallIcon

`func (o *BasicNotification) GetSmallIcon() string`

GetSmallIcon returns the SmallIcon field if non-nil, zero value otherwise.

### GetSmallIconOk

`func (o *BasicNotification) GetSmallIconOk() (*string, bool)`

GetSmallIconOk returns a tuple with the SmallIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSmallIcon

`func (o *BasicNotification) SetSmallIcon(v string)`

SetSmallIcon sets SmallIcon field to given value.

### HasSmallIcon

`func (o *BasicNotification) HasSmallIcon() bool`

HasSmallIcon returns a boolean if a field has been set.

### SetSmallIconNil

`func (o *BasicNotification) SetSmallIconNil(b bool)`

 SetSmallIconNil sets the value for SmallIcon to be an explicit nil

### UnsetSmallIcon
`func (o *BasicNotification) UnsetSmallIcon()`

UnsetSmallIcon ensures that no value is present for SmallIcon, not even an explicit nil
### GetHuaweiSmallIcon

`func (o *BasicNotification) GetHuaweiSmallIcon() string`

GetHuaweiSmallIcon returns the HuaweiSmallIcon field if non-nil, zero value otherwise.

### GetHuaweiSmallIconOk

`func (o *BasicNotification) GetHuaweiSmallIconOk() (*string, bool)`

GetHuaweiSmallIconOk returns a tuple with the HuaweiSmallIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiSmallIcon

`func (o *BasicNotification) SetHuaweiSmallIcon(v string)`

SetHuaweiSmallIcon sets HuaweiSmallIcon field to given value.

### HasHuaweiSmallIcon

`func (o *BasicNotification) HasHuaweiSmallIcon() bool`

HasHuaweiSmallIcon returns a boolean if a field has been set.

### SetHuaweiSmallIconNil

`func (o *BasicNotification) SetHuaweiSmallIconNil(b bool)`

 SetHuaweiSmallIconNil sets the value for HuaweiSmallIcon to be an explicit nil

### UnsetHuaweiSmallIcon
`func (o *BasicNotification) UnsetHuaweiSmallIcon()`

UnsetHuaweiSmallIcon ensures that no value is present for HuaweiSmallIcon, not even an explicit nil
### GetLargeIcon

`func (o *BasicNotification) GetLargeIcon() string`

GetLargeIcon returns the LargeIcon field if non-nil, zero value otherwise.

### GetLargeIconOk

`func (o *BasicNotification) GetLargeIconOk() (*string, bool)`

GetLargeIconOk returns a tuple with the LargeIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLargeIcon

`func (o *BasicNotification) SetLargeIcon(v string)`

SetLargeIcon sets LargeIcon field to given value.

### HasLargeIcon

`func (o *BasicNotification) HasLargeIcon() bool`

HasLargeIcon returns a boolean if a field has been set.

### SetLargeIconNil

`func (o *BasicNotification) SetLargeIconNil(b bool)`

 SetLargeIconNil sets the value for LargeIcon to be an explicit nil

### UnsetLargeIcon
`func (o *BasicNotification) UnsetLargeIcon()`

UnsetLargeIcon ensures that no value is present for LargeIcon, not even an explicit nil
### GetHuaweiLargeIcon

`func (o *BasicNotification) GetHuaweiLargeIcon() string`

GetHuaweiLargeIcon returns the HuaweiLargeIcon field if non-nil, zero value otherwise.

### GetHuaweiLargeIconOk

`func (o *BasicNotification) GetHuaweiLargeIconOk() (*string, bool)`

GetHuaweiLargeIconOk returns a tuple with the HuaweiLargeIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiLargeIcon

`func (o *BasicNotification) SetHuaweiLargeIcon(v string)`

SetHuaweiLargeIcon sets HuaweiLargeIcon field to given value.

### HasHuaweiLargeIcon

`func (o *BasicNotification) HasHuaweiLargeIcon() bool`

HasHuaweiLargeIcon returns a boolean if a field has been set.

### SetHuaweiLargeIconNil

`func (o *BasicNotification) SetHuaweiLargeIconNil(b bool)`

 SetHuaweiLargeIconNil sets the value for HuaweiLargeIcon to be an explicit nil

### UnsetHuaweiLargeIcon
`func (o *BasicNotification) UnsetHuaweiLargeIcon()`

UnsetHuaweiLargeIcon ensures that no value is present for HuaweiLargeIcon, not even an explicit nil
### GetAdmSmallIcon

`func (o *BasicNotification) GetAdmSmallIcon() string`

GetAdmSmallIcon returns the AdmSmallIcon field if non-nil, zero value otherwise.

### GetAdmSmallIconOk

`func (o *BasicNotification) GetAdmSmallIconOk() (*string, bool)`

GetAdmSmallIconOk returns a tuple with the AdmSmallIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdmSmallIcon

`func (o *BasicNotification) SetAdmSmallIcon(v string)`

SetAdmSmallIcon sets AdmSmallIcon field to given value.

### HasAdmSmallIcon

`func (o *BasicNotification) HasAdmSmallIcon() bool`

HasAdmSmallIcon returns a boolean if a field has been set.

### SetAdmSmallIconNil

`func (o *BasicNotification) SetAdmSmallIconNil(b bool)`

 SetAdmSmallIconNil sets the value for AdmSmallIcon to be an explicit nil

### UnsetAdmSmallIcon
`func (o *BasicNotification) UnsetAdmSmallIcon()`

UnsetAdmSmallIcon ensures that no value is present for AdmSmallIcon, not even an explicit nil
### GetAdmLargeIcon

`func (o *BasicNotification) GetAdmLargeIcon() string`

GetAdmLargeIcon returns the AdmLargeIcon field if non-nil, zero value otherwise.

### GetAdmLargeIconOk

`func (o *BasicNotification) GetAdmLargeIconOk() (*string, bool)`

GetAdmLargeIconOk returns a tuple with the AdmLargeIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdmLargeIcon

`func (o *BasicNotification) SetAdmLargeIcon(v string)`

SetAdmLargeIcon sets AdmLargeIcon field to given value.

### HasAdmLargeIcon

`func (o *BasicNotification) HasAdmLargeIcon() bool`

HasAdmLargeIcon returns a boolean if a field has been set.

### SetAdmLargeIconNil

`func (o *BasicNotification) SetAdmLargeIconNil(b bool)`

 SetAdmLargeIconNil sets the value for AdmLargeIcon to be an explicit nil

### UnsetAdmLargeIcon
`func (o *BasicNotification) UnsetAdmLargeIcon()`

UnsetAdmLargeIcon ensures that no value is present for AdmLargeIcon, not even an explicit nil
### GetChromeWebIcon

`func (o *BasicNotification) GetChromeWebIcon() string`

GetChromeWebIcon returns the ChromeWebIcon field if non-nil, zero value otherwise.

### GetChromeWebIconOk

`func (o *BasicNotification) GetChromeWebIconOk() (*string, bool)`

GetChromeWebIconOk returns a tuple with the ChromeWebIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChromeWebIcon

`func (o *BasicNotification) SetChromeWebIcon(v string)`

SetChromeWebIcon sets ChromeWebIcon field to given value.

### HasChromeWebIcon

`func (o *BasicNotification) HasChromeWebIcon() bool`

HasChromeWebIcon returns a boolean if a field has been set.

### SetChromeWebIconNil

`func (o *BasicNotification) SetChromeWebIconNil(b bool)`

 SetChromeWebIconNil sets the value for ChromeWebIcon to be an explicit nil

### UnsetChromeWebIcon
`func (o *BasicNotification) UnsetChromeWebIcon()`

UnsetChromeWebIcon ensures that no value is present for ChromeWebIcon, not even an explicit nil
### GetChromeWebBadge

`func (o *BasicNotification) GetChromeWebBadge() string`

GetChromeWebBadge returns the ChromeWebBadge field if non-nil, zero value otherwise.

### GetChromeWebBadgeOk

`func (o *BasicNotification) GetChromeWebBadgeOk() (*string, bool)`

GetChromeWebBadgeOk returns a tuple with the ChromeWebBadge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChromeWebBadge

`func (o *BasicNotification) SetChromeWebBadge(v string)`

SetChromeWebBadge sets ChromeWebBadge field to given value.

### HasChromeWebBadge

`func (o *BasicNotification) HasChromeWebBadge() bool`

HasChromeWebBadge returns a boolean if a field has been set.

### SetChromeWebBadgeNil

`func (o *BasicNotification) SetChromeWebBadgeNil(b bool)`

 SetChromeWebBadgeNil sets the value for ChromeWebBadge to be an explicit nil

### UnsetChromeWebBadge
`func (o *BasicNotification) UnsetChromeWebBadge()`

UnsetChromeWebBadge ensures that no value is present for ChromeWebBadge, not even an explicit nil
### GetFirefoxIcon

`func (o *BasicNotification) GetFirefoxIcon() string`

GetFirefoxIcon returns the FirefoxIcon field if non-nil, zero value otherwise.

### GetFirefoxIconOk

`func (o *BasicNotification) GetFirefoxIconOk() (*string, bool)`

GetFirefoxIconOk returns a tuple with the FirefoxIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirefoxIcon

`func (o *BasicNotification) SetFirefoxIcon(v string)`

SetFirefoxIcon sets FirefoxIcon field to given value.

### HasFirefoxIcon

`func (o *BasicNotification) HasFirefoxIcon() bool`

HasFirefoxIcon returns a boolean if a field has been set.

### SetFirefoxIconNil

`func (o *BasicNotification) SetFirefoxIconNil(b bool)`

 SetFirefoxIconNil sets the value for FirefoxIcon to be an explicit nil

### UnsetFirefoxIcon
`func (o *BasicNotification) UnsetFirefoxIcon()`

UnsetFirefoxIcon ensures that no value is present for FirefoxIcon, not even an explicit nil
### GetChromeIcon

`func (o *BasicNotification) GetChromeIcon() string`

GetChromeIcon returns the ChromeIcon field if non-nil, zero value otherwise.

### GetChromeIconOk

`func (o *BasicNotification) GetChromeIconOk() (*string, bool)`

GetChromeIconOk returns a tuple with the ChromeIcon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChromeIcon

`func (o *BasicNotification) SetChromeIcon(v string)`

SetChromeIcon sets ChromeIcon field to given value.

### HasChromeIcon

`func (o *BasicNotification) HasChromeIcon() bool`

HasChromeIcon returns a boolean if a field has been set.

### SetChromeIconNil

`func (o *BasicNotification) SetChromeIconNil(b bool)`

 SetChromeIconNil sets the value for ChromeIcon to be an explicit nil

### UnsetChromeIcon
`func (o *BasicNotification) UnsetChromeIcon()`

UnsetChromeIcon ensures that no value is present for ChromeIcon, not even an explicit nil
### GetIosSound

`func (o *BasicNotification) GetIosSound() string`

GetIosSound returns the IosSound field if non-nil, zero value otherwise.

### GetIosSoundOk

`func (o *BasicNotification) GetIosSoundOk() (*string, bool)`

GetIosSoundOk returns a tuple with the IosSound field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIosSound

`func (o *BasicNotification) SetIosSound(v string)`

SetIosSound sets IosSound field to given value.

### HasIosSound

`func (o *BasicNotification) HasIosSound() bool`

HasIosSound returns a boolean if a field has been set.

### SetIosSoundNil

`func (o *BasicNotification) SetIosSoundNil(b bool)`

 SetIosSoundNil sets the value for IosSound to be an explicit nil

### UnsetIosSound
`func (o *BasicNotification) UnsetIosSound()`

UnsetIosSound ensures that no value is present for IosSound, not even an explicit nil
### GetAndroidSound

`func (o *BasicNotification) GetAndroidSound() string`

GetAndroidSound returns the AndroidSound field if non-nil, zero value otherwise.

### GetAndroidSoundOk

`func (o *BasicNotification) GetAndroidSoundOk() (*string, bool)`

GetAndroidSoundOk returns a tuple with the AndroidSound field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAndroidSound

`func (o *BasicNotification) SetAndroidSound(v string)`

SetAndroidSound sets AndroidSound field to given value.

### HasAndroidSound

`func (o *BasicNotification) HasAndroidSound() bool`

HasAndroidSound returns a boolean if a field has been set.

### SetAndroidSoundNil

`func (o *BasicNotification) SetAndroidSoundNil(b bool)`

 SetAndroidSoundNil sets the value for AndroidSound to be an explicit nil

### UnsetAndroidSound
`func (o *BasicNotification) UnsetAndroidSound()`

UnsetAndroidSound ensures that no value is present for AndroidSound, not even an explicit nil
### GetHuaweiSound

`func (o *BasicNotification) GetHuaweiSound() string`

GetHuaweiSound returns the HuaweiSound field if non-nil, zero value otherwise.

### GetHuaweiSoundOk

`func (o *BasicNotification) GetHuaweiSoundOk() (*string, bool)`

GetHuaweiSoundOk returns a tuple with the HuaweiSound field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiSound

`func (o *BasicNotification) SetHuaweiSound(v string)`

SetHuaweiSound sets HuaweiSound field to given value.

### HasHuaweiSound

`func (o *BasicNotification) HasHuaweiSound() bool`

HasHuaweiSound returns a boolean if a field has been set.

### SetHuaweiSoundNil

`func (o *BasicNotification) SetHuaweiSoundNil(b bool)`

 SetHuaweiSoundNil sets the value for HuaweiSound to be an explicit nil

### UnsetHuaweiSound
`func (o *BasicNotification) UnsetHuaweiSound()`

UnsetHuaweiSound ensures that no value is present for HuaweiSound, not even an explicit nil
### GetAdmSound

`func (o *BasicNotification) GetAdmSound() string`

GetAdmSound returns the AdmSound field if non-nil, zero value otherwise.

### GetAdmSoundOk

`func (o *BasicNotification) GetAdmSoundOk() (*string, bool)`

GetAdmSoundOk returns a tuple with the AdmSound field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdmSound

`func (o *BasicNotification) SetAdmSound(v string)`

SetAdmSound sets AdmSound field to given value.

### HasAdmSound

`func (o *BasicNotification) HasAdmSound() bool`

HasAdmSound returns a boolean if a field has been set.

### SetAdmSoundNil

`func (o *BasicNotification) SetAdmSoundNil(b bool)`

 SetAdmSoundNil sets the value for AdmSound to be an explicit nil

### UnsetAdmSound
`func (o *BasicNotification) UnsetAdmSound()`

UnsetAdmSound ensures that no value is present for AdmSound, not even an explicit nil
### GetWpWnsSound

`func (o *BasicNotification) GetWpWnsSound() string`

GetWpWnsSound returns the WpWnsSound field if non-nil, zero value otherwise.

### GetWpWnsSoundOk

`func (o *BasicNotification) GetWpWnsSoundOk() (*string, bool)`

GetWpWnsSoundOk returns a tuple with the WpWnsSound field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWpWnsSound

`func (o *BasicNotification) SetWpWnsSound(v string)`

SetWpWnsSound sets WpWnsSound field to given value.

### HasWpWnsSound

`func (o *BasicNotification) HasWpWnsSound() bool`

HasWpWnsSound returns a boolean if a field has been set.

### SetWpWnsSoundNil

`func (o *BasicNotification) SetWpWnsSoundNil(b bool)`

 SetWpWnsSoundNil sets the value for WpWnsSound to be an explicit nil

### UnsetWpWnsSound
`func (o *BasicNotification) UnsetWpWnsSound()`

UnsetWpWnsSound ensures that no value is present for WpWnsSound, not even an explicit nil
### GetAndroidLedColor

`func (o *BasicNotification) GetAndroidLedColor() string`

GetAndroidLedColor returns the AndroidLedColor field if non-nil, zero value otherwise.

### GetAndroidLedColorOk

`func (o *BasicNotification) GetAndroidLedColorOk() (*string, bool)`

GetAndroidLedColorOk returns a tuple with the AndroidLedColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAndroidLedColor

`func (o *BasicNotification) SetAndroidLedColor(v string)`

SetAndroidLedColor sets AndroidLedColor field to given value.

### HasAndroidLedColor

`func (o *BasicNotification) HasAndroidLedColor() bool`

HasAndroidLedColor returns a boolean if a field has been set.

### SetAndroidLedColorNil

`func (o *BasicNotification) SetAndroidLedColorNil(b bool)`

 SetAndroidLedColorNil sets the value for AndroidLedColor to be an explicit nil

### UnsetAndroidLedColor
`func (o *BasicNotification) UnsetAndroidLedColor()`

UnsetAndroidLedColor ensures that no value is present for AndroidLedColor, not even an explicit nil
### GetHuaweiLedColor

`func (o *BasicNotification) GetHuaweiLedColor() string`

GetHuaweiLedColor returns the HuaweiLedColor field if non-nil, zero value otherwise.

### GetHuaweiLedColorOk

`func (o *BasicNotification) GetHuaweiLedColorOk() (*string, bool)`

GetHuaweiLedColorOk returns a tuple with the HuaweiLedColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiLedColor

`func (o *BasicNotification) SetHuaweiLedColor(v string)`

SetHuaweiLedColor sets HuaweiLedColor field to given value.

### HasHuaweiLedColor

`func (o *BasicNotification) HasHuaweiLedColor() bool`

HasHuaweiLedColor returns a boolean if a field has been set.

### SetHuaweiLedColorNil

`func (o *BasicNotification) SetHuaweiLedColorNil(b bool)`

 SetHuaweiLedColorNil sets the value for HuaweiLedColor to be an explicit nil

### UnsetHuaweiLedColor
`func (o *BasicNotification) UnsetHuaweiLedColor()`

UnsetHuaweiLedColor ensures that no value is present for HuaweiLedColor, not even an explicit nil
### GetAndroidAccentColor

`func (o *BasicNotification) GetAndroidAccentColor() string`

GetAndroidAccentColor returns the AndroidAccentColor field if non-nil, zero value otherwise.

### GetAndroidAccentColorOk

`func (o *BasicNotification) GetAndroidAccentColorOk() (*string, bool)`

GetAndroidAccentColorOk returns a tuple with the AndroidAccentColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAndroidAccentColor

`func (o *BasicNotification) SetAndroidAccentColor(v string)`

SetAndroidAccentColor sets AndroidAccentColor field to given value.

### HasAndroidAccentColor

`func (o *BasicNotification) HasAndroidAccentColor() bool`

HasAndroidAccentColor returns a boolean if a field has been set.

### SetAndroidAccentColorNil

`func (o *BasicNotification) SetAndroidAccentColorNil(b bool)`

 SetAndroidAccentColorNil sets the value for AndroidAccentColor to be an explicit nil

### UnsetAndroidAccentColor
`func (o *BasicNotification) UnsetAndroidAccentColor()`

UnsetAndroidAccentColor ensures that no value is present for AndroidAccentColor, not even an explicit nil
### GetHuaweiAccentColor

`func (o *BasicNotification) GetHuaweiAccentColor() string`

GetHuaweiAccentColor returns the HuaweiAccentColor field if non-nil, zero value otherwise.

### GetHuaweiAccentColorOk

`func (o *BasicNotification) GetHuaweiAccentColorOk() (*string, bool)`

GetHuaweiAccentColorOk returns a tuple with the HuaweiAccentColor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiAccentColor

`func (o *BasicNotification) SetHuaweiAccentColor(v string)`

SetHuaweiAccentColor sets HuaweiAccentColor field to given value.

### HasHuaweiAccentColor

`func (o *BasicNotification) HasHuaweiAccentColor() bool`

HasHuaweiAccentColor returns a boolean if a field has been set.

### SetHuaweiAccentColorNil

`func (o *BasicNotification) SetHuaweiAccentColorNil(b bool)`

 SetHuaweiAccentColorNil sets the value for HuaweiAccentColor to be an explicit nil

### UnsetHuaweiAccentColor
`func (o *BasicNotification) UnsetHuaweiAccentColor()`

UnsetHuaweiAccentColor ensures that no value is present for HuaweiAccentColor, not even an explicit nil
### GetAndroidVisibility

`func (o *BasicNotification) GetAndroidVisibility() int32`

GetAndroidVisibility returns the AndroidVisibility field if non-nil, zero value otherwise.

### GetAndroidVisibilityOk

`func (o *BasicNotification) GetAndroidVisibilityOk() (*int32, bool)`

GetAndroidVisibilityOk returns a tuple with the AndroidVisibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAndroidVisibility

`func (o *BasicNotification) SetAndroidVisibility(v int32)`

SetAndroidVisibility sets AndroidVisibility field to given value.

### HasAndroidVisibility

`func (o *BasicNotification) HasAndroidVisibility() bool`

HasAndroidVisibility returns a boolean if a field has been set.

### SetAndroidVisibilityNil

`func (o *BasicNotification) SetAndroidVisibilityNil(b bool)`

 SetAndroidVisibilityNil sets the value for AndroidVisibility to be an explicit nil

### UnsetAndroidVisibility
`func (o *BasicNotification) UnsetAndroidVisibility()`

UnsetAndroidVisibility ensures that no value is present for AndroidVisibility, not even an explicit nil
### GetHuaweiVisibility

`func (o *BasicNotification) GetHuaweiVisibility() int32`

GetHuaweiVisibility returns the HuaweiVisibility field if non-nil, zero value otherwise.

### GetHuaweiVisibilityOk

`func (o *BasicNotification) GetHuaweiVisibilityOk() (*int32, bool)`

GetHuaweiVisibilityOk returns a tuple with the HuaweiVisibility field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiVisibility

`func (o *BasicNotification) SetHuaweiVisibility(v int32)`

SetHuaweiVisibility sets HuaweiVisibility field to given value.

### HasHuaweiVisibility

`func (o *BasicNotification) HasHuaweiVisibility() bool`

HasHuaweiVisibility returns a boolean if a field has been set.

### SetHuaweiVisibilityNil

`func (o *BasicNotification) SetHuaweiVisibilityNil(b bool)`

 SetHuaweiVisibilityNil sets the value for HuaweiVisibility to be an explicit nil

### UnsetHuaweiVisibility
`func (o *BasicNotification) UnsetHuaweiVisibility()`

UnsetHuaweiVisibility ensures that no value is present for HuaweiVisibility, not even an explicit nil
### GetIosBadgeType

`func (o *BasicNotification) GetIosBadgeType() string`

GetIosBadgeType returns the IosBadgeType field if non-nil, zero value otherwise.

### GetIosBadgeTypeOk

`func (o *BasicNotification) GetIosBadgeTypeOk() (*string, bool)`

GetIosBadgeTypeOk returns a tuple with the IosBadgeType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIosBadgeType

`func (o *BasicNotification) SetIosBadgeType(v string)`

SetIosBadgeType sets IosBadgeType field to given value.

### HasIosBadgeType

`func (o *BasicNotification) HasIosBadgeType() bool`

HasIosBadgeType returns a boolean if a field has been set.

### SetIosBadgeTypeNil

`func (o *BasicNotification) SetIosBadgeTypeNil(b bool)`

 SetIosBadgeTypeNil sets the value for IosBadgeType to be an explicit nil

### UnsetIosBadgeType
`func (o *BasicNotification) UnsetIosBadgeType()`

UnsetIosBadgeType ensures that no value is present for IosBadgeType, not even an explicit nil
### GetIosBadgeCount

`func (o *BasicNotification) GetIosBadgeCount() int32`

GetIosBadgeCount returns the IosBadgeCount field if non-nil, zero value otherwise.

### GetIosBadgeCountOk

`func (o *BasicNotification) GetIosBadgeCountOk() (*int32, bool)`

GetIosBadgeCountOk returns a tuple with the IosBadgeCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIosBadgeCount

`func (o *BasicNotification) SetIosBadgeCount(v int32)`

SetIosBadgeCount sets IosBadgeCount field to given value.

### HasIosBadgeCount

`func (o *BasicNotification) HasIosBadgeCount() bool`

HasIosBadgeCount returns a boolean if a field has been set.

### SetIosBadgeCountNil

`func (o *BasicNotification) SetIosBadgeCountNil(b bool)`

 SetIosBadgeCountNil sets the value for IosBadgeCount to be an explicit nil

### UnsetIosBadgeCount
`func (o *BasicNotification) UnsetIosBadgeCount()`

UnsetIosBadgeCount ensures that no value is present for IosBadgeCount, not even an explicit nil
### GetCollapseId

`func (o *BasicNotification) GetCollapseId() string`

GetCollapseId returns the CollapseId field if non-nil, zero value otherwise.

### GetCollapseIdOk

`func (o *BasicNotification) GetCollapseIdOk() (*string, bool)`

GetCollapseIdOk returns a tuple with the CollapseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCollapseId

`func (o *BasicNotification) SetCollapseId(v string)`

SetCollapseId sets CollapseId field to given value.

### HasCollapseId

`func (o *BasicNotification) HasCollapseId() bool`

HasCollapseId returns a boolean if a field has been set.

### GetWebPushTopic

`func (o *BasicNotification) GetWebPushTopic() string`

GetWebPushTopic returns the WebPushTopic field if non-nil, zero value otherwise.

### GetWebPushTopicOk

`func (o *BasicNotification) GetWebPushTopicOk() (*string, bool)`

GetWebPushTopicOk returns a tuple with the WebPushTopic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebPushTopic

`func (o *BasicNotification) SetWebPushTopic(v string)`

SetWebPushTopic sets WebPushTopic field to given value.

### HasWebPushTopic

`func (o *BasicNotification) HasWebPushTopic() bool`

HasWebPushTopic returns a boolean if a field has been set.

### SetWebPushTopicNil

`func (o *BasicNotification) SetWebPushTopicNil(b bool)`

 SetWebPushTopicNil sets the value for WebPushTopic to be an explicit nil

### UnsetWebPushTopic
`func (o *BasicNotification) UnsetWebPushTopic()`

UnsetWebPushTopic ensures that no value is present for WebPushTopic, not even an explicit nil
### GetApnsAlert

`func (o *BasicNotification) GetApnsAlert() map[string]interface{}`

GetApnsAlert returns the ApnsAlert field if non-nil, zero value otherwise.

### GetApnsAlertOk

`func (o *BasicNotification) GetApnsAlertOk() (*map[string]interface{}, bool)`

GetApnsAlertOk returns a tuple with the ApnsAlert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApnsAlert

`func (o *BasicNotification) SetApnsAlert(v map[string]interface{})`

SetApnsAlert sets ApnsAlert field to given value.

### HasApnsAlert

`func (o *BasicNotification) HasApnsAlert() bool`

HasApnsAlert returns a boolean if a field has been set.

### SetApnsAlertNil

`func (o *BasicNotification) SetApnsAlertNil(b bool)`

 SetApnsAlertNil sets the value for ApnsAlert to be an explicit nil

### UnsetApnsAlert
`func (o *BasicNotification) UnsetApnsAlert()`

UnsetApnsAlert ensures that no value is present for ApnsAlert, not even an explicit nil
### GetDelayedOption

`func (o *BasicNotification) GetDelayedOption() string`

GetDelayedOption returns the DelayedOption field if non-nil, zero value otherwise.

### GetDelayedOptionOk

`func (o *BasicNotification) GetDelayedOptionOk() (*string, bool)`

GetDelayedOptionOk returns a tuple with the DelayedOption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelayedOption

`func (o *BasicNotification) SetDelayedOption(v string)`

SetDelayedOption sets DelayedOption field to given value.

### HasDelayedOption

`func (o *BasicNotification) HasDelayedOption() bool`

HasDelayedOption returns a boolean if a field has been set.

### SetDelayedOptionNil

`func (o *BasicNotification) SetDelayedOptionNil(b bool)`

 SetDelayedOptionNil sets the value for DelayedOption to be an explicit nil

### UnsetDelayedOption
`func (o *BasicNotification) UnsetDelayedOption()`

UnsetDelayedOption ensures that no value is present for DelayedOption, not even an explicit nil
### GetDeliveryTimeOfDay

`func (o *BasicNotification) GetDeliveryTimeOfDay() string`

GetDeliveryTimeOfDay returns the DeliveryTimeOfDay field if non-nil, zero value otherwise.

### GetDeliveryTimeOfDayOk

`func (o *BasicNotification) GetDeliveryTimeOfDayOk() (*string, bool)`

GetDeliveryTimeOfDayOk returns a tuple with the DeliveryTimeOfDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryTimeOfDay

`func (o *BasicNotification) SetDeliveryTimeOfDay(v string)`

SetDeliveryTimeOfDay sets DeliveryTimeOfDay field to given value.

### HasDeliveryTimeOfDay

`func (o *BasicNotification) HasDeliveryTimeOfDay() bool`

HasDeliveryTimeOfDay returns a boolean if a field has been set.

### SetDeliveryTimeOfDayNil

`func (o *BasicNotification) SetDeliveryTimeOfDayNil(b bool)`

 SetDeliveryTimeOfDayNil sets the value for DeliveryTimeOfDay to be an explicit nil

### UnsetDeliveryTimeOfDay
`func (o *BasicNotification) UnsetDeliveryTimeOfDay()`

UnsetDeliveryTimeOfDay ensures that no value is present for DeliveryTimeOfDay, not even an explicit nil
### GetTtl

`func (o *BasicNotification) GetTtl() int32`

GetTtl returns the Ttl field if non-nil, zero value otherwise.

### GetTtlOk

`func (o *BasicNotification) GetTtlOk() (*int32, bool)`

GetTtlOk returns a tuple with the Ttl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTtl

`func (o *BasicNotification) SetTtl(v int32)`

SetTtl sets Ttl field to given value.

### HasTtl

`func (o *BasicNotification) HasTtl() bool`

HasTtl returns a boolean if a field has been set.

### SetTtlNil

`func (o *BasicNotification) SetTtlNil(b bool)`

 SetTtlNil sets the value for Ttl to be an explicit nil

### UnsetTtl
`func (o *BasicNotification) UnsetTtl()`

UnsetTtl ensures that no value is present for Ttl, not even an explicit nil
### GetPriority

`func (o *BasicNotification) GetPriority() int32`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *BasicNotification) GetPriorityOk() (*int32, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *BasicNotification) SetPriority(v int32)`

SetPriority sets Priority field to given value.

### HasPriority

`func (o *BasicNotification) HasPriority() bool`

HasPriority returns a boolean if a field has been set.

### SetPriorityNil

`func (o *BasicNotification) SetPriorityNil(b bool)`

 SetPriorityNil sets the value for Priority to be an explicit nil

### UnsetPriority
`func (o *BasicNotification) UnsetPriority()`

UnsetPriority ensures that no value is present for Priority, not even an explicit nil
### GetApnsPushTypeOverride

`func (o *BasicNotification) GetApnsPushTypeOverride() string`

GetApnsPushTypeOverride returns the ApnsPushTypeOverride field if non-nil, zero value otherwise.

### GetApnsPushTypeOverrideOk

`func (o *BasicNotification) GetApnsPushTypeOverrideOk() (*string, bool)`

GetApnsPushTypeOverrideOk returns a tuple with the ApnsPushTypeOverride field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApnsPushTypeOverride

`func (o *BasicNotification) SetApnsPushTypeOverride(v string)`

SetApnsPushTypeOverride sets ApnsPushTypeOverride field to given value.

### HasApnsPushTypeOverride

`func (o *BasicNotification) HasApnsPushTypeOverride() bool`

HasApnsPushTypeOverride returns a boolean if a field has been set.

### GetThrottleRatePerMinute

`func (o *BasicNotification) GetThrottleRatePerMinute() string`

GetThrottleRatePerMinute returns the ThrottleRatePerMinute field if non-nil, zero value otherwise.

### GetThrottleRatePerMinuteOk

`func (o *BasicNotification) GetThrottleRatePerMinuteOk() (*string, bool)`

GetThrottleRatePerMinuteOk returns a tuple with the ThrottleRatePerMinute field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThrottleRatePerMinute

`func (o *BasicNotification) SetThrottleRatePerMinute(v string)`

SetThrottleRatePerMinute sets ThrottleRatePerMinute field to given value.

### HasThrottleRatePerMinute

`func (o *BasicNotification) HasThrottleRatePerMinute() bool`

HasThrottleRatePerMinute returns a boolean if a field has been set.

### SetThrottleRatePerMinuteNil

`func (o *BasicNotification) SetThrottleRatePerMinuteNil(b bool)`

 SetThrottleRatePerMinuteNil sets the value for ThrottleRatePerMinute to be an explicit nil

### UnsetThrottleRatePerMinute
`func (o *BasicNotification) UnsetThrottleRatePerMinute()`

UnsetThrottleRatePerMinute ensures that no value is present for ThrottleRatePerMinute, not even an explicit nil
### GetAndroidGroup

`func (o *BasicNotification) GetAndroidGroup() string`

GetAndroidGroup returns the AndroidGroup field if non-nil, zero value otherwise.

### GetAndroidGroupOk

`func (o *BasicNotification) GetAndroidGroupOk() (*string, bool)`

GetAndroidGroupOk returns a tuple with the AndroidGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAndroidGroup

`func (o *BasicNotification) SetAndroidGroup(v string)`

SetAndroidGroup sets AndroidGroup field to given value.

### HasAndroidGroup

`func (o *BasicNotification) HasAndroidGroup() bool`

HasAndroidGroup returns a boolean if a field has been set.

### SetAndroidGroupNil

`func (o *BasicNotification) SetAndroidGroupNil(b bool)`

 SetAndroidGroupNil sets the value for AndroidGroup to be an explicit nil

### UnsetAndroidGroup
`func (o *BasicNotification) UnsetAndroidGroup()`

UnsetAndroidGroup ensures that no value is present for AndroidGroup, not even an explicit nil
### GetAndroidGroupMessage

`func (o *BasicNotification) GetAndroidGroupMessage() string`

GetAndroidGroupMessage returns the AndroidGroupMessage field if non-nil, zero value otherwise.

### GetAndroidGroupMessageOk

`func (o *BasicNotification) GetAndroidGroupMessageOk() (*string, bool)`

GetAndroidGroupMessageOk returns a tuple with the AndroidGroupMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAndroidGroupMessage

`func (o *BasicNotification) SetAndroidGroupMessage(v string)`

SetAndroidGroupMessage sets AndroidGroupMessage field to given value.

### HasAndroidGroupMessage

`func (o *BasicNotification) HasAndroidGroupMessage() bool`

HasAndroidGroupMessage returns a boolean if a field has been set.

### SetAndroidGroupMessageNil

`func (o *BasicNotification) SetAndroidGroupMessageNil(b bool)`

 SetAndroidGroupMessageNil sets the value for AndroidGroupMessage to be an explicit nil

### UnsetAndroidGroupMessage
`func (o *BasicNotification) UnsetAndroidGroupMessage()`

UnsetAndroidGroupMessage ensures that no value is present for AndroidGroupMessage, not even an explicit nil
### GetAdmGroup

`func (o *BasicNotification) GetAdmGroup() string`

GetAdmGroup returns the AdmGroup field if non-nil, zero value otherwise.

### GetAdmGroupOk

`func (o *BasicNotification) GetAdmGroupOk() (*string, bool)`

GetAdmGroupOk returns a tuple with the AdmGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdmGroup

`func (o *BasicNotification) SetAdmGroup(v string)`

SetAdmGroup sets AdmGroup field to given value.

### HasAdmGroup

`func (o *BasicNotification) HasAdmGroup() bool`

HasAdmGroup returns a boolean if a field has been set.

### SetAdmGroupNil

`func (o *BasicNotification) SetAdmGroupNil(b bool)`

 SetAdmGroupNil sets the value for AdmGroup to be an explicit nil

### UnsetAdmGroup
`func (o *BasicNotification) UnsetAdmGroup()`

UnsetAdmGroup ensures that no value is present for AdmGroup, not even an explicit nil
### GetAdmGroupMessage

`func (o *BasicNotification) GetAdmGroupMessage() map[string]interface{}`

GetAdmGroupMessage returns the AdmGroupMessage field if non-nil, zero value otherwise.

### GetAdmGroupMessageOk

`func (o *BasicNotification) GetAdmGroupMessageOk() (*map[string]interface{}, bool)`

GetAdmGroupMessageOk returns a tuple with the AdmGroupMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdmGroupMessage

`func (o *BasicNotification) SetAdmGroupMessage(v map[string]interface{})`

SetAdmGroupMessage sets AdmGroupMessage field to given value.

### HasAdmGroupMessage

`func (o *BasicNotification) HasAdmGroupMessage() bool`

HasAdmGroupMessage returns a boolean if a field has been set.

### SetAdmGroupMessageNil

`func (o *BasicNotification) SetAdmGroupMessageNil(b bool)`

 SetAdmGroupMessageNil sets the value for AdmGroupMessage to be an explicit nil

### UnsetAdmGroupMessage
`func (o *BasicNotification) UnsetAdmGroupMessage()`

UnsetAdmGroupMessage ensures that no value is present for AdmGroupMessage, not even an explicit nil
### GetThreadId

`func (o *BasicNotification) GetThreadId() string`

GetThreadId returns the ThreadId field if non-nil, zero value otherwise.

### GetThreadIdOk

`func (o *BasicNotification) GetThreadIdOk() (*string, bool)`

GetThreadIdOk returns a tuple with the ThreadId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThreadId

`func (o *BasicNotification) SetThreadId(v string)`

SetThreadId sets ThreadId field to given value.

### HasThreadId

`func (o *BasicNotification) HasThreadId() bool`

HasThreadId returns a boolean if a field has been set.

### SetThreadIdNil

`func (o *BasicNotification) SetThreadIdNil(b bool)`

 SetThreadIdNil sets the value for ThreadId to be an explicit nil

### UnsetThreadId
`func (o *BasicNotification) UnsetThreadId()`

UnsetThreadId ensures that no value is present for ThreadId, not even an explicit nil
### GetSummaryArg

`func (o *BasicNotification) GetSummaryArg() string`

GetSummaryArg returns the SummaryArg field if non-nil, zero value otherwise.

### GetSummaryArgOk

`func (o *BasicNotification) GetSummaryArgOk() (*string, bool)`

GetSummaryArgOk returns a tuple with the SummaryArg field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummaryArg

`func (o *BasicNotification) SetSummaryArg(v string)`

SetSummaryArg sets SummaryArg field to given value.

### HasSummaryArg

`func (o *BasicNotification) HasSummaryArg() bool`

HasSummaryArg returns a boolean if a field has been set.

### GetSummaryArgCount

`func (o *BasicNotification) GetSummaryArgCount() int32`

GetSummaryArgCount returns the SummaryArgCount field if non-nil, zero value otherwise.

### GetSummaryArgCountOk

`func (o *BasicNotification) GetSummaryArgCountOk() (*int32, bool)`

GetSummaryArgCountOk returns a tuple with the SummaryArgCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummaryArgCount

`func (o *BasicNotification) SetSummaryArgCount(v int32)`

SetSummaryArgCount sets SummaryArgCount field to given value.

### HasSummaryArgCount

`func (o *BasicNotification) HasSummaryArgCount() bool`

HasSummaryArgCount returns a boolean if a field has been set.

### GetIosRelevanceScore

`func (o *BasicNotification) GetIosRelevanceScore() float32`

GetIosRelevanceScore returns the IosRelevanceScore field if non-nil, zero value otherwise.

### GetIosRelevanceScoreOk

`func (o *BasicNotification) GetIosRelevanceScoreOk() (*float32, bool)`

GetIosRelevanceScoreOk returns a tuple with the IosRelevanceScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIosRelevanceScore

`func (o *BasicNotification) SetIosRelevanceScore(v float32)`

SetIosRelevanceScore sets IosRelevanceScore field to given value.

### HasIosRelevanceScore

`func (o *BasicNotification) HasIosRelevanceScore() bool`

HasIosRelevanceScore returns a boolean if a field has been set.

### SetIosRelevanceScoreNil

`func (o *BasicNotification) SetIosRelevanceScoreNil(b bool)`

 SetIosRelevanceScoreNil sets the value for IosRelevanceScore to be an explicit nil

### UnsetIosRelevanceScore
`func (o *BasicNotification) UnsetIosRelevanceScore()`

UnsetIosRelevanceScore ensures that no value is present for IosRelevanceScore, not even an explicit nil
### GetIosInterruptionLevel

`func (o *BasicNotification) GetIosInterruptionLevel() string`

GetIosInterruptionLevel returns the IosInterruptionLevel field if non-nil, zero value otherwise.

### GetIosInterruptionLevelOk

`func (o *BasicNotification) GetIosInterruptionLevelOk() (*string, bool)`

GetIosInterruptionLevelOk returns a tuple with the IosInterruptionLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIosInterruptionLevel

`func (o *BasicNotification) SetIosInterruptionLevel(v string)`

SetIosInterruptionLevel sets IosInterruptionLevel field to given value.

### HasIosInterruptionLevel

`func (o *BasicNotification) HasIosInterruptionLevel() bool`

HasIosInterruptionLevel returns a boolean if a field has been set.

### SetIosInterruptionLevelNil

`func (o *BasicNotification) SetIosInterruptionLevelNil(b bool)`

 SetIosInterruptionLevelNil sets the value for IosInterruptionLevel to be an explicit nil

### UnsetIosInterruptionLevel
`func (o *BasicNotification) UnsetIosInterruptionLevel()`

UnsetIosInterruptionLevel ensures that no value is present for IosInterruptionLevel, not even an explicit nil
### GetEmailSubject

`func (o *BasicNotification) GetEmailSubject() string`

GetEmailSubject returns the EmailSubject field if non-nil, zero value otherwise.

### GetEmailSubjectOk

`func (o *BasicNotification) GetEmailSubjectOk() (*string, bool)`

GetEmailSubjectOk returns a tuple with the EmailSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailSubject

`func (o *BasicNotification) SetEmailSubject(v string)`

SetEmailSubject sets EmailSubject field to given value.

### HasEmailSubject

`func (o *BasicNotification) HasEmailSubject() bool`

HasEmailSubject returns a boolean if a field has been set.

### SetEmailSubjectNil

`func (o *BasicNotification) SetEmailSubjectNil(b bool)`

 SetEmailSubjectNil sets the value for EmailSubject to be an explicit nil

### UnsetEmailSubject
`func (o *BasicNotification) UnsetEmailSubject()`

UnsetEmailSubject ensures that no value is present for EmailSubject, not even an explicit nil
### GetEmailBody

`func (o *BasicNotification) GetEmailBody() string`

GetEmailBody returns the EmailBody field if non-nil, zero value otherwise.

### GetEmailBodyOk

`func (o *BasicNotification) GetEmailBodyOk() (*string, bool)`

GetEmailBodyOk returns a tuple with the EmailBody field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailBody

`func (o *BasicNotification) SetEmailBody(v string)`

SetEmailBody sets EmailBody field to given value.

### HasEmailBody

`func (o *BasicNotification) HasEmailBody() bool`

HasEmailBody returns a boolean if a field has been set.

### GetEmailFromName

`func (o *BasicNotification) GetEmailFromName() string`

GetEmailFromName returns the EmailFromName field if non-nil, zero value otherwise.

### GetEmailFromNameOk

`func (o *BasicNotification) GetEmailFromNameOk() (*string, bool)`

GetEmailFromNameOk returns a tuple with the EmailFromName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailFromName

`func (o *BasicNotification) SetEmailFromName(v string)`

SetEmailFromName sets EmailFromName field to given value.

### HasEmailFromName

`func (o *BasicNotification) HasEmailFromName() bool`

HasEmailFromName returns a boolean if a field has been set.

### SetEmailFromNameNil

`func (o *BasicNotification) SetEmailFromNameNil(b bool)`

 SetEmailFromNameNil sets the value for EmailFromName to be an explicit nil

### UnsetEmailFromName
`func (o *BasicNotification) UnsetEmailFromName()`

UnsetEmailFromName ensures that no value is present for EmailFromName, not even an explicit nil
### GetEmailFromAddress

`func (o *BasicNotification) GetEmailFromAddress() string`

GetEmailFromAddress returns the EmailFromAddress field if non-nil, zero value otherwise.

### GetEmailFromAddressOk

`func (o *BasicNotification) GetEmailFromAddressOk() (*string, bool)`

GetEmailFromAddressOk returns a tuple with the EmailFromAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailFromAddress

`func (o *BasicNotification) SetEmailFromAddress(v string)`

SetEmailFromAddress sets EmailFromAddress field to given value.

### HasEmailFromAddress

`func (o *BasicNotification) HasEmailFromAddress() bool`

HasEmailFromAddress returns a boolean if a field has been set.

### SetEmailFromAddressNil

`func (o *BasicNotification) SetEmailFromAddressNil(b bool)`

 SetEmailFromAddressNil sets the value for EmailFromAddress to be an explicit nil

### UnsetEmailFromAddress
`func (o *BasicNotification) UnsetEmailFromAddress()`

UnsetEmailFromAddress ensures that no value is present for EmailFromAddress, not even an explicit nil
### GetEmailReplyToAddress

`func (o *BasicNotification) GetEmailReplyToAddress() string`

GetEmailReplyToAddress returns the EmailReplyToAddress field if non-nil, zero value otherwise.

### GetEmailReplyToAddressOk

`func (o *BasicNotification) GetEmailReplyToAddressOk() (*string, bool)`

GetEmailReplyToAddressOk returns a tuple with the EmailReplyToAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailReplyToAddress

`func (o *BasicNotification) SetEmailReplyToAddress(v string)`

SetEmailReplyToAddress sets EmailReplyToAddress field to given value.

### HasEmailReplyToAddress

`func (o *BasicNotification) HasEmailReplyToAddress() bool`

HasEmailReplyToAddress returns a boolean if a field has been set.

### SetEmailReplyToAddressNil

`func (o *BasicNotification) SetEmailReplyToAddressNil(b bool)`

 SetEmailReplyToAddressNil sets the value for EmailReplyToAddress to be an explicit nil

### UnsetEmailReplyToAddress
`func (o *BasicNotification) UnsetEmailReplyToAddress()`

UnsetEmailReplyToAddress ensures that no value is present for EmailReplyToAddress, not even an explicit nil
### GetEmailPreheader

`func (o *BasicNotification) GetEmailPreheader() string`

GetEmailPreheader returns the EmailPreheader field if non-nil, zero value otherwise.

### GetEmailPreheaderOk

`func (o *BasicNotification) GetEmailPreheaderOk() (*string, bool)`

GetEmailPreheaderOk returns a tuple with the EmailPreheader field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailPreheader

`func (o *BasicNotification) SetEmailPreheader(v string)`

SetEmailPreheader sets EmailPreheader field to given value.

### HasEmailPreheader

`func (o *BasicNotification) HasEmailPreheader() bool`

HasEmailPreheader returns a boolean if a field has been set.

### SetEmailPreheaderNil

`func (o *BasicNotification) SetEmailPreheaderNil(b bool)`

 SetEmailPreheaderNil sets the value for EmailPreheader to be an explicit nil

### UnsetEmailPreheader
`func (o *BasicNotification) UnsetEmailPreheader()`

UnsetEmailPreheader ensures that no value is present for EmailPreheader, not even an explicit nil
### GetDisableEmailClickTracking

`func (o *BasicNotification) GetDisableEmailClickTracking() bool`

GetDisableEmailClickTracking returns the DisableEmailClickTracking field if non-nil, zero value otherwise.

### GetDisableEmailClickTrackingOk

`func (o *BasicNotification) GetDisableEmailClickTrackingOk() (*bool, bool)`

GetDisableEmailClickTrackingOk returns a tuple with the DisableEmailClickTracking field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableEmailClickTracking

`func (o *BasicNotification) SetDisableEmailClickTracking(v bool)`

SetDisableEmailClickTracking sets DisableEmailClickTracking field to given value.

### HasDisableEmailClickTracking

`func (o *BasicNotification) HasDisableEmailClickTracking() bool`

HasDisableEmailClickTracking returns a boolean if a field has been set.

### SetDisableEmailClickTrackingNil

`func (o *BasicNotification) SetDisableEmailClickTrackingNil(b bool)`

 SetDisableEmailClickTrackingNil sets the value for DisableEmailClickTracking to be an explicit nil

### UnsetDisableEmailClickTracking
`func (o *BasicNotification) UnsetDisableEmailClickTracking()`

UnsetDisableEmailClickTracking ensures that no value is present for DisableEmailClickTracking, not even an explicit nil
### GetIncludeUnsubscribed

`func (o *BasicNotification) GetIncludeUnsubscribed() bool`

GetIncludeUnsubscribed returns the IncludeUnsubscribed field if non-nil, zero value otherwise.

### GetIncludeUnsubscribedOk

`func (o *BasicNotification) GetIncludeUnsubscribedOk() (*bool, bool)`

GetIncludeUnsubscribedOk returns a tuple with the IncludeUnsubscribed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeUnsubscribed

`func (o *BasicNotification) SetIncludeUnsubscribed(v bool)`

SetIncludeUnsubscribed sets IncludeUnsubscribed field to given value.

### HasIncludeUnsubscribed

`func (o *BasicNotification) HasIncludeUnsubscribed() bool`

HasIncludeUnsubscribed returns a boolean if a field has been set.

### SetIncludeUnsubscribedNil

`func (o *BasicNotification) SetIncludeUnsubscribedNil(b bool)`

 SetIncludeUnsubscribedNil sets the value for IncludeUnsubscribed to be an explicit nil

### UnsetIncludeUnsubscribed
`func (o *BasicNotification) UnsetIncludeUnsubscribed()`

UnsetIncludeUnsubscribed ensures that no value is present for IncludeUnsubscribed, not even an explicit nil
### GetEmailBcc

`func (o *BasicNotification) GetEmailBcc() []string`

GetEmailBcc returns the EmailBcc field if non-nil, zero value otherwise.

### GetEmailBccOk

`func (o *BasicNotification) GetEmailBccOk() (*[]string, bool)`

GetEmailBccOk returns a tuple with the EmailBcc field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailBcc

`func (o *BasicNotification) SetEmailBcc(v []string)`

SetEmailBcc sets EmailBcc field to given value.

### HasEmailBcc

`func (o *BasicNotification) HasEmailBcc() bool`

HasEmailBcc returns a boolean if a field has been set.

### SetEmailBccNil

`func (o *BasicNotification) SetEmailBccNil(b bool)`

 SetEmailBccNil sets the value for EmailBcc to be an explicit nil

### UnsetEmailBcc
`func (o *BasicNotification) UnsetEmailBcc()`

UnsetEmailBcc ensures that no value is present for EmailBcc, not even an explicit nil
### GetEmailSenderDomain

`func (o *BasicNotification) GetEmailSenderDomain() string`

GetEmailSenderDomain returns the EmailSenderDomain field if non-nil, zero value otherwise.

### GetEmailSenderDomainOk

`func (o *BasicNotification) GetEmailSenderDomainOk() (*string, bool)`

GetEmailSenderDomainOk returns a tuple with the EmailSenderDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailSenderDomain

`func (o *BasicNotification) SetEmailSenderDomain(v string)`

SetEmailSenderDomain sets EmailSenderDomain field to given value.

### HasEmailSenderDomain

`func (o *BasicNotification) HasEmailSenderDomain() bool`

HasEmailSenderDomain returns a boolean if a field has been set.

### SetEmailSenderDomainNil

`func (o *BasicNotification) SetEmailSenderDomainNil(b bool)`

 SetEmailSenderDomainNil sets the value for EmailSenderDomain to be an explicit nil

### UnsetEmailSenderDomain
`func (o *BasicNotification) UnsetEmailSenderDomain()`

UnsetEmailSenderDomain ensures that no value is present for EmailSenderDomain, not even an explicit nil
### GetKind

`func (o *BasicNotification) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *BasicNotification) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *BasicNotification) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *BasicNotification) HasKind() bool`

HasKind returns a boolean if a field has been set.

### SetKindNil

`func (o *BasicNotification) SetKindNil(b bool)`

 SetKindNil sets the value for Kind to be an explicit nil

### UnsetKind
`func (o *BasicNotification) UnsetKind()`

UnsetKind ensures that no value is present for Kind, not even an explicit nil
### GetEmailWarmUp

`func (o *BasicNotification) GetEmailWarmUp() EmailWarmUpRequest`

GetEmailWarmUp returns the EmailWarmUp field if non-nil, zero value otherwise.

### GetEmailWarmUpOk

`func (o *BasicNotification) GetEmailWarmUpOk() (*EmailWarmUpRequest, bool)`

GetEmailWarmUpOk returns a tuple with the EmailWarmUp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailWarmUp

`func (o *BasicNotification) SetEmailWarmUp(v EmailWarmUpRequest)`

SetEmailWarmUp sets EmailWarmUp field to given value.

### HasEmailWarmUp

`func (o *BasicNotification) HasEmailWarmUp() bool`

HasEmailWarmUp returns a boolean if a field has been set.

### SetEmailWarmUpNil

`func (o *BasicNotification) SetEmailWarmUpNil(b bool)`

 SetEmailWarmUpNil sets the value for EmailWarmUp to be an explicit nil

### UnsetEmailWarmUp
`func (o *BasicNotification) UnsetEmailWarmUp()`

UnsetEmailWarmUp ensures that no value is present for EmailWarmUp, not even an explicit nil
### GetSmsFrom

`func (o *BasicNotification) GetSmsFrom() string`

GetSmsFrom returns the SmsFrom field if non-nil, zero value otherwise.

### GetSmsFromOk

`func (o *BasicNotification) GetSmsFromOk() (*string, bool)`

GetSmsFromOk returns a tuple with the SmsFrom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSmsFrom

`func (o *BasicNotification) SetSmsFrom(v string)`

SetSmsFrom sets SmsFrom field to given value.

### HasSmsFrom

`func (o *BasicNotification) HasSmsFrom() bool`

HasSmsFrom returns a boolean if a field has been set.

### SetSmsFromNil

`func (o *BasicNotification) SetSmsFromNil(b bool)`

 SetSmsFromNil sets the value for SmsFrom to be an explicit nil

### UnsetSmsFrom
`func (o *BasicNotification) UnsetSmsFrom()`

UnsetSmsFrom ensures that no value is present for SmsFrom, not even an explicit nil
### GetSmsMediaUrls

`func (o *BasicNotification) GetSmsMediaUrls() []string`

GetSmsMediaUrls returns the SmsMediaUrls field if non-nil, zero value otherwise.

### GetSmsMediaUrlsOk

`func (o *BasicNotification) GetSmsMediaUrlsOk() (*[]string, bool)`

GetSmsMediaUrlsOk returns a tuple with the SmsMediaUrls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSmsMediaUrls

`func (o *BasicNotification) SetSmsMediaUrls(v []string)`

SetSmsMediaUrls sets SmsMediaUrls field to given value.

### HasSmsMediaUrls

`func (o *BasicNotification) HasSmsMediaUrls() bool`

HasSmsMediaUrls returns a boolean if a field has been set.

### SetSmsMediaUrlsNil

`func (o *BasicNotification) SetSmsMediaUrlsNil(b bool)`

 SetSmsMediaUrlsNil sets the value for SmsMediaUrls to be an explicit nil

### UnsetSmsMediaUrls
`func (o *BasicNotification) UnsetSmsMediaUrls()`

UnsetSmsMediaUrls ensures that no value is present for SmsMediaUrls, not even an explicit nil
### GetFilters

`func (o *BasicNotification) GetFilters() []FilterExpression`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *BasicNotification) GetFiltersOk() (*[]FilterExpression, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *BasicNotification) SetFilters(v []FilterExpression)`

SetFilters sets Filters field to given value.

### HasFilters

`func (o *BasicNotification) HasFilters() bool`

HasFilters returns a boolean if a field has been set.

### SetFiltersNil

`func (o *BasicNotification) SetFiltersNil(b bool)`

 SetFiltersNil sets the value for Filters to be an explicit nil

### UnsetFilters
`func (o *BasicNotification) UnsetFilters()`

UnsetFilters ensures that no value is present for Filters, not even an explicit nil
### GetCustomData

`func (o *BasicNotification) GetCustomData() map[string]interface{}`

GetCustomData returns the CustomData field if non-nil, zero value otherwise.

### GetCustomDataOk

`func (o *BasicNotification) GetCustomDataOk() (*map[string]interface{}, bool)`

GetCustomDataOk returns a tuple with the CustomData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomData

`func (o *BasicNotification) SetCustomData(v map[string]interface{})`

SetCustomData sets CustomData field to given value.

### HasCustomData

`func (o *BasicNotification) HasCustomData() bool`

HasCustomData returns a boolean if a field has been set.

### SetCustomDataNil

`func (o *BasicNotification) SetCustomDataNil(b bool)`

 SetCustomDataNil sets the value for CustomData to be an explicit nil

### UnsetCustomData
`func (o *BasicNotification) UnsetCustomData()`

UnsetCustomData ensures that no value is present for CustomData, not even an explicit nil
### GetHuaweiBadgeClass

`func (o *BasicNotification) GetHuaweiBadgeClass() string`

GetHuaweiBadgeClass returns the HuaweiBadgeClass field if non-nil, zero value otherwise.

### GetHuaweiBadgeClassOk

`func (o *BasicNotification) GetHuaweiBadgeClassOk() (*string, bool)`

GetHuaweiBadgeClassOk returns a tuple with the HuaweiBadgeClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiBadgeClass

`func (o *BasicNotification) SetHuaweiBadgeClass(v string)`

SetHuaweiBadgeClass sets HuaweiBadgeClass field to given value.

### HasHuaweiBadgeClass

`func (o *BasicNotification) HasHuaweiBadgeClass() bool`

HasHuaweiBadgeClass returns a boolean if a field has been set.

### SetHuaweiBadgeClassNil

`func (o *BasicNotification) SetHuaweiBadgeClassNil(b bool)`

 SetHuaweiBadgeClassNil sets the value for HuaweiBadgeClass to be an explicit nil

### UnsetHuaweiBadgeClass
`func (o *BasicNotification) UnsetHuaweiBadgeClass()`

UnsetHuaweiBadgeClass ensures that no value is present for HuaweiBadgeClass, not even an explicit nil
### GetHuaweiBadgeAddNum

`func (o *BasicNotification) GetHuaweiBadgeAddNum() int32`

GetHuaweiBadgeAddNum returns the HuaweiBadgeAddNum field if non-nil, zero value otherwise.

### GetHuaweiBadgeAddNumOk

`func (o *BasicNotification) GetHuaweiBadgeAddNumOk() (*int32, bool)`

GetHuaweiBadgeAddNumOk returns a tuple with the HuaweiBadgeAddNum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiBadgeAddNum

`func (o *BasicNotification) SetHuaweiBadgeAddNum(v int32)`

SetHuaweiBadgeAddNum sets HuaweiBadgeAddNum field to given value.

### HasHuaweiBadgeAddNum

`func (o *BasicNotification) HasHuaweiBadgeAddNum() bool`

HasHuaweiBadgeAddNum returns a boolean if a field has been set.

### SetHuaweiBadgeAddNumNil

`func (o *BasicNotification) SetHuaweiBadgeAddNumNil(b bool)`

 SetHuaweiBadgeAddNumNil sets the value for HuaweiBadgeAddNum to be an explicit nil

### UnsetHuaweiBadgeAddNum
`func (o *BasicNotification) UnsetHuaweiBadgeAddNum()`

UnsetHuaweiBadgeAddNum ensures that no value is present for HuaweiBadgeAddNum, not even an explicit nil
### GetHuaweiBadgeSetNum

`func (o *BasicNotification) GetHuaweiBadgeSetNum() int32`

GetHuaweiBadgeSetNum returns the HuaweiBadgeSetNum field if non-nil, zero value otherwise.

### GetHuaweiBadgeSetNumOk

`func (o *BasicNotification) GetHuaweiBadgeSetNumOk() (*int32, bool)`

GetHuaweiBadgeSetNumOk returns a tuple with the HuaweiBadgeSetNum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiBadgeSetNum

`func (o *BasicNotification) SetHuaweiBadgeSetNum(v int32)`

SetHuaweiBadgeSetNum sets HuaweiBadgeSetNum field to given value.

### HasHuaweiBadgeSetNum

`func (o *BasicNotification) HasHuaweiBadgeSetNum() bool`

HasHuaweiBadgeSetNum returns a boolean if a field has been set.

### SetHuaweiBadgeSetNumNil

`func (o *BasicNotification) SetHuaweiBadgeSetNumNil(b bool)`

 SetHuaweiBadgeSetNumNil sets the value for HuaweiBadgeSetNum to be an explicit nil

### UnsetHuaweiBadgeSetNum
`func (o *BasicNotification) UnsetHuaweiBadgeSetNum()`

UnsetHuaweiBadgeSetNum ensures that no value is present for HuaweiBadgeSetNum, not even an explicit nil
### GetHuaweiCategory

`func (o *BasicNotification) GetHuaweiCategory() string`

GetHuaweiCategory returns the HuaweiCategory field if non-nil, zero value otherwise.

### GetHuaweiCategoryOk

`func (o *BasicNotification) GetHuaweiCategoryOk() (*string, bool)`

GetHuaweiCategoryOk returns a tuple with the HuaweiCategory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiCategory

`func (o *BasicNotification) SetHuaweiCategory(v string)`

SetHuaweiCategory sets HuaweiCategory field to given value.

### HasHuaweiCategory

`func (o *BasicNotification) HasHuaweiCategory() bool`

HasHuaweiCategory returns a boolean if a field has been set.

### SetHuaweiCategoryNil

`func (o *BasicNotification) SetHuaweiCategoryNil(b bool)`

 SetHuaweiCategoryNil sets the value for HuaweiCategory to be an explicit nil

### UnsetHuaweiCategory
`func (o *BasicNotification) UnsetHuaweiCategory()`

UnsetHuaweiCategory ensures that no value is present for HuaweiCategory, not even an explicit nil
### GetHuaweiBiTag

`func (o *BasicNotification) GetHuaweiBiTag() string`

GetHuaweiBiTag returns the HuaweiBiTag field if non-nil, zero value otherwise.

### GetHuaweiBiTagOk

`func (o *BasicNotification) GetHuaweiBiTagOk() (*string, bool)`

GetHuaweiBiTagOk returns a tuple with the HuaweiBiTag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHuaweiBiTag

`func (o *BasicNotification) SetHuaweiBiTag(v string)`

SetHuaweiBiTag sets HuaweiBiTag field to given value.

### HasHuaweiBiTag

`func (o *BasicNotification) HasHuaweiBiTag() bool`

HasHuaweiBiTag returns a boolean if a field has been set.

### SetHuaweiBiTagNil

`func (o *BasicNotification) SetHuaweiBiTagNil(b bool)`

 SetHuaweiBiTagNil sets the value for HuaweiBiTag to be an explicit nil

### UnsetHuaweiBiTag
`func (o *BasicNotification) UnsetHuaweiBiTag()`

UnsetHuaweiBiTag ensures that no value is present for HuaweiBiTag, not even an explicit nil

[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


