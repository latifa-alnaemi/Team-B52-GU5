# PearlMart test evidence

Route A covers UC04 Add Goods and UC13 Process Sale. The six assessed cases use normal and invalid input classes, boundary values, and sale state transitions. Six supplementary checks cover transaction rollback, invalid pricing rules, the sale discount, substituting a Strategy, service-level lookup performance, and the desktop workflow.

All 12 automated checks passed on 27 November 2026. The run used Windows 10, OpenJDK 17.0.20.1, Maven 3.9.11 and JavaFX 17.0.12. The assignment targets Windows 11. [Maven build and test output](maven-verify.txt)

## Route A cases

| Case | Test data and action | Expected result | Observed result |
| --- | --- | --- | --- |
| AG-01 | Register `mug` with barcode `9000000001`, name Ceramic mug, price `4.50`, Pearl Ceramics as manufacturer, Qatar as origin, expiration `2027-06-30`, comment Gift packaging and quantity 8. | Save the item under `MUG`, allow lookup by ID or barcode and record one stock movement of +8. | Passed. The stored fields and movement matched. |
| AG-02 | Start with 8 `MUG` units at `4.50` and receive 3 more by barcode. | The same item has 11 units and original details. A second stock movement records +3. | Passed. The item count remained one and the movement matched. |
| AG-03 | Submit nonpositive quantities and stock overflow. Attempt new items with missing identifier, barcode, name, price, manufacturer or origin, and with duplicate or conflicting identifiers or barcodes. | Reject each invalid operation. Preserve all existing stock and movement history. | Passed. Before and after snapshots matched. |
| PS-01 | Start with 8 `MUG` units at `QAR 25.00`. Add 3 by barcode and 1 by ID. Set the sale discount to 10%. Confirm, then retry confirmation and try to cancel the completed sale. | Price a single four-unit line at `QAR 100.00` subtotal, `QAR 10.00` discount, `QAR 4.50` VAT and `QAR 94.50` total. Record one sales receipt, deduct 4 once and reject both later actions. | Passed. The completed receipt retained the line details and totals. Stock stayed at 4 after both rejected actions. |
| PS-02 | With 8 `MUG` units at `QAR 4.50`, try an unknown item, negative quantity and an empty quote. Add 6 units and try to add 3 more by barcode. Leave the discount at 0%. Remove the valid line and request a new quote. | Reject the invalid attempts. Preserve a `QAR 27.00` subtotal and `QAR 28.35` payable total until the valid line is removed. Reject the empty quote again. Keep stock unchanged. | Passed. Stock stayed at 8 and both empty quotes raised validation errors. |
| PS-03 | With 8 `MUG` units at `4.50`, add 3 units and cancel the pending sale. Try to confirm it afterwards. | Record the cancelled transaction once with zero totals and no completed sales receipt. Preserve stock and reject confirmation after cancellation. | Passed. Stock stayed at 8 and no sale movement or completed receipt was recorded. |

## Additional checks

| Case | Test data and action | Expected result | Observed result |
| --- | --- | --- | --- |
| PS-04 | Build a pending sale for A × 2 and B × 4. Another sale reduces B from 5 to 2. Confirm the first sale, replenish B and retry. | Reject the first confirmation with no partial stock, movement or transaction update. After replenishment, apply both deductions once. | Passed. After failure, stocks were A = 4 and B = 2. After replenishment and retry, A = 2 and B = 0. |
| PS-05 | Supply an invalid tax calculation or omit the tax policy. Request a quote and try to confirm a sale using the invalid rule. | Report the calculation error. Keep stock, movements and transaction records unchanged. The pending sale can still be cancelled. | Passed. No invalid amount or receipt was issued. |
| Sale discount | Set 12.5% on a `QAR 25.00` sale. Edit the lines, try percentages below 0 and above 100, and open a separate sale. Then set the first sale's discount to 100%. | Round the first discount to `QAR 3.13` and VAT to `QAR 1.09`, for a `QAR 22.96` total. Keep the percentage during line edits and reject invalid values. The second sale starts at 0%. The first sale totals `QAR 0.00` at 100%. | Passed. Invalid entries preserved the previous quote and each sale kept its own discount. |
| NFR-02 | Pass in a fixed `3.00` discount Strategy and 10% tax for subtotal `50.00`. | Tax is `4.70` and total is `51.70`. The existing pricing code accepts the rule through the constructor. | Passed. The test supplies the new rule with zero edits to existing production classes. |
| Repository timing | Seed 1,000 records, check barcode lookup and time ten service-level lookups by item ID. | Find all ten records in the additional repository check. | Passed. All ten timed lookups took 0.012 ms in total, excluding the screen. |
| UI-01 | Look up an existing item by barcode, open its read-only details, and receive 3 units. Register 8 `DEMO-001` at `QAR 25.00`, reject zero received quantity, and add 4 to a sale by barcode. Try `12.5`, `101`, and `10` in **Discount (%)**, reject a request for 40 more units, discard that entry, and confirm. Start a new sale, remove and re-add a two-unit line, then try both cancellation choices. | Restock the existing item from 20 to 23. Reprice the sale at `QAR 91.88` for 12.5% and `QAR 94.50` for 10%. Block confirmation for the invalid percentage or rejected line. Display `QAR 4.50` VAT on the receipt. Clear the total when removing the last item. The final cancellation keeps stock at 4. | Passed. Existing details were available on demand. The receipt charged `QAR 94.50` and the cancellation record charged `QAR 0.00`. |

## Desktop lookup measurements

The desktop test loaded the 1,000 sample items and submitted ten successive existing IDs or barcodes with **Find item**. It measured each response from firing the button through capturing the rendered JavaFX scene, then checked the displayed quantity. All ten were below 2,000 ms on Windows 10, ranging from **14.187 to 27.063 ms**. This is supplementary evidence for Route A. The brief’s Windows 11 performance environment still needs to be checked. [Individual timings](maven-verify.txt)

## JavaFX screenshots

- [New item and updated quantity](add-goods.png)
- [Rejected quantity of zero](add-goods-validation.png)
- [Completed sales receipt](process-sale-receipt.png)
- [Cancellation record](process-sale-cancelled.png)

## Reproduce the run

Use JDK 17 and open PowerShell in the `java` folder. The included Maven Wrapper obtains Maven and JavaFX on its first run. The desktop test opens and closes the app window.

```powershell
.\mvnw.cmd '-Dpearlmart.uiEvidence=../evidence/testing' clean verify
```

The rollback check rejects finalization if even one line runs short before confirmation. The app keeps the pending sale available for correction. A confirmed cancellation saves a separate cancellation record and preserves the existing stock.
