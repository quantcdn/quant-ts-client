# ApplicationDatabaseApi

All URIs are relative to *https://dashboard.quantcdn.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**deleteApplicationDatabase**](#deleteapplicationdatabase) | **DELETE** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Delete a database of an application|
|[**getApplicationDatabase**](#getapplicationdatabase) | **GET** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Get one database of an application|
|[**getApplicationDatabases**](#getapplicationdatabases) | **GET** /api/v3/organizations/{organisation}/applications/{application}/database | Get the databases of an application|
|[**promoteApplicationDatabase**](#promoteapplicationdatabase) | **POST** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId}/promote | Make a database the database of an application|
|[**provisionApplicationDatabase**](#provisionapplicationdatabase) | **POST** /api/v3/organizations/{organisation}/applications/{application}/database | Add a database to an application|
|[**resizeApplicationDatabase**](#resizeapplicationdatabase) | **PATCH** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Resize a database of an application|

# **deleteApplicationDatabase**
> DeleteApplicationDatabaseResponse deleteApplicationDatabase(deleteApplicationDatabaseRequest)

Deletes the pending or previous database. No final snapshot is taken and its automated backups are deleted with it, so the body must set acknowledgeDataloss to true (422 otherwise, nothing is deleted). Take a backup before promoting: a retired database is not reachable through the backups API after the promote. The active database cannot be deleted (409), nor can one while another database operation (including its own provision) holds the application\'s lock. Needs the delete_applications permission and the cloud:delete scope.

### Example

```typescript
import {
    ApplicationDatabaseApi,
    Configuration,
    DeleteApplicationDatabaseRequest
} from '@quantcdn/quant-client';

const configuration = new Configuration();
const apiInstance = new ApplicationDatabaseApi(configuration);

let organisation: string; //The organisation ID (default to undefined)
let application: string; //The application ID (default to undefined)
let instanceId: string; //The database instance identifier (default to undefined)
let deleteApplicationDatabaseRequest: DeleteApplicationDatabaseRequest; //

const { status, data } = await apiInstance.deleteApplicationDatabase(
    organisation,
    application,
    instanceId,
    deleteApplicationDatabaseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **deleteApplicationDatabaseRequest** | **DeleteApplicationDatabaseRequest**|  | |
| **organisation** | [**string**] | The organisation ID | defaults to undefined|
| **application** | [**string**] | The application ID | defaults to undefined|
| **instanceId** | [**string**] | The database instance identifier | defaults to undefined|


### Return type

**DeleteApplicationDatabaseResponse**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Deletion started, or the instance was already gone |  -  |
|**422** | acknowledgeDataloss is missing or not true |  -  |
|**400** | The platform refused the body |  -  |
|**404** | The application or the database was not found |  -  |
|**409** | The database is the active one, another database operation holds the lock (including its own provision), it belongs to another stack, or an environment still needs it (environments lists them: a pending database\&#39;s DB_NEXT_* could not yet be withdrawn, or a running revision still uses a previous database). Repeat the request once they are redeployed |  -  |
|**500** | The instance is being deleted but clean-up failed part-way. Repeat the request. |  -  |
|**502** | The platform could not complete the request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getApplicationDatabase**
> ApplicationDatabaseInstance getApplicationDatabase()

Poll this for a database being added: status is provisioning, ready or failed.

### Example

```typescript
import {
    ApplicationDatabaseApi,
    Configuration
} from '@quantcdn/quant-client';

const configuration = new Configuration();
const apiInstance = new ApplicationDatabaseApi(configuration);

let organisation: string; //The organisation ID (default to undefined)
let application: string; //The application ID (default to undefined)
let instanceId: string; //The database instance identifier, as returned by the list (default to undefined)

const { status, data } = await apiInstance.getApplicationDatabase(
    organisation,
    application,
    instanceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **organisation** | [**string**] | The organisation ID | defaults to undefined|
| **application** | [**string**] | The application ID | defaults to undefined|
| **instanceId** | [**string**] | The database instance identifier, as returned by the list | defaults to undefined|


### Return type

**ApplicationDatabaseInstance**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The database |  -  |
|**404** | The application or the database was not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getApplicationDatabases**
> ApplicationDatabases getApplicationDatabases()

The active database, the one being added next to it (next) and the one the last promote replaced (previous). Each is null when there is none. No credential value is returned. The application must exist (404 otherwise).

### Example

```typescript
import {
    ApplicationDatabaseApi,
    Configuration
} from '@quantcdn/quant-client';

const configuration = new Configuration();
const apiInstance = new ApplicationDatabaseApi(configuration);

let organisation: string; //The organisation ID (default to undefined)
let application: string; //The application ID (default to undefined)

const { status, data } = await apiInstance.getApplicationDatabases(
    organisation,
    application
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **organisation** | [**string**] | The organisation ID | defaults to undefined|
| **application** | [**string**] | The application ID | defaults to undefined|


### Return type

**ApplicationDatabases**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The databases |  -  |
|**404** | The application was not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **promoteApplicationDatabase**
> PromoteApplicationDatabaseResponse promoteApplicationDatabase()

Makes the ready database the one every environment, backup, restore and new environment uses, and redeploys each environment onto it (a brief interruption per environment). The previous database is kept, so promoting it again is the rollback. Take a backup before promoting: the retired database is not reachable through the backups API afterwards. Environments are redeployed within about 15 seconds of the call: redeployed, redeployQueued (not done yet), redeployFailed (with a reason) and upToDate list the outcome, and redeployRequired is failed plus queued. Repeating the request only touches environments not yet on the new revision. Refused with 409, changing nothing, when another database operation holds the application\'s lock, when the database is not ready, when a previous database is still kept (delete it first), when an environment has no user on it or its credentials cannot be read (environments lists them), or when it has no endpoint yet. Needs the delete_applications permission and the cloud:delete scope.

### Example

```typescript
import {
    ApplicationDatabaseApi,
    Configuration
} from '@quantcdn/quant-client';

const configuration = new Configuration();
const apiInstance = new ApplicationDatabaseApi(configuration);

let organisation: string; //The organisation ID (default to undefined)
let application: string; //The application ID (default to undefined)
let instanceId: string; //The database instance identifier (default to undefined)

const { status, data } = await apiInstance.promoteApplicationDatabase(
    organisation,
    application,
    instanceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **organisation** | [**string**] | The organisation ID | defaults to undefined|
| **application** | [**string**] | The application ID | defaults to undefined|
| **instanceId** | [**string**] | The database instance identifier | defaults to undefined|


### Return type

**PromoteApplicationDatabaseResponse**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The database is now the active database |  -  |
|**404** | The application or the database was not found |  -  |
|**409** | Another database operation holds the lock, not ready, a previous database is still kept, or an environment has no user (or unreadable credentials) on it |  -  |
|**502** | The platform could not complete the request |  -  |
|**504** | The promote did not answer in time and may have completed. Read the databases, or repeat the promote (it is idempotent) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **provisionApplicationDatabase**
> ProvisionApplicationDatabaseAccepted provisionApplicationDatabase(provisionApplicationDatabaseRequest)

Provisions a second database next to the one the application has and sets up every environment on it. Nothing the running environments use changes: DB_NEXT_HOST, DB_NEXT_PORT, DB_NEXT_DATABASE and DB_NEXT_ENGINE are added, and the existing DB_USERNAME and DB_PASSWORD are valid on both. It answers 202 at once; poll the status URL until status is ready or failed. The new database has its own user and password per environment: the application connects to the old one with DB_* and to the new one with DB_NEXT_* (DB_NEXT_USERNAME and DB_NEXT_PASSWORD are secret references). Take a backup before promoting. Repeating the request after the worker has finished resumes it, or adds an environment created since. Only one database operation runs per application at a time: a second provision, promote or delete answers 409 while one holds the lock, including a repeat of the same provision while its worker is still running. Needs the write_applications permission and the cloud:write scope.

### Example

```typescript
import {
    ApplicationDatabaseApi,
    Configuration,
    ProvisionApplicationDatabaseRequest
} from '@quantcdn/quant-client';

const configuration = new Configuration();
const apiInstance = new ApplicationDatabaseApi(configuration);

let organisation: string; //The organisation ID (default to undefined)
let application: string; //The application ID (default to undefined)
let provisionApplicationDatabaseRequest: ProvisionApplicationDatabaseRequest; //

const { status, data } = await apiInstance.provisionApplicationDatabase(
    organisation,
    application,
    provisionApplicationDatabaseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **provisionApplicationDatabaseRequest** | **ProvisionApplicationDatabaseRequest**|  | |
| **organisation** | [**string**] | The organisation ID | defaults to undefined|
| **application** | [**string**] | The application ID | defaults to undefined|


### Return type

**ProvisionApplicationDatabaseAccepted**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Provisioning started, resumed, or already in progress |  -  |
|**404** | The application was not found |  -  |
|**409** | Another database operation holds the application\&#39;s lock (operation says which; for a provision in flight the body has instanceId and statusUrl), a different database is already pending, a previous database is still kept, or the identifier is taken. Nothing was changed |  -  |
|**422** | The body is invalid |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resizeApplicationDatabase**
> ResizeApplicationDatabaseResponse resizeApplicationDatabase(resizeApplicationDatabaseRequest)

Changes the instance class, the storage or Multi-AZ of the active, pending (once ready) or previous database. Only fields that differ change; the class and Multi-AZ compare with the value the instance will have (live, or pending for the maintenance window), so the live value withdraws a pending change. A class change restarts the instance (a few minutes without the database, about a minute of failover with Multi-AZ). Storage only grows, by at least 10 %, and can change again only after 6 hours; to make a database smaller, provision a smaller one and promote it. applyImmediately false leaves the change for the maintenance window. RDS applies every pending change with an immediate one, so an immediate request is a 409 while a pending change it does not name exists. Needs the write_applications permission and the cloud:write scope.

### Example

```typescript
import {
    ApplicationDatabaseApi,
    Configuration,
    ResizeApplicationDatabaseRequest
} from '@quantcdn/quant-client';

const configuration = new Configuration();
const apiInstance = new ApplicationDatabaseApi(configuration);

let organisation: string; //The organisation ID (default to undefined)
let application: string; //The application ID (default to undefined)
let instanceId: string; //The database instance identifier (default to undefined)
let resizeApplicationDatabaseRequest: ResizeApplicationDatabaseRequest; //

const { status, data } = await apiInstance.resizeApplicationDatabase(
    organisation,
    application,
    instanceId,
    resizeApplicationDatabaseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **resizeApplicationDatabaseRequest** | **ResizeApplicationDatabaseRequest**|  | |
| **organisation** | [**string**] | The organisation ID | defaults to undefined|
| **application** | [**string**] | The application ID | defaults to undefined|
| **instanceId** | [**string**] | The database instance identifier | defaults to undefined|


### Return type

**ResizeApplicationDatabaseResponse**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The database already has that size. Nothing changed |  -  |
|**202** | RDS accepted the change. Poll the database: rdsStatus is modifying until it is done |  -  |
|**400** | A shrink, or a storage increase under 10 % |  -  |
|**404** | The application or the database was not found |  -  |
|**409** | Another database operation holds the lock, the pending database is not ready, the instance is not available, or an immediate request does not name a pending change |  -  |
|**422** | The body is invalid |  -  |
|**502** | The platform could not complete the request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

