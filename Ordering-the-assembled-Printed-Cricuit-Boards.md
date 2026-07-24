# PLT Box - JLCPCB Assembly Ordering Guide

**Step-by-Step Instructions for Ordering Assembled PCBs**

---

## Overview

This guide walks through the complete process of ordering fully assembled PLT Box control boards from JLCPCB, a PCB fabrication and assembly service. By following these steps, you will receive professionally manufactured and assembled boards ready for integration.

**Time Required:** 15-20 minutes

**What You Will Need:**
- JLCPCB account (free registration)
- Project manufacturing files (included in repository)

---

## Official JLCPCB Resources

For additional guidance, refer to these official resources: [How to Place a PCBA Order](https://jlcpcb.com/help/article/how-do-i-place-a-pcba-order) 

---

## Step 1: Create a JLCPCB Account

If you already have an account, skip to Step 2.

1. Navigate to [https://jlcpcb.com](https://jlcpcb.com)
2. Click **Register** in the top-right corner
3. Enter your email address and create a password
4. Verify your email address via the confirmation link
5. Complete your profile with shipping address details

---

## Step 2: Start a New Order

1. Go to [https://jlcpcb.com](https://jlcpcb.com)
2. Click the **Get Instant Quote** or **Order Now** button.

---

## Step 3: Upload Gerber Files

1. On the quote page, locate the **Add gerber file** button
2. Click the button to open the file browser
3. Select `Gerbers.zip` from your downloaded files
4. Wait for the upload and processing to complete (10-30 seconds)

---

## Step 4: Configure PCB Specifications

PCB fabrication settings can be kept as default for ordering the PLT Box PCBs.
Note: PCB quantity has a minimum of 5.

![PCB specifications](https://placehold.co/600x400?text=PCB+Specs "PCB specifications for ordering PLT Box PCBs.")

**Figure 1.** PCB specifications for ordering PLT Box PCBs.

---

## Step 5: Enable SMT Assembly

This is the critical step for ordering assembled boards.

1. Scroll down to find the **PCB Assembly** section
2. Toggle the switch to **Enable** SMT Assembly
3. The page will expand to show assembly options



### Assembly Settings

PCB assembly settings can be kept as default for ordering the PLT Box PCBs.
Note: PCB assembly quantity has a minimum of 2.


![SMT Assembly options](https://placehold.co/600x400?text=Assembly+Options "SMT Assembly options.")

**Figure 2.** JLCPCB SMT Assembly options panel showing assembly type selection, side selection, and quantity settings.

---

## Step 6: Upload BOM and Pick & Place Files

After enabling assembly, click on the **Next** button. You will see top and bottom view of the PCB. After clicking on the **Next** button again, you can upload fields for BOM and placement data.


### Upload BOM File

1. Click **Add BOM File**
2. Select `BOM.csv` from your downloaded files
3. Wait for processing

### Upload Pick & Place File

1. Click **Add CPL File** (Component Placement List)
2. Select `PickAndPlace.csv` from your downloaded files
3. Wait for processing

![BOM and CPL files uploaded](https://placehold.co/600x400?text=Files+uploaded "BOM and CPL files uploaded.")

**Figure 3.**: JLCPCB interface after BOM and CPL files have been successfully uploaded.*

Note: 

![Encoder error](https://placehold.co/600x400?text=Encoder+error "Encoder error.")

**Figure 4.** Error related to the ROT_ENC. Click on *Continue*.

---

## Step 7: BOM Matching and Component Confirmation

JLCPCB will attempt to match your BOM entries to their parts inventory (LCSC).

### Review the Parts List

1. Click **Next** or scroll to the parts matching section
2. Review each component row

![Parts confirmation](https://placehold.co/600x400?text=Parts+confirmation "Parts confirmation.")

**Figure 5.** JLCPCB parts confirmation screen showing matched components, stock status, and pricing information.

### Understanding the Status Indicators

| Status | Meaning | Action Required |
|--------|---------|-----------------|
| Confirmed | Part matched and in stock | None |
| Inventory Shortage | Part available but low stock | Consider ordering soon |
| No Part Selected | No LCSC number provided | Manual selection required |
| Part Not Found | LCSC number invalid | Verify or select alternative |
| Extended Part | Part requires manual handling | Adds $3/part type setup fee |

### Handling Unmatched Parts

For any parts showing errors:

1. Click the part row to expand options
2. Use the **Search** function to find alternatives

![Parts selection](https://placehold.co/600x400?text=Parts+selection"Parts selection.")

**Figure 6.** Search Parts page showing a matching part. Click on **Select**.

Notes:
- The *microUSBFemale* components requires a special component fee. Tick **Select** to acknowledge.
- It is recommended to pre-order the UV leds in advance as they are rarely in stock. The components will then be sourced from **My Parts** when ordering the PCB.

![Parts pre-order](https://placehold.co/600x400?text=Parts+pre-order"Parts pre-order.")

**Figure 6.** [UV led orderign page](https://jlcpcb.com/partdetail/8503455-NTD3528U1/C7464740). Click on **Pre-order**.*


![Pre-ordered parts selection](https://placehold.co/600x400?text=Pre-ordered+arts+selection "Pre-ordered parts selection.")

**Figure 7.** Bill of Material page showing the UV leds sources from **My Parts**.*


---

## Step 8: Review Component Placement

After BOM confirmation, JLCPCB displays a visual placement preview.

### Placement Preview

1. Click **Next** to proceed to placement review
2. Examine the board rendering showing component positions
3. Verify components appear in correct locations and orientations

![Placement preview](https://placehold.co/600x400?text=Placement+preview "Placement preview.")

**Figure 8.** JLCPCB placement preview showing component positions and orientations on the PCB. Use this view to verify correct placement before production.

---

## Step 9: Review Order Summary and Assembly Preview

Before checkout, review the complete order summary.

![Order Summary](https://placehold.co/600x400?text=Order+ummary "Order Summary.")

**Figure 9.** Order Summary.*

### Cost Breakdown

The summary shows:
- PCB fabrication cost
- SMT assembly fee
- Component costs (from LCSC inventory)
- Setup fees (if Extended Parts used)

### Product description

Select the product description as follows:
Research\Education > Development Board

---

## Step 10: Checkout and Payment

### Save to Cart

1. Click **Save to Cart** to add the order
2. You can start this guide again for adding the other PCB.

### Review Cart

1. Click the **Cart** icon in the top navigation.
2. Tick all the PCBs to be orders.
3. Verify all items and quantities are correct.

### Checkout Process

1. Click **Secure Checkout**
2. Confirm or enter shipping address
3. Select shipping method
4. Select payment method (PayPal, Credit Card, etc.)
5. Review final total
6. Click **Pay** to complete the order

---

## Step 11: Order Confirmation and Tracking

After payment:

1. You will receive an email confirmation
2. Order appears in **My Orders** section of your account
3. Status updates as production progresses:

| Status | Meaning |
|--------|---------|
| Pending | Awaiting review |
| In Production | PCBs being fabricated |
| In Assembly | Components being placed |
| Shipped | On the way to you |
| Delivered | Complete |

### Production Review

If you selected "Confirm Production File", JLCPCB may email you to approve the Gerber rendering before production. Check your email and approve within 24 hours to avoid delays.

---

## Document Information

| | |
|---|---|
| System | PLT Box Control System |
| Guide Version | 1.2 |
| Document Date | July 2026 |
| Team | CLEM-KIT |

---


<div align="center">

**Francis Crick Institute**

*Discoveries to change lives*

</div>