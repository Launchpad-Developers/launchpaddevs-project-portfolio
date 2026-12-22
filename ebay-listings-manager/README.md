# eBay Listing Manager

## 🔹 Project Overview

I built **eBay Listing Manager** to take inventory from a spreadsheet to a published fixed-price eBay listing. It brings inventory review, pricing, listing preparation, and publication into one workflow. Configurable product profiles let sellers reuse category, shipping, and listing defaults across different kinds of inventory.

The project began as a Windows desktop application in WPF. I later moved the business logic into a shared .NET library and added a locally hosted Blazor interface. Blazor is the primary interface for new development, and the WPF client remains operational.

## 🧑‍💼 My Role

- Designed and implemented the inventory model, spreadsheet import wizard, pricing engine, and listing editor.
- Built the eBay integration for account authorization, listing preparation, publication, and synchronization.
- Moved the business rules into a shared library so both interfaces use the same pricing, validation, and publication logic.

## 🧭 Engineering Decisions

- **Make repeat imports predictable.** Saved mappings follow column headers when a spreadsheet’s columns move. Updates match by SKU and apply only the selected fields. Blank cells preserve stored values by default, and imports protect photographs and remote listing IDs. Each confirmed import commits in one SQLite transaction. EF Core migrations evolve the local schema, and a unique SKU index and optimistic concurrency checks protect inventory edits.
- **Keep buyer-facing content explicit.** Profiles supply category and condition defaults, templates, and item-specific defaults. eBay taxonomy and condition metadata guide category-specific inputs. Listing payloads exclude private seller notes and unmapped spreadsheet values. Templates can omit empty optional lines, and validation identifies missing required details.
- **Separate sale economics from listing fees.** Cash profit uses the acquisition cost. Target-return pricing uses the higher of acquisition cost and known market value as the amount to recover before earning the target return. Missing inputs leave the estimate unavailable. Listing-time fee estimates, projected sale fees, and confirmed billing activity are tracked separately.
- **Keep listing states distinct.** The app tracks local drafts, unpublished offers, and live listings. It reconciles existing offers after a failed operation and verifies pending changes before publishing. Read-only synchronization flags conflicting fields for review and preserves local values when eBay omits a field.

## 🚀 How It Works

1. **Import and review inventory.** Open a CSV or Excel workbook, choose a product profile, and map the columns. The preview shows what will be added or updated and flags duplicate SKUs. Confirm the preview to save the inventory locally.
2. **Prepare the listing.** Review condition, included contents, category, and item specifics. Preview the public title and description, and record anything that needs verification in private notes. Order photos in the gallery and use hosted HTTPS references or upload local photos to eBay Picture Services.
3. **Set prices and offer thresholds.** Compare estimated proceeds, profit, and return for Buy It Now, minimum offer, and auto-accept. The estimates account for acquisition cost, buyer-paid shipping, estimated postage and packaging, and selling fees. Sellers can use a suggested price or enter their own.
4. **Create an unpublished offer.** Connect through eBay OAuth. The app validates the listing, including business policies and package measurements, then saves the SKU’s inventory record to eBay and creates or updates a fixed-price offer. WPF exposes offer preparation as a separate command. Blazor includes it in the publish workflow.
5. **Review fees, publish, and sync.** Publication requires an enabled setting and explicit confirmation. With fee protection on, the app checks each unpublished offer for listing fees. If a fee is expected or the estimate is unavailable, the seller can publish only offers with zero estimated fees, authorize the full batch, or cancel. Excluded offers stay unpublished. **Sync eBay** refreshes status and reconciles content locally without sending listing updates to eBay.
6. **Monitor activity and configure defaults.** The Dashboard summarizes inventory, sales, and listing allowance estimates. **Profiles & Policies** manages product and shipping defaults and the eBay policies used by listings. **Settings** manages the eBay connection, synchronization, publishing, and fee protection.

## ✅ Verification

The December 18, 2026 RC4 implementation report records **863 application and shared-logic tests and 222 Blazor tests passing**. Coverage includes reordered spreadsheet columns, duplicate SKUs, listing payloads, retries after partial failures, fee-review decisions, and migration of an existing SQLite database.

## 🧰 Tech Stack

- **Application** — C#, .NET 10, WPF, and locally hosted ASP.NET Core Blazor
- **Data and files** — EF Core, SQLite, ClosedXML, CsvHelper, and ImageSharp
- **eBay integration** — OAuth 2.0 with Windows DPAPI-backed token storage, Inventory, Account, Taxonomy, Metadata, and Media APIs, plus read-only Trading, Fulfillment, and optional Finances integration
- **Verification** — xUnit, bUnit, and Playwright browser checks

## 📷 Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <a href="./screenshots/business-overview.png"><img src="./screenshots/business-overview.png" alt="Business overview with inventory status, financial metrics, and attention alerts" width="280"/></a><br/>
      <strong>Dashboard</strong>
    </td>
    <td align="center" width="33%">
      <a href="./screenshots/inventory-listing-editor.png"><img src="./screenshots/inventory-listing-editor.png" alt="Inventory grid with the listing editor open" width="280"/></a><br/>
      <strong>Inventory</strong>
    </td>
    <td align="center" width="33%">
      <a href="./screenshots/import-wizard-review.png"><img src="./screenshots/import-wizard-review.png" alt="Spreadsheet import preview with validation results and row-level outcomes" width="280"/></a><br/>
      <strong>Import Review</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="./screenshots/estimated-fee-assumptions.png"><img src="./screenshots/estimated-fee-assumptions.png" alt="Editable fee assumptions in Profiles and Policies" width="280"/></a><br/>
      <strong>Estimated Fees</strong>
    </td>
    <td align="center" width="33%">
      <a href="./screenshots/product-profile-defaults.png"><img src="./screenshots/product-profile-defaults.png" alt="Product defaults, listing templates, and generated description preview" width="280"/></a><br/>
      <strong>Product Profiles</strong>
    </td>
    <td align="center" width="33%">
      <a href="./screenshots/in-app-documentation.png"><img src="./screenshots/in-app-documentation.png" alt="Searchable local documentation and listing workflow guidance" width="280"/></a><br/>
      <strong>In-App Help</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="./screenshots/ebay-connection-settings.png"><img src="./screenshots/ebay-connection-settings.png" alt="Connection status and environment and publishing settings" width="280"/></a><br/>
      <strong>Settings</strong>
    </td>
    <td align="center" width="33%">
      <a href="./screenshots/activity-log.png"><img src="./screenshots/activity-log.png" alt="Activity log with validation results and unpublished offer events" width="280"/></a><br/>
      <strong>Activity</strong>
    </td>
    <td width="33%"></td>
  </tr>
</table>

> Select a screenshot to open it at full resolution, or see the [screenshots folder](./screenshots/).

## 🔐 Notes

The packaged Blazor release candidate exercised fee review and publication against a mocked eBay endpoint with an isolated database.