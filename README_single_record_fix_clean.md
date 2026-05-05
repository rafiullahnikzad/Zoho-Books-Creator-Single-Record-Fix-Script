# 🛠️ Zoho Books → Creator — Single Record Fix Script

**Script Type:** Zoho Creator — Standalone Deluge Function (Manual Fix / One-Shot Patch)  
**Portal:** `your-portal`  
**App:** `your-app`  
**Form:** `Your_Form_Name`  
**Organization ID:** `YOUR_ORG_ID`  
**Author:** Rafiullah Nikzad — Senior Zoho Developer  
**Last Updated:** May 2026

---

## 📋 Overview

This script performs a targeted, single-record sync for a specific Creator project record by pulling live data from Zoho Books. It was built to manually fix a record where the automated bulk sync missed or incorrectly populated key fields.

It reads the Sales Order from Books, extracts custom fields (`cf_engine`, `cf_location`), resolves the linked Invoice's status, converts the date format, and writes all values back to the corresponding Creator record in one update call.

**Target Creator Record ID:** `YOUR_CREATOR_RECORD_ID`  
**Target SO Number:** `YOUR_SO_NUMBER`

---

## 🎯 What It Fixes

| Creator Field | Source |
|---------------|--------|
| `Invoiced_date` | SO `date` field → converted to `dd-MMM-yyyy` |
| `Total_Invoice_amount` | SO `total` field |
| `Engine` | SO custom field `cf_engine` (`value_formatted`) |
| `Location` | SO custom field `cf_location` (`value_formatted`) |
| `Invoice_Status` | Linked Invoice `status` → mapped to Creator dropdown value |

---

## 🔄 Script Flow

```
START
  │
  ├─► 1. Search SO by number (GET /salesorders?salesorder_number=YOUR_SO_NUMBER)
  │         └── Extract: salesorder_id, date, total
  │
  ├─► 2. Fetch full SO detail by ID (GET /salesorders/{soId})
  │         └── Extract: custom_fields array, invoices array
  │
  ├─► 3. Parse custom fields
  │         ├── cf_engine   → engineVal
  │         └── cf_location → locationVal
  │
  ├─► 4. Resolve Invoice Status
  │         ├── [invoices array has entries]
  │         │     └── Read status from first linked invoice
  │         │           └── Map Books status → Creator dropdown label
  │         └── [no invoices] → invStatus stays empty, log warning
  │
  ├─► 5. Convert date format
  │         └── yyyy-MM-dd  →  dd-MMM-yyyy
  │
  ├─► 6. Build updateMap (only non-empty values included)
  │
  └─► 7. Update Creator record via zoho.creator.updateRecord
              ├── [code 3000] → ✅ Log success with all field values
              └── [other]     → ❌ Log full error response
END
```

---

## 📡 API Calls Made

| Step | Method | Endpoint |
|------|--------|----------|
| Search SO by number | `GET` | `/books/v3/salesorders?organization_id=YOUR_ORG_ID&salesorder_number=YOUR_SO_NUMBER` |
| Fetch SO full detail | `GET` | `/books/v3/salesorders/{salesorder_id}?organization_id=YOUR_ORG_ID` |
| Update Creator record | `PUT` | `zoho.creator.updateRecord(...)` |

**Books Connection:** `zoho_books_connection`  
**Creator Connection:** `zoho_oauth_connection`

---

## 🗂️ Invoice Status Mapping

Books returns lowercase status strings. This script maps them to title-case values matching the Creator `Invoice_Status` dropdown:

| Books API Value | Creator Dropdown Value |
|-----------------|------------------------|
| `draft` | `Draft` |
| `sent` | `Sent` |
| `paid` | `Paid` |
| `overdue` | `Overdue` |
| `void` | `Void` |
| *(any other value)* | Used as-is (passthrough) |

> ⚠️ **Important:** If your Creator `Invoice_Status` dropdown uses different labels, update the mapping block in the script accordingly.

---

## 📅 Date Conversion

The Books API returns dates in `yyyy-MM-dd` format. Creator stores dates as `dd-MMM-yyyy`. The conversion is handled via:

```javascript
invoicedDate = soDate.toDate("yyyy-MM-dd").toString("dd-MMM-yyyy");
```

