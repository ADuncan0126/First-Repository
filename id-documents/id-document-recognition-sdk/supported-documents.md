---
icon: file-lines
description: Confirm identity document coverage and test the fields needed for your workflow.
---

# Supported Documents

Document coverage depends on the **ID Document Recognition SDK release** you deploy. Confirm the issuing country or region, document type, and required fields for that release before relying on recognition in your application.

## Check coverage before integration

| Check | What to confirm |
| --- | --- |
| Issuer and document type | The issuing country or region, document class, and any versions or layouts relevant to your users. |
| Image input | Which sides are required and whether your workflow uses camera capture or a saved photo. |
| Extracted fields | Which text fields and optional images, such as the portrait, are expected for that document type. |
| Runtime | The exact SDK build and platform you plan to ship. Test each platform you support. |

If your release materials do not list the document you need, [Contact Truverion](../../resources-and-support/contact-and-support.md) with its issuer, type, target platform, and SDK version. Keep personal document images out of the request.

## Test with approved examples

1. Choose an approved example for each document type and layout you intend to accept. Record the expected type and fields before running recognition.
2. Test a clearly focused image with all edges visible. For a two-sided workflow, test the expected front and back combination.
3. Check the returned document type and compare individual fields with their expected values. Record portrait availability separately.
4. Try a low-quality capture and a document outside your target coverage. Confirm that the application can ask for a new capture or present an alternative when it cannot read the document.

| Result | Application action |
| --- | --- |
| Unknown document type | Try a clearer capture, then check the release coverage for the issuer and layout. |
| Missing expected field | Check the required side and image quality. Confirm that the SDK release supports that field for the document. |
| Optional portrait missing | Continue only if the workflow can proceed without a portrait. If portrait comparison is required, follow your alternative verification path. |

## Run a sample

Start with the [Linux demo](desktop-and-server/linux/sample-application.md), [Android ID Scan](mobile/android/sample-application.md), or [iOS ID Scan](mobile/ios/sample-application.md). Use the [Performance Overview](performance-overview.md) to measure classification and field extraction with representative inputs.
