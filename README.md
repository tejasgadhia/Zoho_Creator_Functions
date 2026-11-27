# Zoho Creator Functions

A reference collection of Deluge snippets for Zoho Creator, from working with forms, reports, and integrations.

> **Legacy examples.** These are preserved for reference and aren't maintained as a package. Some examples use older third-party APIs or Deluge syntax. Check the current docs before adapting them.

## Creator workflows

| Example | What it demonstrates |
| --- | --- |
| [Avery labels](AveryLabels) | Render Creator records as printable Avery 5160 labels. |
| [Close a pop-up](ClosePopUp) | Close a pop-up after an update. |
| [Bulk record updates](Mass_Update_Records) | Loop through form records and update fields. |

## Third-party integrations

| Example | What it demonstrates |
| --- | --- |
| [Barcode](API_Barcode) | Generate a barcode from a form value. |
| [Cloudinary](API_Cloudinary) | Send a Creator image to Cloudinary. |
| [Distance](API_Distance) | Look up the distance between two addresses. |
| [Dropbox](API_Dropbox) | Send a Creator file to Dropbox. |
| [IP geolocation](API_Geolocation) | Look up approximate location information from an IP address. |
| [Getty Images](API_Getty_Images) | Search for an image and extract a result URL. |
| [Google Cloud Vision](API_GoogleCloudVision) | Extract text from an image. |

## Adapting a snippet

Start with the example closest to your use case. Replace the form and field names with your app's link names, and check the provider's current authentication and endpoints. When supported, use [Deluge Connections](https://www.zoho.com/deluge/help/connections.html) for credentials instead of putting them into source code. Try changes in a test app first, especially bulk updates and file transfers.
