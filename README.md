# RFP Requirements Checklist

Review one tender PDF in Claude Cowork and get a checklist of mandatory bidder actions, submission deadlines, and required forms or attachments. Each finding includes the PDF page and a short source excerpt so the bidder can verify the wording.

## Run a checklist

Open Claude Cowork in Claude Desktop, connect the folder containing your tender PDF, and run `/rfp-requirements-checklist:check` with the PDF's name. The skill reads the PDF's embedded text and shows the checklist in the current session.

### Example requests

- Review `Tender.pdf` and list the mandatory bidder requirements.
- In `Supplier RFP.pdf`, identify the submission deadline and all required forms with page references.
- Check `Services RFP.pdf` for eligibility conditions and separately flag instructions that need clarification.

## Example report

| Status | Action or attachment | When or condition | PDF page | Source excerpt |
| --- | --- | --- | ---: | --- |
| Required | Submit the proposal | 12 March 2027 at 14:00 ET | 1 | “The proposal must be received by 12 March 2027 at 14:00 ET.” |
| Required | Include completed Form A | With the proposal | 2 | “Bidders must include completed Form A with the proposal.” |
| Required if | Attach Form B | When submitting as a consortium | 3 | “Consortia must attach Form B.” |

Page numbers are the PDF viewer's physical page positions, including cover pages. The checklist marks unclear requirements, inaccessible pages, and separately referenced files for follow-up. This version covers one searchable PDF at a time.

## Data handling

The skill reads the selected document and presents source excerpts in the active Cowork session. See the [Privacy Policy](PRIVACY.md) for details.

## License

MIT. See [LICENSE](LICENSE).
