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

For additional guidance, refer to these official resources:

| Resource | Description |
|----------|-------------|
| [How to Place a PCBA Order](https://jlcpcb.com/help/article/how-do-i-place-a-pcba-order) | Official JLCPCB ordering tutorial |
| [PCB Assembly FAQs](https://jlcpcb.com/help/article/pcb-assembly-faqs) | Common questions and answers |
| [Component Orientation Fix Guide](https://github.com/JLCPCB/JLCPCB-SMT-Assembly-Components-orientation-fix) | Troubleshooting rotation issues |

---

## Manufacturing Files

Download these files from the repository before starting:

| File | Purpose | Repository Location |
|------|---------|---------------------|
| [Gerbers.zip](../../blob/main/documentation/UV%20CryoCooler/Electronics/Manufacturing%20Files/Gerbers.zip) | PCB fabrication data | `Manufacturing Files/Gerbers.zip` |
| [BOM.csv](../../blob/main/documentation/UV%20CryoCooler/Electronics/Manufacturing%20Files/BOM.csv) | Component list with LCSC part numbers | `Manufacturing Files/BOM.csv` |
| [PickAndPlace.csv](../../blob/main/documentation/UV%20CryoCooler/Electronics/Manufacturing%20Files/PickAndPlace.csv) | Component placement coordinates | `Manufacturing Files/PickAndPlace.csv` |

> **Tip:** Download all three files to the same folder on your computer for easy access during the ordering process.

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
2. Click the **Order now** button, or
3. Click **Instant Quote** in the navigation menu

---

## Step 3: Upload Gerber Files

1. On the quote page, locate the **Add gerber file** button
2. Click the button to open the file browser
3. Select `Gerbers.zip` from your downloaded files
4. Wait for the upload and processing to complete (10-30 seconds)

Once uploaded, JLCPCB will automatically detect:
- Board dimensions
- Number of layers
- Drill hole count

> **Verification:** Confirm the detected board dimensions match approximately 100mm x 80mm (or your expected dimensions). If significantly different, the wrong file may have been uploaded.

---

## Step 4: Configure PCB Specifications

Review and adjust the PCB fabrication settings. For the PLT Box, use these recommended settings:

### Basic Settings

| Parameter | Recommended Value | Notes |
|-----------|-------------------|-------|
| Base Material | FR-4 | Standard fibreglass laminate |
| Layers | 2 | Auto-detected from Gerber |
| Dimensions | Auto-detected | Verify matches expected size |
| PCB Qty | 5 (minimum) | Adjust based on your needs |
| Product Type | Industrial/Consumer | Select as appropriate |

### Board Specifications

| Parameter | Recommended Value | Notes |
|-----------|-------------------|-------|
| PCB Thickness | 1.6 mm | Standard thickness |
| PCB Color | Green | Fastest production; other colours available |
| Silkscreen | White | Standard for green boards |
| Surface Finish | HASL (with lead) | Cost-effective; LeadFree HASL or ENIG for RoHS |
| Outer Copper Weight | 1 oz | Standard for most designs |
| Via Covering | Tented | Protects vias with solder mask |

### Advanced Options (Optional)

| Parameter | Recommended Value | Notes |
|-----------|-------------------|-------|
| Confirm Production File | Yes | Recommended for first order |
| Remove Order Number | Specify a location | Or select "Yes" for clean board |
| Flying Probe Test | Fully Test | Default, ensures connectivity |

---

## Step 5: Enable SMT Assembly

This is the critical step for ordering assembled boards.

1. Scroll down to find the **PCB Assembly** section
2. Toggle the switch to **Enable** SMT Assembly
3. The page will expand to show assembly options

![JLCPCB SMT Assembly Options - Toggle switch and assembly configuration settings](https://raw.githubusercontent.com/JLCPCB/JLCPCB-SMT-Assembly-Components-orientation-fix/main/rootImages/SMT%20Assembly%20JLCPCB%20steps.png)

*Image: JLCPCB SMT Assembly options panel showing assembly type selection, side selection, and quantity settings.*

### Assembly Settings

| Parameter | Recommended Value | Notes |
|-----------|-------------------|-------|
| PCBA Type | Economic | Standard assembly service |
| Assembly Side | Top Side | PLT Box has components on top only |
| PCBA Qty | Match PCB Qty | Number of boards to assemble |
| Tooling Holes | Added by Customer | Or "Added by JLCPCB" if not in design |
| Confirm Parts Placement | Yes | Review before production |

> **Important:** If your design has components on both sides, select "Both Sides" but note this increases cost and lead time.

---

## Step 6: Upload BOM and Pick & Place Files

After enabling assembly, you will see upload fields for BOM and placement data.

![JLCPCB File Upload Interface - BOM and CPL upload buttons](https://raw.githubusercontent.com/JLCPCB/JLCPCB-SMT-Assembly-Components-orientation-fix/main/rootImages/SMT%20Assembly%20JLCPCB%20files.png)

*Image: JLCPCB interface showing the Add BOM File and Add CPL File buttons.*

### Upload BOM File

1. Click **Add BOM File**
2. Select `BOM.csv` from your downloaded files
3. Wait for processing

### Upload Pick & Place File

1. Click **Add CPL File** (Component Placement List)
2. Select `PickAndPlace.csv` from your downloaded files
3. Wait for processing

![JLCPCB BOM and CPL Upload Complete - Files successfully uploaded](https://raw.githubusercontent.com/JLCPCB/JLCPCB-SMT-Assembly-Components-orientation-fix/main/rootImages/SMT%20Assembly%20JLCPCB%20files1.png)

*Image: JLCPCB interface after BOM and CPL files have been successfully uploaded.*

> **File Format Note:** JLCPCB accepts CSV files exported from EasyEDA/LCEDA. If you encounter format errors, check that the column headers match JLCPCB's expected format:
> - BOM: `Comment`, `Designator`, `Footprint`, `LCSC Part #`
> - CPL: `Designator`, `Mid X`, `Mid Y`, `Layer`, `Rotation`

---

## Step 7: BOM Matching and Component Confirmation

JLCPCB will attempt to match your BOM entries to their parts inventory (LCSC).

### Review the Parts List

1. Click **Next** or scroll to the parts matching section
2. Review each component row

![JLCPCB Parts Confirmation - Component matching and verification interface](https://raw.githubusercontent.com/JLCPCB/JLCPCB-SMT-Assembly-Components-orientation-fix/main/rootImages/SMT%20Assembly%20JLCPCB%20parts%20confirmation.png)

*Image: JLCPCB parts confirmation screen showing matched components, stock status, and pricing information.*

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
3. Or enter a valid LCSC part number directly

### Basic vs Extended Parts

| Part Type | Description | Cost Impact |
|-----------|-------------|-------------|
| Basic Parts | Common components pre-loaded on JLCPCB machines | No additional fee |
| Extended Parts | Less common parts requiring manual setup | +$3 per extended part type |

> **Cost Tip:** The PLT Box BOM uses mostly Basic Parts where possible. If costs are a concern, check if Extended Parts have Basic Part alternatives with similar specifications.

---

## Step 8: Review Component Placement

After BOM confirmation, JLCPCB displays a visual placement preview.

### Placement Preview

1. Click **Next** to proceed to placement review
2. Examine the board rendering showing component positions
3. Verify components appear in correct locations and orientations

![JLCPCB Component Placement and Orientation Review - Visual placement verification](https://raw.githubusercontent.com/JLCPCB/JLCPCB-SMT-Assembly-Components-orientation-fix/main/rootImages/SMT%20Assembly%20JLCPCB%20orientation%20and%20position.png)

*Image: JLCPCB placement preview showing component positions and orientations on the PCB. Use this view to verify correct placement before production.*

### Check for Issues

Look for:
- **Rotated components** - ICs, connectors, or polarised parts facing wrong direction
- **Offset components** - Parts not centred on their pads
- **Missing components** - Parts that should appear but do not

### Correcting Rotation Issues

If a component appears rotated incorrectly:

1. Click on the component in the preview
2. Adjust the rotation value (0, 90, 180, 270 degrees)
3. Or edit the CPL file and re-upload

> **Common Issue:** EasyEDA and JLCPCB sometimes have different rotation conventions. ICs and connectors are most commonly affected. Always verify IC pin 1 orientation. For detailed guidance on fixing rotation issues, see the [JLCPCB Component Orientation Fix Guide](https://github.com/JLCPCB/JLCPCB-SMT-Assembly-Components-orientation-fix).

---

## Step 9: Review Order Summary and Assembly Preview

Before checkout, review the complete order summary and final assembly preview.

### Final Assembly Preview

![JLCPCB Final Assembly Preview - Completed board rendering](https://raw.githubusercontent.com/JLCPCB/JLCPCB-SMT-Assembly-Components-orientation-fix/main/rootImages/SMT%20Assembly%20results.png)

*Image: JLCPCB final assembly preview showing how the completed board will appear with all components placed.*

### Cost Breakdown

The summary shows:
- PCB fabrication cost
- SMT assembly fee
- Component costs (from LCSC inventory)
- Setup fees (if Extended Parts used)

### PLT Box Typical Costs (Approximate)

| Item | Typical Cost (5 boards) |
|------|-------------------------|
| PCB Fabrication | $2-8 |
| SMT Assembly | $8-15 |
| Components | $30-60 |
| Extended Parts Setup | $0-15 |
| **Subtotal** | **$40-100** |
| Shipping | Varies by method |

> **Note:** Costs vary based on current component pricing, quantity, and selected options. The above are estimates only.

---

## Step 10: Checkout and Payment

### Save to Cart

1. Click **Save to Cart** to add the order
2. You can continue adding other projects or proceed to checkout

### Review Cart

1. Click the **Cart** icon in the top navigation
2. Verify all items and quantities are correct

### Checkout Process

1. Click **Checkout** or **Secure Checkout**
2. Confirm or enter shipping address
3. Select shipping method:

| Shipping Method | Typical Time | Cost |
|-----------------|--------------|------|
| Global Standard Direct Line | 7-15 days | $5-15 |
| DHL Express | 3-7 days | $20-40 |
| FedEx | 3-7 days | $25-45 |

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

## Troubleshooting Common Issues

### Gerber Upload Errors

| Error | Solution |
|-------|----------|
| "Invalid Gerber file" | Ensure you uploaded the ZIP file, not individual Gerber files |
| "No board outline found" | Check that the Gerber export included the board edge layer |
| "Drill file missing" | Re-export Gerbers ensuring Excellon drill files are included |

### BOM Matching Problems

| Issue | Solution |
|-------|----------|
| Many "Part Not Found" errors | Verify LCSC part numbers are correct in source BOM |
| "Inventory Shortage" | Order soon, or find alternative parts |
| Extended Part fees too high | Search for Basic Part alternatives with similar specs |

### Placement Issues

| Issue | Solution |
|-------|----------|
| All components rotated 90 degrees | Coordinate system mismatch; adjust CPL file rotation column |
| Components offset from pads | Verify EasyEDA export used correct origin point |
| Missing components in preview | Check that component is in both BOM and CPL files |

For detailed guidance on fixing component orientation issues, see the official [JLCPCB Component Orientation Fix Guide](https://github.com/JLCPCB/JLCPCB-SMT-Assembly-Components-orientation-fix) on GitHub.

---

## After Receiving Your Boards

### Inspection Checklist

When your assembled boards arrive:

- [ ] Verify all components are present
- [ ] Check solder joint quality (no bridging, cold joints)
- [ ] Verify IC orientations (pin 1 markers)
- [ ] Inspect connector alignments
- [ ] Look for any physical damage from shipping

### First Power-Up

Before applying power:

1. Visual inspection complete
2. Check for solder bridges with multimeter (continuity mode)
3. Verify no shorts between power rails and ground
4. Connect to bench power supply with current limit set
5. Monitor current draw on first power-up

---

## Document Information

| | |
|---|---|
| System | PLT Box Control System |
| Guide Version | 1.1 |
| Document Date | January 2025 |
| Team | Viral Pathogens CLEM-KIT |

---

## Related Documentation

- [[PLT Box Features and Specifications]] - System overview and specifications
- [Manufacturing Files](../../tree/main/documentation/UV%20CryoCooler/Electronics/Manufacturing%20Files) - Download Gerber, BOM, and CPL files
- [Firmware Source](../../blob/main/documentation/UV%20CryoCooler/Electronics/Firmware/UV_Cryo_V5_20.ino) - ESP32 firmware for programming

### External Resources

- [JLCPCB - How to Place a PCBA Order](https://jlcpcb.com/help/article/how-do-i-place-a-pcba-order)
- [JLCPCB - PCB Assembly FAQs](https://jlcpcb.com/help/article/pcb-assembly-faqs)
- [JLCPCB Component Orientation Fix Guide (GitHub)](https://github.com/JLCPCB/JLCPCB-SMT-Assembly-Components-orientation-fix)

---

<div align="center">

**Francis Crick Institute**

*Research. Discovery. Innovation.*

</div>
