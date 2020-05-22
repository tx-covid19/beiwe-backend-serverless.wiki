## mindlogger backend

### data models

A **study** can have mutiple **applets**. A **study** can have multiple **participants**. The **participant** has access to all **applets** under the **study** he belongs to. 

An **applet** can have multiple **activity**. An **activity** can have multiple **screens**. **Applet**, **activity** and **screen** are uniquely identified by its **URI** (on most cases the URL of its GitHub link). **URI** must be unique in all these components. Unlike mindlogger, we don't distinguish between **protocol** and **applet**. A single **applet** must correspond to a single **protocol**. Multiple **applets** from the same **protocol** are strictly prohibited.

A **response** is the answer to a single **screen** per user. The values are stored in json. However, any **response** related to file uploading is not supported yet. There is no integrity constraint on **response** so far. But I forecast that at least a timestamp will be necessary.

**Schedule** happens on the **activity** level. It allows daily, weekly or once-a-time schedule to happen. Schedule is created on mindlogger-admin (https://github.com/ChildMindInstitute/mindlogger-admin). Remember to set the proper server address. Some privileged operations on Mindlogger-admin have been implemented, such as deleting applets. For testing we use the same credentials for participants and admins and enable CORS for all incoming domains. However, that must be disabled on the production environment. 

Personally I voted against extending the `AbstractModel` from beiwe when creating new database models. It uses a pseudo-flag-set delete way that voids all reference integrity on deletion, which is a great benefit from relational databases.

### Push notifications

Push notifications can be set when scheduling activities. 

Basic concepts are:

1. Every time an **activity** is created in the database, it will signal to the hooks and thus create a **NotificationTopic** model and a **AWS SNS topic**. When the **activity** is removed, it will also signal to the hooks and its associated **NotificationTopic** and **SNS topics** will be removed. 
2. Every mobile user will send their **device token**(used in Firebase Cloud Messaging) along with their authentication requests. That information will be saved in **UserDevice**. If there is no **device token**, they might log in from a non-mobile device or some devices which are not set up properly for notifications. If the **device token** is different from the existing record in database, it means they log in from another device without logging out of the current device, which is prohibited. 
3. For the first-login, a **UserDevice** is created and thus signals to hooks that create a **SNS endpoint** using their **device token**. When users log out, their **UserDevice** is removed, and signals to hooks that remove the **endpoint**. Note that all **endpoint** must be created under a **platform**. This **platform** saves the FCM server token. The FCM server token must pair with FCM mobile token, which is compiled into mobile clients.
4. **Subscription** happens when pulling applets. A **endpoint** can subscribe to multiple **topics**. Subscription are described in **NotificationSubscription** table. Whenever user refreshes their applets, the backend will check whether they have subscribed to all activities(applets) they own. If there are new topics added, they will be subscribed to them. When users logout, all subscriptions, both in db tables and aws sns, will be removed.
5. **Topics** receive messages from **aws event bridge(or cloudwatch events)**. **Eventbridge** will be created after you set up events with push notifications in mindlogger-admin. Multiple **eventbridges** can notify a single **topic**. Note that mindlogger-admin will submit all events at once. That means the db must remove all existing **NotificationEvent** before accepting new requests.
6. The backend converts mindlogger-admin style json into cron expressions, and use them and create **aws event bridge**. Note that there is a caveat. The conversion logic can't handle date range like May 21-July 6. It will lead to a cron expression like `5-7, 21-6`, which is obviously invalid.
7. IMPORTANT: Please treat AWS like critical resources when you do C/C++ programming. Allocated AWS resources must be released on all possible code paths. Otherwise it could result in extra cost, especially when there is a large group of users.

### API Doc

The set of main APIs that support mindlogger is small and straightforward.

```  
GET api/v1/user/authentication
```

Use Http basic auth to authorize user. User and password pairs are managed by Beiwe. It returns a valid jwt-token. Then put ``` Girder-Token: jwt-token``` in http header on all subsequent requests. Jwt-token lives for a month. No refresh token is provided. You must re-authorize after the token expires.

``` 
DELETE api/v1/user/authentication 
```

Log out of the current user. Token will be blacklisted. User device info will be removed. Note that the blacklist must be persisted in a database while we use serverless.

``` 
GET api/v1/user/applets
```

Return all applets owned by the current user. It is also used for refreshing applets and subscriptions.

``` 
GET api/v1/user/invites
```

This feature is disabled. Always return an empty array.

``` 
POST /api/v1/response/<applet_id>/<activity_id>   
```

Add response to an **activity**. Only for mobile clients.

``` 
POST /api/v1/response/last7Days/<applet_id>
```

Decide the current status of applet on mobile clients. Currently unused. 

```
GET /api/v1/schedule
```

Decide the current status of applet on mobile clients. Currently unused. Must return dict with all **activities** and **applets** as keys.

```
POST /api/v1/applet/study/<study_id>
```

Privileged operation. Add **applet** to a **study**. steps are:

1. Set up mindlogger-backend and mindlogger-admin.
2. Use mindlogger-admin to create an **applet** for this mindlogger-backend.
3. Capture the response of ```GET api/v1/user/applets``` from mindlogger-backend. The response is an array.
4. Choose any item of this array, and use the item as a json body to post to this endpoint. The applet is added.

The reason using mindlogger-backend is that we do not have the library to process protocol url and transform it into an applet. We need mindlogger-backend to do this job for us.

```
DELETE /api/v1/applet/<applet_id>
```

Remove applet. Responses of this applet will be kept while all other related records are removed according to SQL reference integrity.

```
GET /api/v1/applet/<applet_id>/schedule
```

Get all schedules. Used by mindlogger-admin.

```
PUT /api/v1/applet/<applet_id>/schedule
```

Set up schedules. Used by mindlogger-admin.