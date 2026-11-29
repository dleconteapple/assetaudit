# AssetAudit

AssetAudit is an iPhone and iPad app for auditing field equipment. You load the list
of assets you expect to find. Then you walk the site with the phone, and the camera ticks off
each item as you find it, by barcode or printed serial number. When you are done, you export
the result.

Everything stays on the phone. There is no account, no server and no tracking.

## Try it: sample list and barcode sheet

1. In the app, on the Lists screen, tap **Try a Sample List**. This loads 12 sample assets.
2. On a computer or another screen, open the barcode sheet
   **[SampleBarcodes.pdf](SampleBarcodes.pdf)** (or print it).
3. Scan its barcodes with **Quick audit**, **Look up** or **Link**.

[SampleList.csv](SampleList.csv) is the same list as a file, if you want to try importing one.
Any other barcode you scan is unknown to the list, so you can try **Link → New item** with it.

## What it does

### Lists
- **Import an asset list** from an Excel (.xlsx), CSV or tab-separated file, through the phone's own file
  picker (Files, iCloud Drive, Google Drive, OneDrive…).
- **Keep several lists** side by side, each with its own records, photos and progress.
- **Update an existing list** from a newer file. New rows are added and changed rows are
  updated. What was found in the field is kept.
- **Large lists:** handles lists of up to 20,000 assets, with search, filters (found / not
  found) and fast scrolling.

### Finding assets
- **Quick audit:** point the camera along a shelf or rack. Every barcode or asset tag on the
  list is marked found without leaving the camera, with a vibration, a time stamp and the GPS
  position. It can also match by printed serial number when an item has no usable barcode.
- **Look up:** read a barcode or a printed label live. The matching record is marked found and
  opens. What the label shows (manufacturer, model, serial…) is offered ready to drop into the
  record's fields.
- **Link:** add the details a record is missing, in three modes:
  - *Barcode:* read a listed serial number, then the asset's barcode, and link the two.
  - *Serial:* read a listed barcode, then the printed serial number.
  - *New item:* an asset that isn't on the list. Read its barcode, then photograph the
    manufacturer's tag. A new record is created, with the manufacturer, model, serial number
    and description guessed from the tag.

### Records
- **Edit a record:** notes, condition, location and photos.
- **Read a photo:** text and barcodes are read from any of a record's photos, so fields can be
  added or corrected without typing.
- **Delete a record**, after a confirmation.

### Export
- **Export** the audited list as Excel (.xlsx) and CSV. It shows found / not found, when and
  where each item was found, new items, and values read in the field. You can export with the
  photos (one .zip file) or without them (smaller, quicker to send). You send or save the files
  through the share sheet (email, Files, AirDrop, cloud drives…).

Text and barcode recognition run on the phone itself. Nothing is sent anywhere for
processing.

## Privacy

AssetAudit does not collect any personal data. Asset lists, records and photos stay on the
phone. They leave it only when you export a file and choose where to send or save it. The GPS
position is read only when a scan or photo is taken, never in the background. There are no
analytics, ads or tracking.

See the [Privacy Policy](PrivacyPolicy.md).

## Requirements

- iPhone or iPad with iOS 15.5 or later.
- A camera is needed for scanning. GPS is optional.

## Permissions

| Permission | Why |
|---|---|
| Camera | Read barcodes and labels, and take photos of assets |
| Location (while using the app) | Record where each asset was found |
| Photos / files | Import lists and save exported files |

## Terms of use

The app and all information in it are provided "as is", without warranty of any kind,
expressed or implied. This includes warranties of merchantability, fitness for a particular
purpose, title and non-infringement. The full terms are in the app under
**Settings → About**.

## Version

1.0

## Support

Questions, problems or suggestions: e-mail
[denis.leconte.apple@gmail.com](mailto:denis.leconte.apple@gmail.com).
