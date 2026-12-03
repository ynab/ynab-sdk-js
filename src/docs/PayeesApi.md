# PayeesApi

All URIs are relative to *https://api.ynab.com/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createPayee**](PayeesApi.md#createpayee) | **POST** /plans/{plan_id}/payees | Create a payee |
| [**deletePayee**](PayeesApi.md#deletepayee) | **DELETE** /plans/{plan_id}/payees/{payee_id} | Delete a payee |
| [**getPayeeById**](PayeesApi.md#getpayeebyid) | **GET** /plans/{plan_id}/payees/{payee_id} | Get a payee |
| [**getPayees**](PayeesApi.md#getpayees) | **GET** /plans/{plan_id}/payees | Get all payees |
| [**updatePayee**](PayeesApi.md#updatepayee) | **PATCH** /plans/{plan_id}/payees/{payee_id} | Update a payee |



## createPayee

> SavePayeeResponse createPayee(planId, data)

Create a payee

Creates a new payee

### Example

```ts
import {
  Configuration,
  PayeesApi,
} from '';
import type { CreatePayeeRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PayeesApi(config);

  const body = {
    // string | The id of the plan. \"last-used\" can be used to specify the last used plan and \"default\" can be used if default plan selection is enabled (see: https://api.ynab.com/#oauth-default-plan).
    planId: planId_example,
    // PostPayeeWrapper | The payee to create
    data: ...,
  } satisfies CreatePayeeRequest;

  try {
    const data = await api.createPayee(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **planId** | `string` | The id of the plan. \&quot;last-used\&quot; can be used to specify the last used plan and \&quot;default\&quot; can be used if default plan selection is enabled (see: https://api.ynab.com/#oauth-default-plan). | [Defaults to `undefined`] |
| **data** | [PostPayeeWrapper](PostPayeeWrapper.md) | The payee to create | |

### Return type

[**SavePayeeResponse**](SavePayeeResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The payee was successfully created |  -  |
| **400** | The request could not be understood due to malformed syntax or validation error(s) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deletePayee

> SavePayeeResponse deletePayee(planId, payeeId, replacementPayeeId)

Delete a payee

Deletes a payee.  Its transactions, scheduled transactions, rename rules and locations move to the replacement payee, or, without one, are left with no payee and its rename rules and locations are deleted.  Transfer payees and the Starting Balance and balance adjustment payees cannot be deleted.

### Example

```ts
import {
  Configuration,
  PayeesApi,
} from '';
import type { DeletePayeeRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PayeesApi(config);

  const body = {
    // string | The id of the plan. \"last-used\" can be used to specify the last used plan and \"default\" can be used if default plan selection is enabled (see: https://api.ynab.com/#oauth-default-plan).
    planId: planId_example,
    // string | The id of the payee
    payeeId: payeeId_example,
    // string | The id of the payee to move the deleted payee\'s transactions to.  It cannot be a transfer payee. (optional)
    replacementPayeeId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeletePayeeRequest;

  try {
    const data = await api.deletePayee(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **planId** | `string` | The id of the plan. \&quot;last-used\&quot; can be used to specify the last used plan and \&quot;default\&quot; can be used if default plan selection is enabled (see: https://api.ynab.com/#oauth-default-plan). | [Defaults to `undefined`] |
| **payeeId** | `string` | The id of the payee | [Defaults to `undefined`] |
| **replacementPayeeId** | `string` | The id of the payee to move the deleted payee\&#39;s transactions to.  It cannot be a transfer payee. | [Optional] [Defaults to `undefined`] |

### Return type

[**SavePayeeResponse**](SavePayeeResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The payee was successfully deleted |  -  |
| **400** | The replacement payee is not valid |  -  |
| **404** | The payee was not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getPayeeById

> PayeeResponse getPayeeById(planId, payeeId)

Get a payee

Returns a single payee

### Example

```ts
import {
  Configuration,
  PayeesApi,
} from '';
import type { GetPayeeByIdRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PayeesApi(config);

  const body = {
    // string | The id of the plan. \"last-used\" can be used to specify the last used plan and \"default\" can be used if default plan selection is enabled (see: https://api.ynab.com/#oauth-default-plan).
    planId: planId_example,
    // string | The id of the payee
    payeeId: payeeId_example,
  } satisfies GetPayeeByIdRequest;

  try {
    const data = await api.getPayeeById(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **planId** | `string` | The id of the plan. \&quot;last-used\&quot; can be used to specify the last used plan and \&quot;default\&quot; can be used if default plan selection is enabled (see: https://api.ynab.com/#oauth-default-plan). | [Defaults to `undefined`] |
| **payeeId** | `string` | The id of the payee | [Defaults to `undefined`] |

### Return type

[**PayeeResponse**](PayeeResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested payee |  -  |
| **404** | The payee was not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getPayees

> PayeesResponse getPayees(planId, lastKnowledgeOfServer)

Get all payees

Returns all payees

### Example

```ts
import {
  Configuration,
  PayeesApi,
} from '';
import type { GetPayeesRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PayeesApi(config);

  const body = {
    // string | The id of the plan. \"last-used\" can be used to specify the last used plan and \"default\" can be used if default plan selection is enabled (see: https://api.ynab.com/#oauth-default-plan).
    planId: planId_example,
    // number | The starting server knowledge.  If provided, only entities that have changed since `last_knowledge_of_server` will be included. (optional)
    lastKnowledgeOfServer: 789,
  } satisfies GetPayeesRequest;

  try {
    const data = await api.getPayees(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **planId** | `string` | The id of the plan. \&quot;last-used\&quot; can be used to specify the last used plan and \&quot;default\&quot; can be used if default plan selection is enabled (see: https://api.ynab.com/#oauth-default-plan). | [Defaults to `undefined`] |
| **lastKnowledgeOfServer** | `number` | The starting server knowledge.  If provided, only entities that have changed since &#x60;last_knowledge_of_server&#x60; will be included. | [Optional] [Defaults to `undefined`] |

### Return type

[**PayeesResponse**](PayeesResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested list of payees |  -  |
| **404** | No payees were found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updatePayee

> SavePayeeResponse updatePayee(planId, payeeId, data)

Update a payee

Update a payee

### Example

```ts
import {
  Configuration,
  PayeesApi,
} from '';
import type { UpdatePayeeRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new PayeesApi(config);

  const body = {
    // string | The id of the plan. \"last-used\" can be used to specify the last used plan and \"default\" can be used if default plan selection is enabled (see: https://api.ynab.com/#oauth-default-plan).
    planId: planId_example,
    // string | The id of the payee
    payeeId: payeeId_example,
    // PatchPayeeWrapper | The payee to update
    data: ...,
  } satisfies UpdatePayeeRequest;

  try {
    const data = await api.updatePayee(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **planId** | `string` | The id of the plan. \&quot;last-used\&quot; can be used to specify the last used plan and \&quot;default\&quot; can be used if default plan selection is enabled (see: https://api.ynab.com/#oauth-default-plan). | [Defaults to `undefined`] |
| **payeeId** | `string` | The id of the payee | [Defaults to `undefined`] |
| **data** | [PatchPayeeWrapper](PatchPayeeWrapper.md) | The payee to update | |

### Return type

[**SavePayeeResponse**](SavePayeeResponse.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The payee was successfully updated |  -  |
| **400** | The request could not be understood due to malformed syntax or validation error(s) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

