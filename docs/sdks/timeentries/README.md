# Accounting.TimeEntries

## Overview

### Available Operations

* [List](#list) - List Time Entries
* [Create](#create) - Create Time Entry
* [Get](#get) - Get Time Entry
* [Update](#update) - Update Time Entry
* [Delete](#delete) - Delete Time Entry

## List

List Time Entries

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.timeEntriesAll" method="get" path="/accounting/time-entries" -->
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;
using NodaTime;
using System;
using System.Collections.Generic;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingTimeEntriesAllRequest req = new AccountingTimeEntriesAllRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    Fields = "id,updated_at",
    Filter = new TimeEntriesFilter() {
        UpdatedSince = System.DateTime.Parse("2026-09-01T07:43:32.000Z").ToUniversalTime(),
        StartDate = LocalDate.FromDateTime(System.DateTime.Parse("2026-09-01")),
        EndDate = LocalDate.FromDateTime(System.DateTime.Parse("2026-09-30")),
        ProjectId = "123456",
    },
    Sort = new TimeEntriesSort() {
        By = TimeEntriesSortBy.TransactionDate,
        Direction = SortDirection.Desc,
    },
    PassThrough = new Dictionary<string, object>() {
        { "search", "San Francisco" },
    },
};

AccountingTimeEntriesAllResponse? res = await sdk.Accounting.TimeEntries.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [AccountingTimeEntriesAllRequest](../../Models/Requests/AccountingTimeEntriesAllRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[AccountingTimeEntriesAllResponse](../../Models/Requests/AccountingTimeEntriesAllResponse.md)**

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

Create Time Entry

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.timeEntriesAdd" method="post" path="/accounting/time-entries" -->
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

AccountingTimeEntriesAddRequest req = new AccountingTimeEntriesAddRequest() {
    ServiceId = "salesforce",
    TimeEntry = new TimeEntryInput() {
        Employee = new LinkedEmployee() {
            Id = "12345",
            DisplayId = "EH",
            DisplayName = "Ester Henderson",
        },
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
        UserId = "740add2a-a703-4b8a-a670-1093919c2040",
        TransactionDate = System.DateTime.Parse("2021-05-01T12:00:00.000Z").ToUniversalTime(),
        StartTime = System.DateTime.Parse("2026-09-01T09:00:00.000Z").ToUniversalTime(),
        EndTime = System.DateTime.Parse("2026-09-01T13:30:00.000Z").ToUniversalTime(),
        Hours = 4.75D,
        Customer = new LinkedCustomerInput() {
            Id = "12345",
            DisplayName = "Windsurf Shop",
            Email = "boring@boring.com",
        },
        ProjectId = "12345",
        TaskId = "7be77337-feec-4458-bb1b-dbaa5a4aafce",
        Item = new LinkedInvoiceItem() {
            Id = "12344",
            Code = "120-C",
            Name = "Model Y",
        },
        Rebilling = new Rebilling() {
            Rebillable = true,
            RebillStatus = RebillStatus.Billed,
            LinkedTransactionId = "txn_abc123",
            LinkedTransactionLineId = "line_xyz789",
        },
        HourlyRate = 75D,
        CostRate = 35D,
        Description = "Roof tear-off and underlayment",
        Status = TimeEntryStatus.Approved,
        DepartmentId = "12345",
        LocationId = "12345",
        CompanyId = "12345",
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

var res = await sdk.Accounting.TimeEntries.CreateAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [AccountingTimeEntriesAddRequest](../../Models/Requests/AccountingTimeEntriesAddRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[AccountingTimeEntriesAddResponse](../../Models/Requests/AccountingTimeEntriesAddResponse.md)**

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

Get Time Entry

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.timeEntriesOne" method="get" path="/accounting/time-entries/{id}" -->
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingTimeEntriesOneRequest req = new AccountingTimeEntriesOneRequest() {
    Id = "<id>",
    ServiceId = "salesforce",
    Fields = "id,updated_at",
};

var res = await sdk.Accounting.TimeEntries.GetAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [AccountingTimeEntriesOneRequest](../../Models/Requests/AccountingTimeEntriesOneRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[AccountingTimeEntriesOneResponse](../../Models/Requests/AccountingTimeEntriesOneResponse.md)**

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

Update Time Entry

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.timeEntriesUpdate" method="patch" path="/accounting/time-entries/{id}" -->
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

AccountingTimeEntriesUpdateRequest req = new AccountingTimeEntriesUpdateRequest() {
    Id = "<id>",
    ServiceId = "salesforce",
    TimeEntryUpdateInput = new TimeEntryUpdateInput() {
        Employee = null,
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
        UserId = "740add2a-a703-4b8a-a670-1093919c2040",
        TransactionDate = System.DateTime.Parse("2021-05-01T12:00:00.000Z").ToUniversalTime(),
        StartTime = System.DateTime.Parse("2026-09-01T09:00:00.000Z").ToUniversalTime(),
        EndTime = System.DateTime.Parse("2026-09-01T13:30:00.000Z").ToUniversalTime(),
        Hours = 4.75D,
        Customer = new LinkedCustomerInput() {
            Id = "12345",
            DisplayName = "Windsurf Shop",
            Email = "boring@boring.com",
        },
        ProjectId = "12345",
        TaskId = "7be77337-feec-4458-bb1b-dbaa5a4aafce",
        Item = new LinkedInvoiceItem() {
            Id = "12344",
            Code = "120-C",
            Name = "Model Y",
        },
        Rebilling = new Rebilling() {
            Rebillable = true,
            RebillStatus = RebillStatus.Billed,
            LinkedTransactionId = "txn_abc123",
            LinkedTransactionLineId = "line_xyz789",
        },
        HourlyRate = 75D,
        CostRate = 35D,
        Description = "Roof tear-off and underlayment",
        Status = TimeEntryUpdateInputStatus.Approved,
        DepartmentId = "12345",
        LocationId = "12345",
        CompanyId = "12345",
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

var res = await sdk.Accounting.TimeEntries.UpdateAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [AccountingTimeEntriesUpdateRequest](../../Models/Requests/AccountingTimeEntriesUpdateRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[AccountingTimeEntriesUpdateResponse](../../Models/Requests/AccountingTimeEntriesUpdateResponse.md)**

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

Delete Time Entry

### Example Usage

<!-- UsageSnippet language="csharp" operationID="accounting.timeEntriesDelete" method="delete" path="/accounting/time-entries/{id}" -->
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingTimeEntriesDeleteRequest req = new AccountingTimeEntriesDeleteRequest() {
    Id = "<id>",
    ServiceId = "salesforce",
};

var res = await sdk.Accounting.TimeEntries.DeleteAsync(req);

// handle response
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [AccountingTimeEntriesDeleteRequest](../../Models/Requests/AccountingTimeEntriesDeleteRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[AccountingTimeEntriesDeleteResponse](../../Models/Requests/AccountingTimeEntriesDeleteResponse.md)**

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