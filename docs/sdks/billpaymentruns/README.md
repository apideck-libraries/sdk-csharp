# Accounting.BillPaymentRuns

## Overview

### Available Operations

* [List](#list) - List Bill Payment Runs
* [Create](#create) - Create Bill Payment Run
* [Get](#get) - Get Bill Payment Run
* [Delete](#delete) - Delete Bill Payment Run

## List

List Bill Payment Runs

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.billPaymentRunsAll" method="get" path="/accounting/bill-payment-runs" -->
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;
using System.Collections.Generic;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingBillPaymentRunsAllRequest req = new AccountingBillPaymentRunsAllRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    PassThrough = new Dictionary<string, object>() {
        { "search", "San Francisco" },
    },
    Fields = "id,updated_at",
};

AccountingBillPaymentRunsAllResponse? res = await sdk.Accounting.BillPaymentRuns.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [AccountingBillPaymentRunsAllRequest](../../Models/Requests/AccountingBillPaymentRunsAllRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[AccountingBillPaymentRunsAllResponse](../../Models/Requests/AccountingBillPaymentRunsAllResponse.md)**

### Errors

| Error Type                                             | Status Code                                            | Content Type                                           |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| ApideckUnifySdk.Models.Errors.BadRequestResponse       | 400                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.UnauthorizedResponse     | 401                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.PaymentRequiredResponse  | 402                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.NotFoundResponse         | 404                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.MethodNotAllowedResponse | 405                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.UnprocessableResponse    | 422                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.APIException             | 4XX, 5XX                                               | \*/\*                                                  |

## Create

Record one payment from one bank account that settles many bills, possibly of different suppliers. The API records the payment in the accounting system and does not start a bank transfer. A run cannot be changed after it is created, only deleted.

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.billPaymentRunsAdd" method="post" path="/accounting/bill-payment-runs" -->
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;
using System;
using System.Collections.Generic;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingBillPaymentRunsAddRequest req = new AccountingBillPaymentRunsAddRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    BillPaymentRunCreateInput = new BillPaymentRunCreateInput() {
        Account = new BillPaymentRunCreateInputBankAccount() {
            Id = "123456",
        },
        TransactionDate = System.DateTime.Parse("2021-05-01T12:00:00.000Z").ToUniversalTime(),
        Reference = "123456",
        Payments = new List<BillPaymentRunPaymentCreateInput>() {
            new BillPaymentRunPaymentCreateInput() {
                BillId = "53a7ab6e-2f1c-4bd2-9d0a-4a6f0f3c2b11",
                Amount = 49.99D,
            },
        },
        PassThrough = new List<PassThroughBody>() {
            new PassThroughBody() {
                ServiceId = "<id>",
                ExtendPaths = new List<ExtendPaths>() {
                    new ExtendPaths() {
                        Path = "$.nested.property",
                        Value = new Dictionary<string, object>() {
                            { "TaxClassificationRef", new Dictionary<string, object>() {
                                { "value", "EUC-99990201-V1-00020000" },
                            } },
                        },
                    },
                },
            },
        },
    },
};

var res = await sdk.Accounting.BillPaymentRuns.CreateAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [AccountingBillPaymentRunsAddRequest](../../Models/Requests/AccountingBillPaymentRunsAddRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[AccountingBillPaymentRunsAddResponse](../../Models/Requests/AccountingBillPaymentRunsAddResponse.md)**

### Errors

| Error Type                                             | Status Code                                            | Content Type                                           |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| ApideckUnifySdk.Models.Errors.BadRequestResponse       | 400                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.UnauthorizedResponse     | 401                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.PaymentRequiredResponse  | 402                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.NotFoundResponse         | 404                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.MethodNotAllowedResponse | 405                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.UnprocessableResponse    | 422                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.APIException             | 4XX, 5XX                                               | \*/\*                                                  |

## Get

Get Bill Payment Run

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.billPaymentRunsOne" method="get" path="/accounting/bill-payment-runs/{id}" -->
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingBillPaymentRunsOneRequest req = new AccountingBillPaymentRunsOneRequest() {
    Id = "<id>",
    ServiceId = "salesforce",
    CompanyId = "12345",
    Fields = "id,updated_at",
};

var res = await sdk.Accounting.BillPaymentRuns.GetAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [AccountingBillPaymentRunsOneRequest](../../Models/Requests/AccountingBillPaymentRunsOneRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[AccountingBillPaymentRunsOneResponse](../../Models/Requests/AccountingBillPaymentRunsOneResponse.md)**

### Errors

| Error Type                                             | Status Code                                            | Content Type                                           |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| ApideckUnifySdk.Models.Errors.BadRequestResponse       | 400                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.UnauthorizedResponse     | 401                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.PaymentRequiredResponse  | 402                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.NotFoundResponse         | 404                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.MethodNotAllowedResponse | 405                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.UnprocessableResponse    | 422                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.APIException             | 4XX, 5XX                                               | \*/\*                                                  |

## Delete

Delete Bill Payment Run

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.billPaymentRunsDelete" method="delete" path="/accounting/bill-payment-runs/{id}" -->
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingBillPaymentRunsDeleteRequest req = new AccountingBillPaymentRunsDeleteRequest() {
    Id = "<id>",
    ServiceId = "salesforce",
    CompanyId = "12345",
};

var res = await sdk.Accounting.BillPaymentRuns.DeleteAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [AccountingBillPaymentRunsDeleteRequest](../../Models/Requests/AccountingBillPaymentRunsDeleteRequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[AccountingBillPaymentRunsDeleteResponse](../../Models/Requests/AccountingBillPaymentRunsDeleteResponse.md)**

### Errors

| Error Type                                             | Status Code                                            | Content Type                                           |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| ApideckUnifySdk.Models.Errors.BadRequestResponse       | 400                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.UnauthorizedResponse     | 401                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.PaymentRequiredResponse  | 402                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.NotFoundResponse         | 404                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.MethodNotAllowedResponse | 405                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.UnprocessableResponse    | 422                                                    | application/json                                       |
| ApideckUnifySdk.Models.Errors.APIException             | 4XX, 5XX                                               | \*/\*                                                  |