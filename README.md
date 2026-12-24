# ApideckUnifySdk

Developer-friendly & type-safe Csharp SDK specifically catered to leverage *ApideckUnifySdk* API.

<div align="left">
    <a href="https://www.speakeasy.com/?utm_source=apideck-unify-sdk&utm_campaign=csharp"><img src="https://custom-icon-badges.demolab.com/badge/-Built%20By%20Speakeasy-212015?style=for-the-badge&logoColor=FBE331&logo=speakeasy&labelColor=545454" /></a>
    <a href="https://opensource.org/licenses/MIT">
        <img src="https://img.shields.io/badge/License-MIT-blue.svg" style="width: 100px; height: 28px;" />
    </a>
</div>


<!-- Start Summary [summary] -->
## Summary

Apideck: The Apideck OpenAPI Spec: SDK Optimized

For more information about the API: [Apideck Developer Docs](https://developers.apideck.com)
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [ApideckUnifySdk](#apideckunifysdk)
  * [SDK Installation](#sdk-installation)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Pagination](#pagination)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

### NuGet

To add the [NuGet](https://www.nuget.org/) package to a .NET project:
```bash
dotnet add package ApideckUnifySdk
```

### Locally

To add a reference to a local instance of the SDK in a .NET project:
```bash
dotnet add reference src/ApideckUnifySdk/ApideckUnifySdk.csproj
```
<!-- End SDK Installation [installation] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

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

AccountingTaxRatesAllRequest req = new AccountingTaxRatesAllRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    Filter = new TaxRatesFilter() {
        Assets = true,
        Equity = true,
        Expenses = true,
        Liabilities = true,
        Revenue = true,
    },
    PassThrough = new Dictionary<string, object>() {
        { "search", "San Francisco" },
    },
    Fields = "id,updated_at",
};

AccountingTaxRatesAllResponse? res = await sdk.Accounting.TaxRates.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name     | Type | Scheme      |
| -------- | ---- | ----------- |
| `ApiKey` | http | HTTP Bearer |

To authenticate with the API the `ApiKey` parameter must be set when initializing the SDK client instance. For example:
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;
using System.Collections.Generic;

var sdk = new Apideck(
    apiKey: "<YOUR_BEARER_TOKEN_HERE>",
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX"
);

AccountingTaxRatesAllRequest req = new AccountingTaxRatesAllRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    Filter = new TaxRatesFilter() {
        Assets = true,
        Equity = true,
        Expenses = true,
        Liabilities = true,
        Revenue = true,
    },
    PassThrough = new Dictionary<string, object>() {
        { "search", "San Francisco" },
    },
    Fields = "id,updated_at",
};

AccountingTaxRatesAllResponse? res = await sdk.Accounting.TaxRates.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Accounting.AgedCreditors](docs/sdks/agedcreditors/README.md)

* [Get](docs/sdks/agedcreditors/README.md#get) - Get Aged Creditors

### [Accounting.AgedDebtors](docs/sdks/ageddebtors/README.md)

* [Get](docs/sdks/ageddebtors/README.md#get) - Get Aged Debtors

### [Accounting.Attachments](docs/sdks/attachments/README.md)

* [List](docs/sdks/attachments/README.md#list) - List Attachments
* [Upload](docs/sdks/attachments/README.md#upload) - Upload attachment
* [Get](docs/sdks/attachments/README.md#get) - Get Attachment
* [Delete](docs/sdks/attachments/README.md#delete) - Delete Attachment
* [Download](docs/sdks/attachments/README.md#download) - Download Attachment

### [Accounting.BalanceSheet](docs/sdks/balancesheet/README.md)

* [Get](docs/sdks/balancesheet/README.md#get) - Get BalanceSheet

### [Accounting.BankAccounts](docs/sdks/bankaccounts/README.md)

* [List](docs/sdks/bankaccounts/README.md#list) - List Bank Accounts
* [Create](docs/sdks/bankaccounts/README.md#create) - Create Bank Account
* [Get](docs/sdks/bankaccounts/README.md#get) - Get Bank Account
* [Update](docs/sdks/bankaccounts/README.md#update) - Update Bank Account
* [Delete](docs/sdks/bankaccounts/README.md#delete) - Delete Bank Account

### [Accounting.BankFeedAccounts](docs/sdks/bankfeedaccounts/README.md)

* [List](docs/sdks/bankfeedaccounts/README.md#list) - List Bank Feed Accounts
* [Create](docs/sdks/bankfeedaccounts/README.md#create) - Create Bank Feed Account
* [Get](docs/sdks/bankfeedaccounts/README.md#get) - Get Bank Feed Account
* [Update](docs/sdks/bankfeedaccounts/README.md#update) - Update Bank Feed Account
* [Delete](docs/sdks/bankfeedaccounts/README.md#delete) - Delete Bank Feed Account

### [Accounting.BankFeedStatements](docs/sdks/bankfeedstatements/README.md)

* [List](docs/sdks/bankfeedstatements/README.md#list) - List Bank Feed Statements
* [Create](docs/sdks/bankfeedstatements/README.md#create) - Create Bank Feed Statement
* [Get](docs/sdks/bankfeedstatements/README.md#get) - Get Bank Feed Statement
* [Update](docs/sdks/bankfeedstatements/README.md#update) - Update Bank Feed Statement
* [Delete](docs/sdks/bankfeedstatements/README.md#delete) - Delete Bank Feed Statement

### [Accounting.BillCreditNotes](docs/sdks/billcreditnotes/README.md)

* [List](docs/sdks/billcreditnotes/README.md#list) - List Bill Credit Notes
* [Create](docs/sdks/billcreditnotes/README.md#create) - Create Bill Credit Note
* [Get](docs/sdks/billcreditnotes/README.md#get) - Get Bill Credit Note
* [Update](docs/sdks/billcreditnotes/README.md#update) - Update Bill Credit Note
* [Delete](docs/sdks/billcreditnotes/README.md#delete) - Delete Bill Credit Note
* [CreateBatch](docs/sdks/billcreditnotes/README.md#createbatch) - Create Bill Credit Notes in batch

### [Accounting.BillPaymentRuns](docs/sdks/billpaymentruns/README.md)

* [List](docs/sdks/billpaymentruns/README.md#list) - List Bill Payment Runs
* [Create](docs/sdks/billpaymentruns/README.md#create) - Create Bill Payment Run
* [Get](docs/sdks/billpaymentruns/README.md#get) - Get Bill Payment Run
* [Delete](docs/sdks/billpaymentruns/README.md#delete) - Delete Bill Payment Run

### [Accounting.BillPayments](docs/sdks/billpayments/README.md)

* [List](docs/sdks/billpayments/README.md#list) - List Bill Payments
* [Create](docs/sdks/billpayments/README.md#create) - Create Bill Payment
* [Get](docs/sdks/billpayments/README.md#get) - Get Bill Payment
* [Update](docs/sdks/billpayments/README.md#update) - Update Bill Payment
* [Delete](docs/sdks/billpayments/README.md#delete) - Delete Bill Payment
* [CreateBatch](docs/sdks/billpayments/README.md#createbatch) - Create Bill Payments in batch

### [Accounting.Bills](docs/sdks/bills/README.md)

* [List](docs/sdks/bills/README.md#list) - List Bills
* [Create](docs/sdks/bills/README.md#create) - Create Bill
* [Get](docs/sdks/bills/README.md#get) - Get Bill
* [Update](docs/sdks/bills/README.md#update) - Update Bill
* [Delete](docs/sdks/bills/README.md#delete) - Delete Bill
* [CreateBatch](docs/sdks/bills/README.md#createbatch) - Create Bills in batch

### [Accounting.Categories](docs/sdks/categories/README.md)

* [List](docs/sdks/categories/README.md#list) - List Categories
* [Get](docs/sdks/categories/README.md#get) - Get Category

### [Accounting.Companies](docs/sdks/companies/README.md)

* [List](docs/sdks/companies/README.md#list) - List companies

### [Accounting.CompanyInfo](docs/sdks/companyinfo/README.md)

* [Get](docs/sdks/companyinfo/README.md#get) - Get company info

### [Accounting.CreditNotes](docs/sdks/creditnotes/README.md)

* [List](docs/sdks/creditnotes/README.md#list) - List Credit Notes
* [Create](docs/sdks/creditnotes/README.md#create) - Create Credit Note
* [Get](docs/sdks/creditnotes/README.md#get) - Get Credit Note
* [Update](docs/sdks/creditnotes/README.md#update) - Update Credit Note
* [Delete](docs/sdks/creditnotes/README.md#delete) - Delete Credit Note
* [CreateBatch](docs/sdks/creditnotes/README.md#createbatch) - Create Credit Notes in batch

### [Accounting.Customers](docs/sdks/customers/README.md)

* [List](docs/sdks/customers/README.md#list) - List Customers
* [Create](docs/sdks/customers/README.md#create) - Create Customer
* [Get](docs/sdks/customers/README.md#get) - Get Customer
* [Update](docs/sdks/customers/README.md#update) - Update Customer
* [Delete](docs/sdks/customers/README.md#delete) - Delete Customer
* [CreateBatch](docs/sdks/customers/README.md#createbatch) - Create Customers in batch

### [Accounting.Departments](docs/sdks/departments/README.md)

* [List](docs/sdks/departments/README.md#list) - List Departments
* [Create](docs/sdks/departments/README.md#create) - Create Department
* [Get](docs/sdks/departments/README.md#get) - Get Department
* [Update](docs/sdks/departments/README.md#update) - Update Department
* [Delete](docs/sdks/departments/README.md#delete) - Delete Department

### [Accounting.Employees](docs/sdks/employees/README.md)

* [List](docs/sdks/employees/README.md#list) - List Employees
* [Create](docs/sdks/employees/README.md#create) - Create Employee
* [Get](docs/sdks/employees/README.md#get) - Get Employee
* [Update](docs/sdks/employees/README.md#update) - Update Employee
* [Delete](docs/sdks/employees/README.md#delete) - Delete Employee

### [Accounting.ExpenseCategories](docs/sdks/expensecategories/README.md)

* [List](docs/sdks/expensecategories/README.md#list) - List Expense Categories
* [Create](docs/sdks/expensecategories/README.md#create) - Create Expense Category
* [Get](docs/sdks/expensecategories/README.md#get) - Get Expense Category
* [Update](docs/sdks/expensecategories/README.md#update) - Update Expense Category
* [Delete](docs/sdks/expensecategories/README.md#delete) - Delete Expense Category

### [Accounting.ExpenseReports](docs/sdks/expensereports/README.md)

* [List](docs/sdks/expensereports/README.md#list) - List Expense Reports
* [Create](docs/sdks/expensereports/README.md#create) - Create Expense Report
* [Get](docs/sdks/expensereports/README.md#get) - Get Expense Report
* [Update](docs/sdks/expensereports/README.md#update) - Update Expense Report
* [Delete](docs/sdks/expensereports/README.md#delete) - Delete Expense Report

### [Accounting.Expenses](docs/sdks/expenses/README.md)

* [List](docs/sdks/expenses/README.md#list) - List Expenses
* [Create](docs/sdks/expenses/README.md#create) - Create Expense
* [Get](docs/sdks/expenses/README.md#get) - Get Expense
* [Update](docs/sdks/expenses/README.md#update) - Update Expense
* [Delete](docs/sdks/expenses/README.md#delete) - Delete Expense

### [Accounting.FiscalPeriods](docs/sdks/fiscalperiods/README.md)

* [List](docs/sdks/fiscalperiods/README.md#list) - List Fiscal Periods
* [Get](docs/sdks/fiscalperiods/README.md#get) - Get Fiscal Period

### [Accounting.GeneralLedgerTransactions](docs/sdks/generalledgertransactions/README.md)

* [List](docs/sdks/generalledgertransactions/README.md#list) - List General Ledger Transactions
* [Get](docs/sdks/generalledgertransactions/README.md#get) - Get General Ledger Transaction

### [Accounting.GoodsReceipts](docs/sdks/goodsreceipts/README.md)

* [List](docs/sdks/goodsreceipts/README.md#list) - List Goods Receipts
* [Create](docs/sdks/goodsreceipts/README.md#create) - Create Goods Receipt
* [Get](docs/sdks/goodsreceipts/README.md#get) - Get Goods Receipt

### [Accounting.InvoiceItems](docs/sdks/invoiceitems/README.md)

* [List](docs/sdks/invoiceitems/README.md#list) - List Invoice Items
* [Create](docs/sdks/invoiceitems/README.md#create) - Create Invoice Item
* [Get](docs/sdks/invoiceitems/README.md#get) - Get Invoice Item
* [Update](docs/sdks/invoiceitems/README.md#update) - Update Invoice Item
* [Delete](docs/sdks/invoiceitems/README.md#delete) - Delete Invoice Item

### [Accounting.Invoices](docs/sdks/invoices/README.md)

* [List](docs/sdks/invoices/README.md#list) - List Invoices
* [Create](docs/sdks/invoices/README.md#create) - Create Invoice
* [Get](docs/sdks/invoices/README.md#get) - Get Invoice
* [Update](docs/sdks/invoices/README.md#update) - Update Invoice
* [Delete](docs/sdks/invoices/README.md#delete) - Delete Invoice
* [CreateBatch](docs/sdks/invoices/README.md#createbatch) - Create Invoices in batch

### [Accounting.JournalEntries](docs/sdks/journalentries/README.md)

* [List](docs/sdks/journalentries/README.md#list) - List Journal Entries
* [Create](docs/sdks/journalentries/README.md#create) - Create Journal Entry
* [Get](docs/sdks/journalentries/README.md#get) - Get Journal Entry
* [Update](docs/sdks/journalentries/README.md#update) - Update Journal Entry
* [Delete](docs/sdks/journalentries/README.md#delete) - Delete Journal Entry
* [CreateBatch](docs/sdks/journalentries/README.md#createbatch) - Create Journal Entries in batch

### [Accounting.Journals](docs/sdks/journals/README.md)

* [List](docs/sdks/journals/README.md#list) - List Journals
* [Create](docs/sdks/journals/README.md#create) - Create Journal
* [Get](docs/sdks/journals/README.md#get) - Get Journal
* [Update](docs/sdks/journals/README.md#update) - Update Journal
* [Delete](docs/sdks/journals/README.md#delete) - Delete Journal

### [Accounting.LedgerAccounts](docs/sdks/ledgeraccounts/README.md)

* [List](docs/sdks/ledgeraccounts/README.md#list) - List Ledger Accounts
* [Create](docs/sdks/ledgeraccounts/README.md#create) - Create Ledger Account
* [Get](docs/sdks/ledgeraccounts/README.md#get) - Get Ledger Account
* [Update](docs/sdks/ledgeraccounts/README.md#update) - Update Ledger Account
* [Delete](docs/sdks/ledgeraccounts/README.md#delete) - Delete Ledger Account
* [CreateBatch](docs/sdks/ledgeraccounts/README.md#createbatch) - Create Ledger Accounts in batch

### [Accounting.Locations](docs/sdks/locations/README.md)

* [List](docs/sdks/locations/README.md#list) - List Locations
* [Create](docs/sdks/locations/README.md#create) - Create Location
* [Get](docs/sdks/locations/README.md#get) - Get Location
* [Update](docs/sdks/locations/README.md#update) - Update Location
* [Delete](docs/sdks/locations/README.md#delete) - Delete Location

### [Accounting.PaymentMethods](docs/sdks/paymentmethods/README.md)

* [List](docs/sdks/paymentmethods/README.md#list) - List Payment Methods
* [Create](docs/sdks/paymentmethods/README.md#create) - Create Payment Method
* [Get](docs/sdks/paymentmethods/README.md#get) - Get Payment Method
* [Update](docs/sdks/paymentmethods/README.md#update) - Update Payment Method
* [Delete](docs/sdks/paymentmethods/README.md#delete) - Delete Payment Method

### [Accounting.Payments](docs/sdks/payments/README.md)

* [List](docs/sdks/payments/README.md#list) - List Payments
* [Create](docs/sdks/payments/README.md#create) - Create Payment
* [Get](docs/sdks/payments/README.md#get) - Get Payment
* [Update](docs/sdks/payments/README.md#update) - Update Payment
* [Delete](docs/sdks/payments/README.md#delete) - Delete Payment
* [CreateBatch](docs/sdks/payments/README.md#createbatch) - Create Payments in batch

### [Accounting.ProfitAndLoss](docs/sdks/profitandloss/README.md)

* [Get](docs/sdks/profitandloss/README.md#get) - Get Profit and Loss

### [Accounting.Projects](docs/sdks/projects/README.md)

* [List](docs/sdks/projects/README.md#list) - List projects
* [Create](docs/sdks/projects/README.md#create) - Create project
* [Get](docs/sdks/projects/README.md#get) - Get project
* [Update](docs/sdks/projects/README.md#update) - Update project
* [Delete](docs/sdks/projects/README.md#delete) - Delete project

### [Accounting.PurchaseOrders](docs/sdks/purchaseorders/README.md)

* [List](docs/sdks/purchaseorders/README.md#list) - List Purchase Orders
* [Create](docs/sdks/purchaseorders/README.md#create) - Create Purchase Order
* [Get](docs/sdks/purchaseorders/README.md#get) - Get Purchase Order
* [Update](docs/sdks/purchaseorders/README.md#update) - Update Purchase Order
* [Delete](docs/sdks/purchaseorders/README.md#delete) - Delete Purchase Order

### [Accounting.Quotes](docs/sdks/quotes/README.md)

* [List](docs/sdks/quotes/README.md#list) - List Quotes
* [Create](docs/sdks/quotes/README.md#create) - Create Quote
* [Get](docs/sdks/quotes/README.md#get) - Get Quote
* [Update](docs/sdks/quotes/README.md#update) - Update Quote
* [Delete](docs/sdks/quotes/README.md#delete) - Delete Quote

### [Accounting.Refunds](docs/sdks/refunds/README.md)

* [List](docs/sdks/refunds/README.md#list) - List Refunds
* [Create](docs/sdks/refunds/README.md#create) - Create Refund
* [Get](docs/sdks/refunds/README.md#get) - Get Refund
* [Update](docs/sdks/refunds/README.md#update) - Update Refund
* [Delete](docs/sdks/refunds/README.md#delete) - Delete Refund

### [Accounting.SalesOrders](docs/sdks/salesorders/README.md)

* [List](docs/sdks/salesorders/README.md#list) - List Sales Orders
* [Create](docs/sdks/salesorders/README.md#create) - Create Sales Order
* [Get](docs/sdks/salesorders/README.md#get) - Get Sales Order
* [Update](docs/sdks/salesorders/README.md#update) - Update Sales Order
* [Delete](docs/sdks/salesorders/README.md#delete) - Delete Sales Order

### [Accounting.SalesReceipts](docs/sdks/salesreceipts/README.md)

* [List](docs/sdks/salesreceipts/README.md#list) - List Sales Receipts
* [Create](docs/sdks/salesreceipts/README.md#create) - Create Sales Receipt
* [Get](docs/sdks/salesreceipts/README.md#get) - Get Sales Receipt
* [Update](docs/sdks/salesreceipts/README.md#update) - Update Sales Receipt
* [Delete](docs/sdks/salesreceipts/README.md#delete) - Delete Sales Receipt

### [Accounting.Subsidiaries](docs/sdks/subsidiaries/README.md)

* [List](docs/sdks/subsidiaries/README.md#list) - List Subsidiaries
* [Create](docs/sdks/subsidiaries/README.md#create) - Create Subsidiary
* [Get](docs/sdks/subsidiaries/README.md#get) - Get Subsidiary
* [Update](docs/sdks/subsidiaries/README.md#update) - Update Subsidiary
* [Delete](docs/sdks/subsidiaries/README.md#delete) - Delete Subsidiary

### [Accounting.Suppliers](docs/sdks/suppliers/README.md)

* [List](docs/sdks/suppliers/README.md#list) - List Suppliers
* [Create](docs/sdks/suppliers/README.md#create) - Create Supplier
* [Get](docs/sdks/suppliers/README.md#get) - Get Supplier
* [Update](docs/sdks/suppliers/README.md#update) - Update Supplier
* [Delete](docs/sdks/suppliers/README.md#delete) - Delete Supplier
* [CreateBatch](docs/sdks/suppliers/README.md#createbatch) - Create Suppliers in batch

### [Accounting.TaxRates](docs/sdks/taxrates/README.md)

* [List](docs/sdks/taxrates/README.md#list) - List Tax Rates
* [Create](docs/sdks/taxrates/README.md#create) - Create Tax Rate
* [Get](docs/sdks/taxrates/README.md#get) - Get Tax Rate
* [Update](docs/sdks/taxrates/README.md#update) - Update Tax Rate
* [Delete](docs/sdks/taxrates/README.md#delete) - Delete Tax Rate

### [Accounting.TimeEntries](docs/sdks/timeentries/README.md)

* [List](docs/sdks/timeentries/README.md#list) - List Time Entries
* [Create](docs/sdks/timeentries/README.md#create) - Create Time Entry
* [Get](docs/sdks/timeentries/README.md#get) - Get Time Entry
* [Update](docs/sdks/timeentries/README.md#update) - Update Time Entry
* [Delete](docs/sdks/timeentries/README.md#delete) - Delete Time Entry

### [Accounting.TrackingCategories](docs/sdks/trackingcategories/README.md)

* [List](docs/sdks/trackingcategories/README.md#list) - List Tracking Categories
* [Create](docs/sdks/trackingcategories/README.md#create) - Create Tracking Category
* [Get](docs/sdks/trackingcategories/README.md#get) - Get Tracking Category
* [Update](docs/sdks/trackingcategories/README.md#update) - Update Tracking Category
* [Delete](docs/sdks/trackingcategories/README.md#delete) - Delete Tracking Category
* [CreateBatch](docs/sdks/trackingcategories/README.md#createbatch) - Create Tracking Categories in batch

### [Accounting.TrialBalance](docs/sdks/trialbalance/README.md)

* [Get](docs/sdks/trialbalance/README.md#get) - Get Trial Balance

### [Ats.Applicants](docs/sdks/applicants/README.md)

* [List](docs/sdks/applicants/README.md#list) - List Applicants
* [Create](docs/sdks/applicants/README.md#create) - Create Applicant
* [Get](docs/sdks/applicants/README.md#get) - Get Applicant
* [Update](docs/sdks/applicants/README.md#update) - Update Applicant
* [Delete](docs/sdks/applicants/README.md#delete) - Delete Applicant

### [Ats.Applications](docs/sdks/applications/README.md)

* [List](docs/sdks/applications/README.md#list) - List Applications
* [Create](docs/sdks/applications/README.md#create) - Create Application
* [Get](docs/sdks/applications/README.md#get) - Get Application
* [Update](docs/sdks/applications/README.md#update) - Update Application
* [Delete](docs/sdks/applications/README.md#delete) - Delete Application

### [Ats.Jobs](docs/sdks/jobs/README.md)

* [List](docs/sdks/jobs/README.md#list) - List Jobs
* [Create](docs/sdks/jobs/README.md#create) - Create Job
* [Get](docs/sdks/jobs/README.md#get) - Get Job
* [Update](docs/sdks/jobs/README.md#update) - Update Job
* [Delete](docs/sdks/jobs/README.md#delete) - Delete Job

### [Connector.ApiResourceCoverage](docs/sdks/apiresourcecoverage/README.md)

* [Get](docs/sdks/apiresourcecoverage/README.md#get) - Get API Resource Coverage

### [Connector.ApiResources](docs/sdks/apiresources/README.md)

* [Get](docs/sdks/apiresources/README.md#get) - Get API Resource

### [Connector.Apis](docs/sdks/apis/README.md)

* [List](docs/sdks/apis/README.md#list) - List APIs
* [Get](docs/sdks/apis/README.md#get) - Get API

### [Connector.ConnectorDocs](docs/sdks/connectordocs/README.md)

* [Get](docs/sdks/connectordocs/README.md#get) - Get Connector Doc content

### [Connector.ConnectorResources](docs/sdks/connectorresources/README.md)

* [Get](docs/sdks/connectorresources/README.md#get) - Get Connector Resource

### [Connector.Connectors](docs/sdks/connectors/README.md)

* [List](docs/sdks/connectors/README.md#list) - List Connectors
* [Get](docs/sdks/connectors/README.md#get) - Get Connector

### [Crm.Activities](docs/sdks/activities/README.md)

* [List](docs/sdks/activities/README.md#list) - List activities
* [Create](docs/sdks/activities/README.md#create) - Create activity
* [Get](docs/sdks/activities/README.md#get) - Get activity
* [Update](docs/sdks/activities/README.md#update) - Update activity
* [Delete](docs/sdks/activities/README.md#delete) - Delete activity

### [Crm.Companies](docs/sdks/apideckcompanies/README.md)

* [List](docs/sdks/apideckcompanies/README.md#list) - List companies
* [Create](docs/sdks/apideckcompanies/README.md#create) - Create company
* [Get](docs/sdks/apideckcompanies/README.md#get) - Get company
* [Update](docs/sdks/apideckcompanies/README.md#update) - Update company
* [Delete](docs/sdks/apideckcompanies/README.md#delete) - Delete company

### [Crm.Contacts](docs/sdks/contacts/README.md)

* [List](docs/sdks/contacts/README.md#list) - List contacts
* [Create](docs/sdks/contacts/README.md#create) - Create contact
* [Get](docs/sdks/contacts/README.md#get) - Get contact
* [Update](docs/sdks/contacts/README.md#update) - Update contact
* [Delete](docs/sdks/contacts/README.md#delete) - Delete contact

### [Crm.CustomObjects](docs/sdks/customobjects/README.md)

* [List](docs/sdks/customobjects/README.md#list) - List custom objects
* [Create](docs/sdks/customobjects/README.md#create) - Create custom object
* [Get](docs/sdks/customobjects/README.md#get) - Get custom object
* [Update](docs/sdks/customobjects/README.md#update) - Update custom object
* [Delete](docs/sdks/customobjects/README.md#delete) - Delete custom object

### [Crm.CustomObjectSchemas](docs/sdks/customobjectschemas/README.md)

* [List](docs/sdks/customobjectschemas/README.md#list) - List custom object schemas
* [Create](docs/sdks/customobjectschemas/README.md#create) - Create custom object schema
* [Get](docs/sdks/customobjectschemas/README.md#get) - Get custom object schema
* [Update](docs/sdks/customobjectschemas/README.md#update) - Update custom object schema
* [Delete](docs/sdks/customobjectschemas/README.md#delete) - Delete custom object schema

### [Crm.Leads](docs/sdks/leads/README.md)

* [List](docs/sdks/leads/README.md#list) - List leads
* [Create](docs/sdks/leads/README.md#create) - Create lead
* [Get](docs/sdks/leads/README.md#get) - Get lead
* [Update](docs/sdks/leads/README.md#update) - Update lead
* [Delete](docs/sdks/leads/README.md#delete) - Delete lead

### [Crm.ListMembers](docs/sdks/listmembers/README.md)

* [List](docs/sdks/listmembers/README.md#list) - List list members

### [Crm.Lists](docs/sdks/lists/README.md)

* [List](docs/sdks/lists/README.md#list) - List lists
* [Get](docs/sdks/lists/README.md#get) - Get list

### [Crm.Notes](docs/sdks/notes/README.md)

* [List](docs/sdks/notes/README.md#list) - List notes
* [Create](docs/sdks/notes/README.md#create) - Create note
* [Get](docs/sdks/notes/README.md#get) - Get note
* [Update](docs/sdks/notes/README.md#update) - Update note
* [Delete](docs/sdks/notes/README.md#delete) - Delete note

### [Crm.Opportunities](docs/sdks/opportunities/README.md)

* [List](docs/sdks/opportunities/README.md#list) - List opportunities
* [Create](docs/sdks/opportunities/README.md#create) - Create opportunity
* [Get](docs/sdks/opportunities/README.md#get) - Get opportunity
* [Update](docs/sdks/opportunities/README.md#update) - Update opportunity
* [Delete](docs/sdks/opportunities/README.md#delete) - Delete opportunity

### [Crm.Pipelines](docs/sdks/pipelines/README.md)

* [List](docs/sdks/pipelines/README.md#list) - List pipelines
* [Create](docs/sdks/pipelines/README.md#create) - Create pipeline
* [Get](docs/sdks/pipelines/README.md#get) - Get pipeline
* [Update](docs/sdks/pipelines/README.md#update) - Update pipeline
* [Delete](docs/sdks/pipelines/README.md#delete) - Delete pipeline

### [Crm.Users](docs/sdks/users/README.md)

* [List](docs/sdks/users/README.md#list) - List users
* [Create](docs/sdks/users/README.md#create) - Create user
* [Get](docs/sdks/users/README.md#get) - Get user
* [Update](docs/sdks/users/README.md#update) - Update user
* [Delete](docs/sdks/users/README.md#delete) - Delete user

### [Ecommerce.Customers](docs/sdks/apideckcustomers/README.md)

* [List](docs/sdks/apideckcustomers/README.md#list) - List Customers
* [Get](docs/sdks/apideckcustomers/README.md#get) - Get Customer

### [Ecommerce.Orders](docs/sdks/orders/README.md)

* [List](docs/sdks/orders/README.md#list) - List Orders
* [Get](docs/sdks/orders/README.md#get) - Get Order

### [Ecommerce.Products](docs/sdks/products/README.md)

* [List](docs/sdks/products/README.md#list) - List Products
* [Get](docs/sdks/products/README.md#get) - Get Product

### [Ecommerce.Stores](docs/sdks/stores/README.md)

* [Get](docs/sdks/stores/README.md#get) - Get Store

### [FileStorage.DriveGroups](docs/sdks/drivegroups/README.md)

* [List](docs/sdks/drivegroups/README.md#list) - List DriveGroups
* [Create](docs/sdks/drivegroups/README.md#create) - Create DriveGroup
* [Get](docs/sdks/drivegroups/README.md#get) - Get DriveGroup
* [Update](docs/sdks/drivegroups/README.md#update) - Update DriveGroup
* [Delete](docs/sdks/drivegroups/README.md#delete) - Delete DriveGroup

### [FileStorage.Drives](docs/sdks/drives/README.md)

* [List](docs/sdks/drives/README.md#list) - List Drives
* [Create](docs/sdks/drives/README.md#create) - Create Drive
* [Get](docs/sdks/drives/README.md#get) - Get Drive
* [Update](docs/sdks/drives/README.md#update) - Update Drive
* [Delete](docs/sdks/drives/README.md#delete) - Delete Drive

### [FileStorage.Files](docs/sdks/files/README.md)

* [List](docs/sdks/files/README.md#list) - List Files
* [Search](docs/sdks/files/README.md#search) - Search Files
* [Get](docs/sdks/files/README.md#get) - Get File
* [Update](docs/sdks/files/README.md#update) - Rename or move File
* [Delete](docs/sdks/files/README.md#delete) - Delete File
* [Download](docs/sdks/files/README.md#download) - Download File
* [Export](docs/sdks/files/README.md#export) - Export File

### [FileStorage.Folders](docs/sdks/folders/README.md)

* [Create](docs/sdks/folders/README.md#create) - Create Folder
* [Get](docs/sdks/folders/README.md#get) - Get Folder
* [Update](docs/sdks/folders/README.md#update) - Rename or move Folder
* [Delete](docs/sdks/folders/README.md#delete) - Delete Folder
* [Copy](docs/sdks/folders/README.md#copy) - Copy Folder

### [FileStorage.SharedLinks](docs/sdks/sharedlinks/README.md)

* [List](docs/sdks/sharedlinks/README.md#list) - List Shared Links
* [Create](docs/sdks/sharedlinks/README.md#create) - Create Shared Link
* [Get](docs/sdks/sharedlinks/README.md#get) - Get Shared Link
* [Update](docs/sdks/sharedlinks/README.md#update) - Update Shared Link
* [Delete](docs/sdks/sharedlinks/README.md#delete) - Delete Shared Link

### [FileStorage.UploadSessions](docs/sdks/uploadsessions/README.md)

* [Create](docs/sdks/uploadsessions/README.md#create) - Start Upload Session
* [Get](docs/sdks/uploadsessions/README.md#get) - Get Upload Session
* [Upload](docs/sdks/uploadsessions/README.md#upload) - Upload part of File to Upload Session
* [Delete](docs/sdks/uploadsessions/README.md#delete) - Abort Upload Session
* [Finish](docs/sdks/uploadsessions/README.md#finish) - Finish Upload Session

### [Hris.Companies](docs/sdks/apideckhriscompanies/README.md)

* [List](docs/sdks/apideckhriscompanies/README.md#list) - List Companies
* [Create](docs/sdks/apideckhriscompanies/README.md#create) - Create Company
* [Get](docs/sdks/apideckhriscompanies/README.md#get) - Get Company
* [Update](docs/sdks/apideckhriscompanies/README.md#update) - Update Company
* [Delete](docs/sdks/apideckhriscompanies/README.md#delete) - Delete Company

### [Hris.Departments](docs/sdks/apideckdepartments/README.md)

* [List](docs/sdks/apideckdepartments/README.md#list) - List Departments
* [Create](docs/sdks/apideckdepartments/README.md#create) - Create Department
* [Get](docs/sdks/apideckdepartments/README.md#get) - Get Department
* [Update](docs/sdks/apideckdepartments/README.md#update) - Update Department
* [Delete](docs/sdks/apideckdepartments/README.md#delete) - Delete Department

### [Hris.EmployeePayrolls](docs/sdks/employeepayrolls/README.md)

* [List](docs/sdks/employeepayrolls/README.md#list) - List Employee Payrolls
* [Get](docs/sdks/employeepayrolls/README.md#get) - Get Employee Payroll

### [Hris.Employees](docs/sdks/apideckemployees/README.md)

* [List](docs/sdks/apideckemployees/README.md#list) - List Employees
* [Create](docs/sdks/apideckemployees/README.md#create) - Create Employee
* [Get](docs/sdks/apideckemployees/README.md#get) - Get Employee
* [Update](docs/sdks/apideckemployees/README.md#update) - Update Employee
* [Delete](docs/sdks/apideckemployees/README.md#delete) - Delete Employee

### [Hris.EmployeeSchedules](docs/sdks/employeeschedules/README.md)

* [List](docs/sdks/employeeschedules/README.md#list) - List Employee Schedules

### [Hris.Payrolls](docs/sdks/payrolls/README.md)

* [List](docs/sdks/payrolls/README.md#list) - List Payroll
* [Get](docs/sdks/payrolls/README.md#get) - Get Payroll

### [Hris.TimeOffRequests](docs/sdks/timeoffrequests/README.md)

* [List](docs/sdks/timeoffrequests/README.md#list) - List Time Off Requests
* [Create](docs/sdks/timeoffrequests/README.md#create) - Create Time Off Request
* [Get](docs/sdks/timeoffrequests/README.md#get) - Get Time Off Request
* [Update](docs/sdks/timeoffrequests/README.md#update) - Update Time Off Request
* [Delete](docs/sdks/timeoffrequests/README.md#delete) - Delete Time Off Request

### [IssueTracking.Collections](docs/sdks/collections/README.md)

* [List](docs/sdks/collections/README.md#list) - List Collections
* [Get](docs/sdks/collections/README.md#get) - Get Collection

### [IssueTracking.CollectionTags](docs/sdks/collectiontags/README.md)

* [List](docs/sdks/collectiontags/README.md#list) - List Tags

### [IssueTracking.CollectionTicketComments](docs/sdks/collectionticketcomments/README.md)

* [List](docs/sdks/collectionticketcomments/README.md#list) - List Comments
* [Create](docs/sdks/collectionticketcomments/README.md#create) - Create Comment
* [Get](docs/sdks/collectionticketcomments/README.md#get) - Get Comment
* [Update](docs/sdks/collectionticketcomments/README.md#update) - Update Comment
* [Delete](docs/sdks/collectionticketcomments/README.md#delete) - Delete Comment

### [IssueTracking.CollectionTickets](docs/sdks/collectiontickets/README.md)

* [List](docs/sdks/collectiontickets/README.md#list) - List Tickets
* [Create](docs/sdks/collectiontickets/README.md#create) - Create Ticket
* [Get](docs/sdks/collectiontickets/README.md#get) - Get Ticket
* [Update](docs/sdks/collectiontickets/README.md#update) - Update Ticket
* [Delete](docs/sdks/collectiontickets/README.md#delete) - Delete Ticket

### [IssueTracking.CollectionUsers](docs/sdks/collectionusers/README.md)

* [List](docs/sdks/collectionusers/README.md#list) - List Users
* [Get](docs/sdks/collectionusers/README.md#get) - Get user

### [Proxy](docs/sdks/proxy/README.md)

* [Get](docs/sdks/proxy/README.md#get) - GET
* [Options](docs/sdks/proxy/README.md#options) - OPTIONS
* [Post](docs/sdks/proxy/README.md#post) - POST
* [Put](docs/sdks/proxy/README.md#put) - PUT
* [Patch](docs/sdks/proxy/README.md#patch) - PATCH
* [Delete](docs/sdks/proxy/README.md#delete) - DELETE

### [Sms.Messages](docs/sdks/messages/README.md)

* [List](docs/sdks/messages/README.md#list) - List Messages
* [Create](docs/sdks/messages/README.md#create) - Create Message
* [Get](docs/sdks/messages/README.md#get) - Get Message
* [Update](docs/sdks/messages/README.md#update) - Update Message
* [Delete](docs/sdks/messages/README.md#delete) - Delete Message

### [Vault.ConnectionConsent](docs/sdks/connectionconsent/README.md)

* [Update](docs/sdks/connectionconsent/README.md#update) - Update consent state

### [Vault.ConnectionConsents](docs/sdks/connectionconsents/README.md)

* [List](docs/sdks/connectionconsents/README.md#list) - Get consent records

### [Vault.ConnectionCustomMappings](docs/sdks/connectioncustommappings/README.md)

* [List](docs/sdks/connectioncustommappings/README.md#list) - List connection custom mappings

### [Vault.Connections](docs/sdks/connections/README.md)

* [List](docs/sdks/connections/README.md#list) - Get all connections
* [Get](docs/sdks/connections/README.md#get) - Get connection
* [Update](docs/sdks/connections/README.md#update) - Update connection
* [Delete](docs/sdks/connections/README.md#delete) - Deletes a connection
* [Imports](docs/sdks/connections/README.md#imports) - Import connection
* [Migrate](docs/sdks/connections/README.md#migrate) - Migrate connection
* [Token](docs/sdks/connections/README.md#token) - Authorize Access Token
* [Confirm](docs/sdks/connections/README.md#confirm) - Confirm Connection

### [Vault.ConnectionSettings](docs/sdks/connectionsettings/README.md)

* [List](docs/sdks/connectionsettings/README.md#list) - Get resource settings
* [Update](docs/sdks/connectionsettings/README.md#update) - Update settings

### [Vault.ConsumerRequestCounts](docs/sdks/consumerrequestcounts/README.md)

* [List](docs/sdks/consumerrequestcounts/README.md#list) - Consumer request counts

### [Vault.Consumers](docs/sdks/consumers/README.md)

* [Create](docs/sdks/consumers/README.md#create) - Create consumer
* [List](docs/sdks/consumers/README.md#list) - Get all consumers
* [Get](docs/sdks/consumers/README.md#get) - Get consumer
* [Update](docs/sdks/consumers/README.md#update) - Update consumer
* [Delete](docs/sdks/consumers/README.md#delete) - Delete consumer

### [Vault.CreateCallback](docs/sdks/createcallback/README.md)

* [State](docs/sdks/createcallback/README.md#state) - Create Callback State

### [Vault.CustomFields](docs/sdks/customfields/README.md)

* [List](docs/sdks/customfields/README.md#list) - Get resource custom fields

### [Vault.CustomMappings](docs/sdks/custommappings/README.md)

* [List](docs/sdks/custommappings/README.md#list) - List custom mappings

### [Vault.Logs](docs/sdks/logs/README.md)

* [List](docs/sdks/logs/README.md#list) - Get all consumer request logs

### [Vault.Sessions](docs/sdks/sessions/README.md)

* [Create](docs/sdks/sessions/README.md#create) - Create Session

### [Vault.ValidateConnection](docs/sdks/validateconnection/README.md)

* [State](docs/sdks/validateconnection/README.md#state) - Validate Connection State

### [Webhook.WebhookConsumers](docs/sdks/webhookconsumers/README.md)

* [List](docs/sdks/webhookconsumers/README.md#list) - List webhook consumers
* [Create](docs/sdks/webhookconsumers/README.md#create) - Add webhook consumers
* [Get](docs/sdks/webhookconsumers/README.md#get) - Get webhook consumer
* [Delete](docs/sdks/webhookconsumers/README.md#delete) - Remove webhook consumer

### [Webhook.Webhooks](docs/sdks/webhooks/README.md)

* [List](docs/sdks/webhooks/README.md#list) - List webhook subscriptions
* [Create](docs/sdks/webhooks/README.md#create) - Create webhook subscription
* [Get](docs/sdks/webhooks/README.md#get) - Get webhook subscription
* [Update](docs/sdks/webhooks/README.md#update) - Update webhook subscription
* [Delete](docs/sdks/webhooks/README.md#delete) - Delete webhook subscription

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Pagination [pagination] -->
## Pagination

Some of the endpoints in this SDK support pagination. To use pagination, you make your SDK calls as usual, but the
returned response object will have a `Next` method that can be called to pull down the next group of results. If the
return value of `Next` is `null`, then there are no more pages to be fetched.

Here's an example of one such pagination call:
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

AccountingTaxRatesAllRequest req = new AccountingTaxRatesAllRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    Filter = new TaxRatesFilter() {
        Assets = true,
        Equity = true,
        Expenses = true,
        Liabilities = true,
        Revenue = true,
    },
    PassThrough = new Dictionary<string, object>() {
        { "search", "San Francisco" },
    },
    Fields = "id,updated_at",
};

AccountingTaxRatesAllResponse? res = await sdk.Accounting.TaxRates.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```
<!-- End Pagination [pagination] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply pass a `RetryConfig` to the call:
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

AccountingTaxRatesAllRequest req = new AccountingTaxRatesAllRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    Filter = new TaxRatesFilter() {
        Assets = true,
        Equity = true,
        Expenses = true,
        Liabilities = true,
        Revenue = true,
    },
    PassThrough = new Dictionary<string, object>() {
        { "search", "San Francisco" },
    },
    Fields = "id,updated_at",
};

AccountingTaxRatesAllResponse? res = await sdk.Accounting.TaxRates.ListAsync(
    retryConfig: new RetryConfig(
        strategy: RetryConfig.RetryStrategy.BACKOFF,
        backoff: new BackoffStrategy(
            initialIntervalMs: 1L,
            maxIntervalMs: 50L,
            maxElapsedTimeMs: 100L,
            exponent: 1.1
        ),
        retryConnectionErrors: false
    ),
    request: req
);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `RetryConfig` optional parameter when intitializing the SDK:
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;
using System.Collections.Generic;

var sdk = new Apideck(
    retryConfig: new RetryConfig(
        strategy: RetryConfig.RetryStrategy.BACKOFF,
        backoff: new BackoffStrategy(
            initialIntervalMs: 1L,
            maxIntervalMs: 50L,
            maxElapsedTimeMs: 100L,
            exponent: 1.1
        ),
        retryConnectionErrors: false
    ),
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingTaxRatesAllRequest req = new AccountingTaxRatesAllRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    Filter = new TaxRatesFilter() {
        Assets = true,
        Equity = true,
        Expenses = true,
        Liabilities = true,
        Revenue = true,
    },
    PassThrough = new Dictionary<string, object>() {
        { "search", "San Francisco" },
    },
    Fields = "id,updated_at",
};

AccountingTaxRatesAllResponse? res = await sdk.Accounting.TaxRates.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`BaseException`](./src/ApideckUnifySdk/Models/Errors/BaseException.cs) is the base exception class for all HTTP error responses. It has the following properties:

| Property      | Type                  | Description           |
|---------------|-----------------------|-----------------------|
| `Message`     | *string*              | Error message         |
| `Request`     | *HttpRequestMessage*  | HTTP request object   |
| `Response`    | *HttpResponseMessage* | HTTP response object  |

Some exceptions in this SDK include an additional `Payload` field, which will contain deserialized custom error data when present. Possible exceptions are listed in the [Error Classes](#error-classes) section.

### Example

```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Errors;
using ApideckUnifySdk.Models.Requests;
using System.Collections.Generic;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

try
{
    AccountingTaxRatesAllRequest req = new AccountingTaxRatesAllRequest() {
        ServiceId = "salesforce",
        CompanyId = "12345",
        Filter = new TaxRatesFilter() {
            Assets = true,
            Equity = true,
            Expenses = true,
            Liabilities = true,
            Revenue = true,
        },
        PassThrough = new Dictionary<string, object>() {
            { "search", "San Francisco" },
        },
        Fields = "id,updated_at",
    };

    AccountingTaxRatesAllResponse? res = await sdk.Accounting.TaxRates.ListAsync(req);

    while(res != null)
    {
        // handle items

        res = await res.Next!();
    }
}
catch (BaseException ex)  // all SDK exceptions inherit from BaseException
{
    // ex.ToString() provides a detailed error message
    System.Console.WriteLine(ex);

    // Base exception fields
    HttpRequestMessage request = ex.Request;
    HttpResponseMessage response = ex.Response;
    var statusCode = (int)response.StatusCode;
    var responseBody = ex.Body;

    if (ex is BadRequestResponse) // different exceptions may be thrown depending on the method
    {
        // Check error data fields
        BadRequestResponsePayload payload = ex.Payload;
        double StatusCode = payload.StatusCode;
        string Error = payload.Error;
        // ...

        // If the response body did not match the expected schema, details are made
        // available in the DeserializationException field
        if (ex.DeserializationException != null)
        {
            ResponseValidationException validationEx = ex.DeserializationException;
            System.Console.WriteLine(validationEx.Message);
            Exception? cause = validationEx.InnerException;
        }
    }

    // An underlying cause may be provided
    if (ex.InnerException != null)
    {
        Exception cause = ex.InnerException;
    }
}
catch (System.Net.Http.HttpRequestException ex)
{
    // Check ex.InnerException for Network connectivity errors
}
```

### Error Classes

**Primary exceptions:**
* [`BaseException`](./src/ApideckUnifySdk/Models/Errors/BaseException.cs): The base class for HTTP error responses.
  * [`UnauthorizedResponse`](./src/ApideckUnifySdk/Models/Errors/UnauthorizedResponse.cs): Unauthorized. Status code `401`. *
  * [`PaymentRequiredResponse`](./src/ApideckUnifySdk/Models/Errors/PaymentRequiredResponse.cs): Payment Required. Status code `402`. *
  * [`NotFoundResponse`](./src/ApideckUnifySdk/Models/Errors/NotFoundResponse.cs): The specified resource was not found. Status code `404`. *
  * [`BadRequestResponse`](./src/ApideckUnifySdk/Models/Errors/BadRequestResponse.cs): Bad Request. Status code `400`. *
  * [`UnprocessableResponse`](./src/ApideckUnifySdk/Models/Errors/UnprocessableResponse.cs): Unprocessable. Status code `422`. *
  * [`MethodNotAllowedResponse`](./src/ApideckUnifySdk/Models/Errors/MethodNotAllowedResponse.cs): The connector cannot serve this operation. No request was sent to the connector, and retrying will not help. The `Allow` header lists the methods the connector does serve on the same URL. Status code `405`. *

<details><summary>Less common exceptions (4)</summary>

* [`System.Net.Http.HttpRequestException`](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httprequestexception): Network connectivity error. For more details about the underlying cause, inspect the `ex.InnerException`.

* Inheriting from [`BaseException`](./src/ApideckUnifySdk/Models/Errors/BaseException.cs):
  * [`Unauthorized`](./src/ApideckUnifySdk/Models/Errors/Unauthorized.cs): Unauthorized. Status code `401`. Applicable to 6 of 396 methods.*
  * [`ConflictResponse`](./src/ApideckUnifySdk/Models/Errors/ConflictResponse.cs): Conflict — a connection already exists for the target connector. Status code `409`. Applicable to 3 of 396 methods.*
  * [`ResponseValidationError`](./src/ApideckUnifySdk/Models/Errors/ResponseValidationError.cs): Thrown when the response data could not be deserialized into the expected type.
</details>

\* Refer to the [relevant documentation](#available-resources-and-operations) to determine whether an exception applies to a specific operation.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally by passing a server index to the `serverIndex: int` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                         | Description |
| --- | ------------------------------ | ----------- |
| 0   | `https://unify.apideck.com`    | EU          |
| 1   | `https://unify-eu.apideck.com` | EU          |
| 2   | `https://unify-us.apideck.com` | US          |

#### Example

```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;
using System.Collections.Generic;

var sdk = new Apideck(
    serverIndex: 0,
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingTaxRatesAllRequest req = new AccountingTaxRatesAllRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    Filter = new TaxRatesFilter() {
        Assets = true,
        Equity = true,
        Expenses = true,
        Liabilities = true,
        Revenue = true,
    },
    PassThrough = new Dictionary<string, object>() {
        { "search", "San Francisco" },
    },
    Fields = "id,updated_at",
};

AccountingTaxRatesAllResponse? res = await sdk.Accounting.TaxRates.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `serverUrl: string` optional parameter when initializing the SDK client instance. For example:
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;
using System.Collections.Generic;

var sdk = new Apideck(
    serverUrl: "https://unify-us.apideck.com",
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingTaxRatesAllRequest req = new AccountingTaxRatesAllRequest() {
    ServiceId = "salesforce",
    CompanyId = "12345",
    Filter = new TaxRatesFilter() {
        Assets = true,
        Equity = true,
        Expenses = true,
        Liabilities = true,
        Revenue = true,
    },
    PassThrough = new Dictionary<string, object>() {
        { "search", "San Francisco" },
    },
    Fields = "id,updated_at",
};

AccountingTaxRatesAllResponse? res = await sdk.Accounting.TaxRates.ListAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Override Server URL Per-Operation

The server URL can also be overridden on a per-operation basis, provided a server list was specified for the operation. For example:
```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Models.Components;
using ApideckUnifySdk.Models.Requests;
using System;

var sdk = new Apideck(
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);

AccountingAttachmentsUploadRequest req = new AccountingAttachmentsUploadRequest() {
    ReferenceType = AttachmentReferenceType.Invoice,
    ReferenceId = "123456",
    XApideckMetadata = "{\"name\":\"document.pdf\",\"description\":\"Invoice attachment\"}",
    ServiceId = "salesforce",
    RequestBody = System.Text.Encoding.UTF8.GetBytes("0x506D4BD16D"),
};

var res = await sdk.Accounting.Attachments.UploadAsync(
    request: req,
    serverUrl: "https://upload.apideck.com"
);

// handle response
```
<!-- End Server Selection [server] -->

### Use the US region

Apideck Unify is also available in the US region at `https://unify-us.apideck.com`. To send requests to the US region, set `serverUrl` to this URL when you initialize the SDK client:
```csharp
var sdk = new Apideck(
    serverUrl: "https://unify-us.apideck.com",
    consumerId: "test-consumer",
    appId: "dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    apiKey: "<YOUR_BEARER_TOKEN_HERE>"
);
```

File upload operations use a separate server. In the US region, the upload server is `https://upload-us.apideck.com`. To upload files in the US region, set the `serverUrl` argument:
```csharp
var res = await sdk.Accounting.Attachments.UploadAsync(
    request: req,
    serverUrl: "https://upload-us.apideck.com"
);
```

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The C# SDK makes API calls using an `ISpeakeasyHttpClient` that wraps the native
[HttpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient). This
client provides the ability to attach hooks around the request lifecycle that can be used to modify the request or handle
errors and response.

The `ISpeakeasyHttpClient` interface allows you to either use the default `SpeakeasyHttpClient` that comes with the SDK,
or provide your own custom implementation with customized configuration such as custom message handlers, timeouts,
connection pooling, and other HTTP client settings.

The following example shows how to create a custom HTTP client with request modification and error handling:

```csharp
using ApideckUnifySdk;
using ApideckUnifySdk.Utils;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

// Create a custom HTTP client
public class CustomHttpClient : ISpeakeasyHttpClient
{
    private readonly ISpeakeasyHttpClient _defaultClient;

    public CustomHttpClient()
    {
        _defaultClient = new SpeakeasyHttpClient();
    }

    public async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken? cancellationToken = null)
    {
        // Add custom header and timeout
        request.Headers.Add("x-custom-header", "custom value");
        request.Headers.Add("x-request-timeout", "30");
        
        try
        {
            var response = await _defaultClient.SendAsync(request, cancellationToken);
            // Log successful response
            Console.WriteLine($"Request successful: {response.StatusCode}");
            return response;
        }
        catch (Exception error)
        {
            // Log error
            Console.WriteLine($"Request failed: {error.Message}");
            throw;
        }
    }

    public void Dispose()
    {
        _httpClient?.Dispose();
        _defaultClient?.Dispose();
    }
}

// Use the custom HTTP client with the SDK
var customHttpClient = new CustomHttpClient();
var sdk = new Apideck(client: customHttpClient);
```

<details>
<summary>You can also provide a completely custom HTTP client with your own configuration:</summary>

```csharp
using ApideckUnifySdk.Utils;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

// Custom HTTP client with custom configuration
public class AdvancedHttpClient : ISpeakeasyHttpClient
{
    private readonly HttpClient _httpClient;

    public AdvancedHttpClient()
    {
        var handler = new HttpClientHandler()
        {
            MaxConnectionsPerServer = 10,
            // ServerCertificateCustomValidationCallback = customCertValidation, // Custom SSL validation if needed
        };

        _httpClient = new HttpClient(handler)
        {
            Timeout = TimeSpan.FromSeconds(30)
        };
    }

    public async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken? cancellationToken = null)
    {
        return await _httpClient.SendAsync(request, cancellationToken ?? CancellationToken.None);
    }

    public void Dispose()
    {
        _httpClient?.Dispose();
    }
}

var sdk = Apideck.Builder()
    .WithClient(new AdvancedHttpClient())
    .Build();
```
</details>

<details>
<summary>For simple debugging, you can enable request/response logging by implementing a custom client:</summary>

```csharp
public class LoggingHttpClient : ISpeakeasyHttpClient
{
    private readonly ISpeakeasyHttpClient _innerClient;

    public LoggingHttpClient(ISpeakeasyHttpClient innerClient = null)
    {
        _innerClient = innerClient ?? new SpeakeasyHttpClient();
    }

    public async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken? cancellationToken = null)
    {
        // Log request
        Console.WriteLine($"Sending {request.Method} request to {request.RequestUri}");
        
        var response = await _innerClient.SendAsync(request, cancellationToken);
        
        // Log response
        Console.WriteLine($"Received {response.StatusCode} response");
        
        return response;
    }

    public void Dispose() => _innerClient?.Dispose();
}

var sdk = new Apideck(client: new LoggingHttpClient());
```
</details>

The SDK also provides built-in hook support through the `SDKConfiguration.Hooks` system, which automatically handles
`BeforeRequestAsync`, `AfterSuccessAsync`, and `AfterErrorAsync` hooks for advanced request lifecycle management.
<!-- End Custom HTTP Client [http-client] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

There may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release.