If `soDate` is empty or `"null"`, `invoicedDate` is left blank and excluded from the update map — preventing accidental overwrites with empty values.

---

## 🛡️ Safe Update Logic

The `updateMap` is built conditionally — fields are only added if the resolved value is non-empty:

```javascript
if(invoicedDate != "")  { updateMap.put("Invoiced_date", invoicedDate); }
if(engineVal   != "")   { updateMap.put("Engine", engineVal); }
if(locationVal != "")   { updateMap.put("Location", locationVal); }
if(invStatus   != "")   { updateMap.put("Invoice_Status", invStatus); }
// Total always included (defaults to 0 if null)
updateMap.put("Total_Invoice_amount", soTotal);
```

This prevents null or empty strings from overwriting existing valid data in the Creator record.

---

## ⚙️ Configuration

Update these values before running:

```javascript
organizationId  = "YOUR_ORG_ID";          // ← Zoho Books Org ID
creatorRecordId = YOUR_CREATOR_RECORD_ID; // ← Creator record ID to update
```

And update the SO number in the first API call URL:

```
&salesorder_number=YOUR_SO_NUMBER   ← Change to your target SO number
```

---

## 🔐 Prerequisites

| Requirement | Details |
|-------------|---------|
| Books OAuth Connection | `zoho_books_connection` with `ZohoBooks.salesorders.READ` scope |
| Creator OAuth Connection | `zoho_oauth_connection` with write access to your Creator app |
| Creator Record | The target form record must already exist; this script updates, not creates |
| Field Names | `Invoiced_date`, `Total_Invoice_amount`, `Engine`, `Location`, `Invoice_Status` must match exactly as defined in your Creator form |

---

## 🧪 How to Run

1. Open **Zoho Creator** → **Settings → Functions**
2. Create or open a standalone function and paste the script
3. Replace all placeholders: `YOUR_ORG_ID`, `YOUR_CREATOR_RECORD_ID`, `YOUR_SO_NUMBER`
4. Click **Test** to execute
5. Check the **Execution Log** for output:
   - `✅ SUCCESS!` — all fields updated correctly
   - `❌ FAILED:` — the full error response is printed

### Expected Success Output
```
Invoices linked to SO: [{"invoice_id":"...","status":"paid",...}]
Invoice ID     : 43647850000XXXXXXX
Invoice status : paid
Invoiced_date  : 15-Jan-2025
Total          : $12500.0
Engine         : ENG-042
Location       : Site A
Invoice_Status : Paid
✅ SUCCESS!
   Invoiced_date        : 15-Jan-2025
   Total_Invoice_amount : $12500.0
   Engine               : ENG-042
   Location             : Site A
   Invoice_Status       : Paid
```

---

## 🐞 Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `⚠️ No invoices linked to this SO` | Invoice exists in Books UI but not returned by SO API | Run the SO Debug Script first to investigate |
| `Invoice_Status` not updating | Dropdown label mismatch | Verify Creator dropdown choices match the mapped values |
| `❌ FAILED` with code `2004` | Field name mismatch in `updateMap` | Verify exact API names of Creator fields |
| `❌ FAILED` with code `1004` | Record ID not found | Confirm `creatorRecordId` matches the record in your form |
| Date not updating | `soDate` is empty or `"null"` from Books | Check SO has a valid date in Books |

---

## 🔗 Relationship to Other Scripts

| Script | Scope | When to Use |
|--------|-------|-------------|
| **This script** | 1 specific record | Manual / on-demand emergency fix |
| `bulk_update_invoice_fields` | All records, paginated | Full bulk backfill |
| `debug_so_invoice` | Read-only diagnosis | When a record isn't updating correctly |
| `books_to_creator_invoice_sync` | Ongoing new records | Webhook/workflow trigger |

---

## 📄 Full Script

