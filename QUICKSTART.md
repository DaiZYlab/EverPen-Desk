# Getting started

## Install

1. Download the Apple Silicon DMG or ZIP from this repository's release page.
2. Move **EverPen Desk.app** to Applications. Do not run it permanently from the read-only DMG.
3. Open it and allow Bluetooth access if prompted.

The preview is ad-hoc signed and not notarized. If macOS blocks it, read [Apple's app-security guidance](https://support.apple.com/en-us/102445). Do not disable Gatekeeper or other system-wide protections.

## Connect the pen

1. Disconnect it from other devices. If it keeps reconnecting to an iPhone, switch Bluetooth off in the iPhone's Settings while using the Mac app.
2. Remove the pen cap to wake it and keep it near the Mac.
3. Click **Connect pen** in the lower-left device card.
4. Write in a compatible coded notebook. New strokes select their corresponding page automatically.

The device card shows connection and battery status. Its ellipsis menu offers Refresh status and Disconnect. Battery readings come from the pen and may be unreliable on faulty hardware.

## Download stored handwriting

Click **Download** in the top toolbar. Keep the pen idle during transfer. The app saves received bytes locally and displays handwriting as it arrives. Wait for completion before writing.

Downloaded captures are stored in `~/Library/Application Support/EverPenDesk/Downloads/`. **Export → Show saved capture** reveals the file. The folder button opens an existing capture. The last displayed session and edited text are restored when the app starts.

## Recognize words

Select a page, choose a language in the transcription panel, and click **Recognize handwriting**. Edit the resulting text directly. The copy and save buttons are at the top of the text panel. Recognition runs on the Mac, using PencilKit when available and Vision OCR as a fallback.

Always check names, units, scientific terms, and numbers. Recognizing again replaces that page's edited transcription, so save important edits first. New strokes are flagged when the transcription needs updating.

## Export to OneNote

1. Install Microsoft OneNote for Mac and sign in.
2. Enable its Sharing extension under **System Settings → General → Login Items & Extensions → Microsoft OneNote** if it isn't available in the Share menu. Names vary with macOS version.
3. Select a page and optionally recognize and correct its text.
4. Click **OneNote** in the top toolbar, then choose **OneNote** in the Share menu.
5. In OneNote's preview, choose the notebook/section, add a title if desired, and click **Send**.

The export contains the original handwriting image plus the current transcription when present. It does not create editable native OneNote ink strokes.

## Other exports

The **Export** menu offers PNG, SVG, and recognized text. Text can also be pasted into Word or another editor. **Activity** in the sidebar opens the Bluetooth packet monitor. Exported logs may include handwriting data; keep them private unless reviewed.

## Troubleshooting

- **Pen not found:** wake it, charge it, keep it nearby, and disconnect other paired devices.
- **No handwriting:** use compatible coded paper; ordinary paper will not work.
- **Download stops:** preserve the partial capture and reconnect. Automatic resume isn't implemented.
- **Recognition is inaccurate:** try a matching language, then edit the result.
- **OneNote missing:** check that its share extension is enabled.

Do not post personal notes or account details in public issue reports.


## Developer

Zhiyu Dai (DaiZYlab) · [GitHub profile](https://github.com/DaiZYlab)

In the app, choose **EverPen Desk → About EverPen Desk** to view developer information and the profile link.
