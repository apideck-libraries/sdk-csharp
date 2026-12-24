# Accounting.BillPayments

## Overview

### Available Operations

* [List](#list) - List Bill Payments
* [Create](#create) - Create Bill Payment
* [Get](#get) - Get Bill Payment
* [Update](#update) - Update Bill Payment
* [Delete](#delete) - Delete Bill Payment
* [CreateBatch](#createbatch) - Create Bill Payments in batch

## List

List Bill Payments

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.billPaymentsAll" method="get" path="/accounting/bill-payments" -->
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

AccountingBillPaymentsAllRequest req = new AccountingBillPaymentsAllRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    Filter = new PaymentsFilter() {
        UpdatedSince = System.DateTime.Parse("2020-09-30T07:43:32.000Z").ToUniversalTime(),
        InvoiceId = "123",
    },
    Sort = new PaymentsSort() {
        By = PaymentsSortBy.UpdatedAt,
        Direction = SortDirection.Desc,
    },
    PassThrough = new Dictionary<string, object>() {
        { "search", "San Francisco" },
    },
    Fields = "id,updated_at",
};

AccountingBillPaymentsAllResponse? res = await sdk.Accounting.BillPayments.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [AccountingBillPaymentsAllRequest](../../Models/Requests/AccountingBillPaymentsAllRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[AccountingBillPaymentsAllResponse](../../Models/Requests/AccountingBillPaymentsAllResponse.md)**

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

Create Bill Payment

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.billPaymentsAdd" method="post" path="/accounting/bill-payments" -->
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

AccountingBillPaymentsAddRequest req = new AccountingBillPaymentsAddRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    IdempotencyKey = "your-unique-key-per-create",
    BillPayment = new BillPaymentInput() {
        Currency = Currency.Usd,
        CurrencyRate = 0.69D,
        TotalAmount = 49.99D,
        Reference = "123456",
        PaymentMethod = "cash",
        PaymentMethodReference = "123456",
        PaymentMethodId = "12345",
        Account = new LinkedLedgerAccount() {
            Id = "123456",
            NominalCode = "N091",
            Code = "453",
        },
        TransactionDate = System.DateTime.Parse("2021-05-01T12:00:00.000Z").ToUniversalTime(),
        Supplier = new LinkedSupplierInput() {
            Id = "12345",
            DisplayName = "Windsurf Shop",
            Address = new Address() {
                Id = "123",
                Type = ApideckUnifySdk.Models.Components.Type.Primary,
                String = "25 Spring Street, Blackburn, VIC 3130",
                Name = "HQ US",
                Line1 = "Main street",
                Line2 = "apt #",
                Line3 = "Suite #",
                Line4 = "delivery instructions",
                StreetNumber = "25",
                City = "San Francisco",
                State = "CA",
                PostalCode = "94104",
                Country = "US",
                Latitude = "40.759211",
                Longitude = "-73.984638",
                County = "Santa Clara",
                ContactName = "Elon Musk",
                Salutation = "Mr",
                PhoneNumber = "111-111-1111",
                Fax = "122-111-1111",
                Email = "elon@musk.com",
                Website = "https://elonmusk.com",
                Notes = "Address notes or delivery instructions.",
                RowVersion = "1-12345",
            },
        },
        CompanyId = "12345",
        Reconciled = true,
        Status = PaymentStatus.Authorised,
        Type = BillPaymentType.AccountsPayable,
        Allocations = new List<BillPaymentAllocations>() {
            new BillPaymentAllocations() {
                Id = "12345",
                Type = BillPaymentAllocationType.Bill,
                Amount = 49.99D,
                AllocationId = "123456",
            },
            new BillPaymentAllocations() {
                Id = "12345",
                Type = BillPaymentAllocationType.Bill,
                Amount = 49.99D,
                AllocationId = "123456",
            },
            new BillPaymentAllocations() {
                Id = "12345",
                Type = BillPaymentAllocationType.Bill,
                Amount = 49.99D,
                AllocationId = "123456",
            },
        },
        Note = "Some notes about this transaction",
        Number = "123456",
        TrackingCategories = new List<LinkedTrackingCategory?>() {
            new LinkedTrackingCategory() {
                Id = "123456",
                Name = "New York",
            },
        },
        CustomFields = new List<CustomField>() {
            CustomField.CreateCustomField1(
                new CustomField1() {
                    Id = "2389328923893298",
                    Name = "employee_level",
                    Description = "Employee Level",
                    Value = CustomField1Value.CreateStr(
                        "Uses Salesforce and Marketo"
                    ),
                }
            ),
            CustomField.CreateCustomField1(
                new CustomField1() {
                    Id = "2389328923893298",
                    Name = "employee_level",
                    Description = "Employee Level",
                    Value = CustomField1Value.CreateStr(
                        "Uses Salesforce and Marketo"
                    ),
                }
            ),
            CustomField.CreateCustomField1(
                new CustomField1() {
                    Id = "2389328923893298",
                    Name = "employee_level",
                    Description = "Employee Level",
                    Value = CustomField1Value.CreateStr(
                        "Uses Salesforce and Marketo"
                    ),
                }
            ),
        },
        RowVersion = "1-12345",
        DisplayId = "123456",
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
                    new ExtendPaths() {
                        Path = "$.nested.property",
                        Value = new Dictionary<string, object>() {
                            { "TaxClassificationRef", new Dictionary<string, object>() {
                                { "value", "EUC-99990201-V1-00020000" },
                            } },
                        },
                    },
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

var res = await sdk.Accounting.BillPayments.CreateAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [AccountingBillPaymentsAddRequest](../../Models/Requests/AccountingBillPaymentsAddRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[AccountingBillPaymentsAddResponse](../../Models/Requests/AccountingBillPaymentsAddResponse.md)**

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

Get Bill Payment

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.billPaymentsOne" method="get" path="/accounting/bill-payments/{id}" -->
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingBillPaymentsOneRequest req = new AccountingBillPaymentsOneRequest() {
    Id = "<id>",
    ServiceId = "salesforce",
    CompanyId = "12345",
    Fields = "id,updated_at",
};

var res = await sdk.Accounting.BillPayments.GetAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [AccountingBillPaymentsOneRequest](../../Models/Requests/AccountingBillPaymentsOneRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[AccountingBillPaymentsOneResponse](../../Models/Requests/AccountingBillPaymentsOneResponse.md)**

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

## Update

Update Bill Payment

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.billPaymentsUpdate" method="patch" path="/accounting/bill-payments/{id}" -->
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

AccountingBillPaymentsUpdateRequest req = new AccountingBillPaymentsUpdateRequest() {
    Id = "<id>",
    ServiceId = "salesforce",
    BillPaymentUpdateInput = new BillPaymentUpdateInput() {
        Currency = Currency.Usd,
        CurrencyRate = 0.69D,
        TotalAmount = 49.99D,
        Reference = "123456",
        PaymentMethod = "cash",
        PaymentMethodReference = "123456",
        PaymentMethodId = "12345",
        Account = new LinkedLedgerAccount() {
            Id = "123456",
            NominalCode = "N091",
            Code = "453",
        },
        TransactionDate = System.DateTime.Parse("2021-05-01T12:00:00.000Z").ToUniversalTime(),
        Supplier = new LinkedSupplierInput() {
            Id = "12345",
            DisplayName = "Windsurf Shop",
            Address = new Address() {
                Id = "123",
                Type = ApideckUnifySdk.Models.Components.Type.Primary,
                String = "25 Spring Street, Blackburn, VIC 3130",
                Name = "HQ US",
                Line1 = "Main street",
                Line2 = "apt #",
                Line3 = "Suite #",
                Line4 = "delivery instructions",
                StreetNumber = "25",
                City = "San Francisco",
                State = "CA",
                PostalCode = "94104",
                Country = "US",
                Latitude = "40.759211",
                Longitude = "-73.984638",
                County = "Santa Clara",
                ContactName = "Elon Musk",
                Salutation = "Mr",
                PhoneNumber = "111-111-1111",
                Fax = "122-111-1111",
                Email = "elon@musk.com",
                Website = "https://elonmusk.com",
                Notes = "Address notes or delivery instructions.",
                RowVersion = "1-12345",
            },
        },
        CompanyId = "12345",
        Reconciled = true,
        Status = PaymentStatus.Authorised,
        Type = BillPaymentUpdateInputBillPaymentType.AccountsPayable,
        Allocations = new List<BillPaymentUpdateInputAllocations>() {
            new BillPaymentUpdateInputAllocations() {
                Id = "12345",
                Type = BillPaymentUpdateInputAllocationType.Bill,
                Amount = 49.99D,
                AllocationId = "123456",
            },
            new BillPaymentUpdateInputAllocations() {
                Id = "12345",
                Type = BillPaymentUpdateInputAllocationType.Bill,
                Amount = 49.99D,
                AllocationId = "123456",
            },
            new BillPaymentUpdateInputAllocations() {
                Id = "12345",
                Type = BillPaymentUpdateInputAllocationType.Bill,
                Amount = 49.99D,
                AllocationId = "123456",
            },
        },
        Note = "Some notes about this transaction",
        Number = "123456",
        TrackingCategories = null,
        CustomFields = new List<CustomField>() {
            CustomField.CreateCustomField1(
                new CustomField1() {
                    Id = "2389328923893298",
                    Name = "employee_level",
                    Description = "Employee Level",
                    Value = CustomField1Value.CreateStr(
                        "Uses Salesforce and Marketo"
                    ),
                }
            ),
        },
        RowVersion = "1-12345",
        DisplayId = "123456",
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

var res = await sdk.Accounting.BillPayments.UpdateAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [AccountingBillPaymentsUpdateRequest](../../Models/Requests/AccountingBillPaymentsUpdateRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[AccountingBillPaymentsUpdateResponse](../../Models/Requests/AccountingBillPaymentsUpdateResponse.md)**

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

Delete Bill Payment

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.billPaymentsDelete" method="delete" path="/accounting/bill-payments/{id}" -->
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingBillPaymentsDeleteRequest req = new AccountingBillPaymentsDeleteRequest() {
    Id = "<id>",
    ServiceId = "salesforce",
};

var res = await sdk.Accounting.BillPayments.DeleteAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [AccountingBillPaymentsDeleteRequest](../../Models/Requests/AccountingBillPaymentsDeleteRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[AccountingBillPaymentsDeleteResponse](../../Models/Requests/AccountingBillPaymentsDeleteResponse.md)**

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

## CreateBatch

Create multiple bill payments in a single request. Each item is processed independently, so some may be created while others fail; the response returns `200` with one result per item, in the order the items were sent. The maximum number of items accepted per request depends on the connector. Each item is recorded separately from the others, and the accounting system can record one item as more than one payment. Use a [bill payment](https://developers.apideck.com/apis/accounting/reference#tag/Bill-Payments) for one payment to one supplier. When many bills are paid as one bank transaction and you read the reconciled state of that one transaction, use [Bill Payment Runs](https://developers.apideck.com/apis/accounting/reference#tag/Bill-Payment-Runs).

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.billPaymentsBatchAdd" method="post" path="/accounting/bill-payments/batch" -->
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

AccountingBillPaymentsBatchAddRequest req = new AccountingBillPaymentsBatchAddRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    BatchBillPaymentsRequest = new BatchBillPaymentsRequest() {
        Items = new List<BatchBillPaymentsRequestItems>() {
            new BatchBillPaymentsRequestItems() {
                Ref = "item-1",
                Data = new BillPaymentCreateInput() {
                    Currency = Currency.Usd,
                    CurrencyRate = 0.69D,
                    TotalAmount = 49.99D,
                    Reference = "123456",
                    PaymentMethod = "cash",
                    PaymentMethodReference = "123456",
                    PaymentMethodId = "12345",
                    Account = new LinkedLedgerAccount() {
                        Id = "123456",
                        Name = "Bank account",
                        NominalCode = "N091",
                        Code = "453",
                        ParentId = "123456",
                        DisplayId = "123456",
                    },
                    TransactionDate = System.DateTime.Parse("2021-05-01T12:00:00.000Z").ToUniversalTime(),
                    Supplier = new LinkedSupplierInput() {
                        Id = "12345",
                        DisplayName = "Windsurf Shop",
                        Address = new Address() {
                            Id = "123",
                            Type = ApideckUnifySdk.Models.Components.Type.Primary,
                            String = "25 Spring Street, Blackburn, VIC 3130",
                            Name = "HQ US",
                            Line1 = "Main street",
                            Line2 = "apt #",
                            Line3 = "Suite #",
                            Line4 = "delivery instructions",
                            Line5 = "Attention: Finance Dept",
                            StreetNumber = "25",
                            City = "San Francisco",
                            State = "CA",
                            PostalCode = "94104",
                            Country = "US",
                            Latitude = "40.759211",
                            Longitude = "-73.984638",
                            County = "Santa Clara",
                            ContactName = "Elon Musk",
                            Salutation = "Mr",
                            PhoneNumber = "111-111-1111",
                            Fax = "122-111-1111",
                            Email = "elon@musk.com",
                            Website = "https://elonmusk.com",
                            Notes = "Address notes or delivery instructions.",
                            RowVersion = "1-12345",
                        },
                    },
                    CompanyId = "12345",
                    Subsidiary = new LinkedSubsidiaryInput() {
                        DisplayId = "123456",
                        Name = "Acme Inc.",
                    },
                    Reconciled = true,
                    Status = PaymentStatus.Authorised,
                    Type = BillPaymentCreateInputBillPaymentType.AccountsPayable,
                    Allocations = new List<BillPaymentCreateInputAllocations>() {
                        new BillPaymentCreateInputAllocations() {
                            Id = "12345",
                            Type = BillPaymentCreateInputAllocationType.Bill,
                            Amount = 49.99D,
                            AllocationId = "123456",
                        },
                    },
                    Note = "Some notes about this transaction",
                    Number = "123456",
                    TrackingCategories = new List<LinkedTrackingCategory?>() {
                        new LinkedTrackingCategory() {
                            Id = "123456",
                            Code = "100",
                            Name = "New York",
                            ParentId = "123456",
                            ParentName = "New York",
                        },
                    },
                    CustomFields = new List<CustomField>() {
                        CustomField.CreateCustomField1(
                            new CustomField1() {
                                Id = "2389328923893298",
                                Name = "employee_level",
                                RefName = "Marketing",
                                Description = "Employee Level",
                                Value = CustomField1Value.CreateStr(
                                    "Uses Salesforce and Marketo"
                                ),
                            }
                        ),
                    },
                    RowVersion = "1-12345",
                    DisplayId = "123456",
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
            },
        },
    },
};

var res = await sdk.Accounting.BillPayments.CreateBatchAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [AccountingBillPaymentsBatchAddRequest](../../Models/Requests/AccountingBillPaymentsBatchAddRequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[AccountingBillPaymentsBatchAddResponse](../../Models/Requests/AccountingBillPaymentsBatchAddResponse.md)**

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