```javascript
// ============================================================
// SINGLE RECORD FIX — Get Invoice Status FROM INVOICE
// Replace: YOUR_ORG_ID, YOUR_CREATOR_RECORD_ID, YOUR_SO_NUMBER
// Replace: your-portal, your-app, Your_Form_Name
// ============================================================
organizationId = "YOUR_ORG_ID";
creatorRecordId = YOUR_CREATOR_RECORD_ID;

// ── Fetch SO from Books ───────────────────────────────────────
soSearchResp = invokeurl
[
    url :"https://www.zohoapis.com/books/v3/salesorders?organization_id=" + organizationId + "&salesorder_number=YOUR_SO_NUMBER"
    type :GET
    connection:"zoho_books_connection"
];
soSummary = soSearchResp.get("salesorders").get(0);
soId      = soSummary.get("salesorder_id") + "";
soDate    = ifnull(soSummary.get("date"),"") + "";
soTotal   = ifnull(soSummary.get("total"),0);

// ── Fetch full SO detail ──────────────────────────────────────
soDetailResp = invokeurl
[
    url :"https://www.zohoapis.com/books/v3/salesorders/" + soId + "?organization_id=" + organizationId
    type :GET
    connection:"zoho_books_connection"
];
soFull      = soDetailResp.get("salesorder");
engineVal   = "";
locationVal = "";
invStatus   = "";

// ── Get Engine & Location from SO custom fields ───────────────
soCfList = soFull.get("custom_fields");
if(soCfList != null)
{
    for each cf in soCfList
    {
        apiName = ifnull(cf.get("api_name"),"") + "";
        if(apiName == "cf_engine")
        {
            engineVal = ifnull(cf.get("value_formatted"),"") + "";
        }
        else if(apiName == "cf_location")
        {
            locationVal = ifnull(cf.get("value_formatted"),"") + "";
        }
    }
}

// ── Get Invoice Status FROM LINKED INVOICE ────────────────────
invoicesArr = soFull.get("invoices");
info "Invoices linked to SO: " + invoicesArr;

if(invoicesArr != null && invoicesArr.size() > 0)
{
    firstInv     = invoicesArr.get(0);
    invId        = firstInv.get("invoice_id") + "";
    invStatusRaw = ifnull(firstInv.get("status"),"") + "";
    info "Invoice ID     : " + invId;
    info "Invoice status : " + invStatusRaw;

    // ── Map Books invoice status → Creator dropdown ───────────
    if(invStatusRaw == "draft")        { invStatus = "Draft"; }
    else if(invStatusRaw == "sent")    { invStatus = "Sent"; }
    else if(invStatusRaw == "paid")    { invStatus = "Paid"; }
    else if(invStatusRaw == "overdue") { invStatus = "Overdue"; }
    else if(invStatusRaw == "void")    { invStatus = "Void"; }
    else if(invStatusRaw != "")        { invStatus = invStatusRaw; }
}
else
{
    info "⚠️ No invoices linked to this SO";
}

// ── Convert date ──────────────────────────────────────────────
invoicedDate = "";
if(soDate != "" && soDate != "null")
{
    invoicedDate = soDate.toDate("yyyy-MM-dd").toString("dd-MMM-yyyy");
}

info "Invoiced_date  : " + invoicedDate;
info "Total          : $" + soTotal;
info "Engine         : " + engineVal;
info "Location       : " + locationVal;
info "Invoice_Status : " + invStatus;

// ── Update Creator ────────────────────────────────────────────
updateMap = Map();
if(invoicedDate != "")  { updateMap.put("Invoiced_date",invoicedDate); }
updateMap.put("Total_Invoice_amount",soTotal);
if(engineVal != "")     { updateMap.put("Engine",engineVal); }
if(locationVal != "")   { updateMap.put("Location",locationVal); }
if(invStatus != "")     { updateMap.put("Invoice_Status",invStatus); }

updateResp = zoho.creator.updateRecord("your-portal","your-app","Your_Form_Name",creatorRecordId,updateMap,Map(),"zoho_oauth_connection");
if(updateResp.get("code") == 3000)
{
    info "✅ SUCCESS!";
    info "   Invoiced_date        : " + invoicedDate;
    info "   Total_Invoice_amount : $" + soTotal;
    info "   Engine               : " + engineVal;
    info "   Location             : " + locationVal;
    info "   Invoice_Status       : " + invStatus;
}
else
{
    info "❌ FAILED: " + updateResp;
}
```

---

## 👤 Author

**Rafiullah Nikzad**  
Senior Zoho Developer | Zoho Authorized Partner  
🌐 [rafiullahnikzad.netlify.app](https://rafiullahnikzad.netlify.app)  
💻 [github.com/rafiullahnikzad](https://github.com/rafiullahnikzad)  
🔗 LinkedIn: Zoho Afghanistan Community
