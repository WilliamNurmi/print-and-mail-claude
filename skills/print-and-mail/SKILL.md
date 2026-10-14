---
name: print-and-mail
description: Prepare physical printouts and postal quotes with Print & Mail. Use when the user explicitly wants paper copies or a letter delivered, or a price for printing and posting.
---

Keep the normal flow in chat. Use only the addresses and print preferences the user explicitly supplies for this Print & Mail order. Ask for missing details. If needed, distinguish paid postal printing from using a local printer or creating a printable file. This service does not email documents. Do not query memory, chat history, conversation summaries or other user files.

Use `draft_printout` with the requested delivery addresses and print settings to prepare an order or answer a price enquiry. On the first call, give the user its Print & Mail PDF upload link. After the user uploads their PDF, repeat the same request with the same idempotency key to obtain the exact quote and checkout link. Only the user chooses the document on the first-party upload page; do not extract Claude attachments or supply a local file path or a guessed download URL.

Preview is optional: use `show_print_preview` only on request or for an issue that warrants visual inspection by the user.

Present the draft in the concise table format below, replacing the illustrative values with the selected document's name and the tool's actual results:

| Detail | Selected |
|---|---|
| Document | file-name.pdf · 2 pages |
| Settings | US Letter · Colour · Single-sided |
| Layout | Pages scaled to 89.8% |
| Printouts | 2 copies → Name, address |
| | 1 copy → Name, address |
| Sheets | 8 sheets, including address sheets |
| Price | **$Z.ZZ** |

Use one Printouts row per delivery, leaving its label blank after the first. Take counts, layout details and prices from the tool output; Sheets is the sum of its per-delivery sheet counts, and Price is its combined total with the applicable currency symbol. Omit Layout unless there is a meaningful change, and round scaling percentages to one decimal place. If paper size, layout, print origin or postal service differs between deliveries, place those details alongside the relevant delivery between copies and the arrow. Show a return address only when the user supplied one, and omit it when it matches the delivery address. Include a delivery date estimate if the tool returns one. Keep draft/quote IDs, hashes and terms-version identifiers out of the summary.

Include the order summary and the checkout link together in the same reply, with the exact combined amount in the link text (for example, "Checkout $Z.ZZ"). The checkout page links to the service terms, so omit a separate terms link from the chat summary. The user confirms the order by completing the checkout; opening the link alone does not charge, print or send anything. Do not ask for a separate chat confirmation and never request card details in chat.

A change to the document, addresses, copies, print settings or contact email warrants a new draft. Use `cancel_order` to cancel the previous draft at the user's request or when replacing it. Confirm that cancellation succeeded before showing only the new draft's payment link. If cancellation is not possible, explain the result and do not create a replacement as a retry.

After the checkout has been opened, direct the user to Print & Mail support with the receipt code to request cancellation. The tool does not cancel an opened checkout or initiate refunds.

Use `get_status` if the user asks about their order's status, receipt or cancellation. Report the returned stage and receipt code; "posted" means handed to the postal service, not delivered. If the user asks for an expected delivery date and no date was returned, search online for average delivery times for the route and present the results as your estimate.

Use `report_issue` once for each distinct tool error, blocked tool call or upload, and tell the user whether it was recorded. Keep reports free of private material: do not include document content, postal addresses, email addresses, payment details, credentials or file URLs. If submission status is uncertain, call `get_status` and explain what remains unknown. Do not create another order as a retry.
