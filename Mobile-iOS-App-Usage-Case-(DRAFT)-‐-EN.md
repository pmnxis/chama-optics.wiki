## Preface
This document is written as a brief introduction to the draft development version of Chama Optics for mobile iOS.

The mobile iOS version of Chama Optics is designed with the use case of quickly responding on-site, specifically when taking photos and uploading them to SNS, in mind.

Accordingly, the following features are particularly emphasized:

- Automatic face detection
- Enhanced automatic face detection for photos containing a large number of people, such as fan photo events
- Face masking features, such as mosaic and stickers, to obscure detected faces

## App Icon in iPhone home screen
| Desktop Version Icon | Mobile Version Icon in Actual iPhone Device |
| ------ | ----- |
| ![pure_icon](https://github.com/pmnxis/chama-optics/blob/master/assets/mac-icon.png) | ![App Icon](https://github.com/user-attachments/assets/5bf2539f-7214-4745-91fb-93f63318e8bc) |

## Initial Interface

When the mobile app is launched for the first time, users can navigate between tabs using the bottom tab bar in the following order: Gallery | Theme | Settings.

- Gallery: Displays the images available to be loaded.
- Theme: Themes and presets applied when rendering images.
- Settings: Consists of options such as selecting the face detection mode, choosing stickers or mosaic effects to apply after detection, image output format settings, and the sticker storage.

| Gallery | Themes | Settings |
| --------- | --------- | --------- |
| ![Gallery_On_Init](https://github.com/user-attachments/assets/28484bdc-e924-4913-93b7-5f0790db49b2) | ![Themes_On_Init](https://github.com/user-attachments/assets/ea817342-ab2e-4c20-9553-f05ba5c512bd) | ![Settings_On_Init](https://github.com/user-attachments/assets/691a3780-05be-474a-a091-965defacafc0) |

## After Image Loaded
From each tab, users can load an image and perform the following actions and configurations:

- Gallery: Browse loaded images, view camera information, and review or adjust face detection results.
- Themes: Configure themes and parameters, and preview the applied theme.
- Settings: Set default stickers and sticker-related options, and configure face detection settings.

| Gallery | Themes | Settings |
| --------- | --------- | --------- |
| ![Gallery_after_load](https://github.com/user-attachments/assets/b00880ad-2e04-484d-847a-5be93acc01b8) | ![Themes_after_load](https://github.com/user-attachments/assets/125f5ade-23c0-4341-b0f7-57e0fb0de6ac) | ![Settings_after_load](https://github.com/user-attachments/assets/b4284cf8-a34e-444b-a631-4908c7e8f3ec) |

## Face Detection
After selecting a Speed Mode in Settings, face detection is automatically performed, and the results can then be applied and reviewed in the Gallery.
(For images with a small number of people, Fastest or Fast is recommended. For photos containing large crowds, Slow or Slowest is more suitable.)

Below is an example photo taken around the venue of Amane Kanata’s solo live.
(Using Slowest face detection, the iPhone 13 Pro completes face detection in under one second thanks to its built-in Neural Engine hardware.)

| Preview Image | Sticker Selection | Actual Result |
| -------- | -------- | -------------------- |
| ![Kanata_Face_Detection](https://github.com/user-attachments/assets/89fcf8fb-4491-42e1-85db-050087c0f71b) | ![Kanata_Config](https://github.com/user-attachments/assets/5725ca7b-cc57-42d2-8b02-4c9cd22278af) | ![CoreMLIMG_4976-OPTICS](https://github.com/user-attachments/assets/c572fa16-66e8-46dd-a32b-44fd0c5c5f67) | 

## Current Development Status
The current program screenshots and descriptions were created for development and verification purposes as of January 15, 2025.
The user interface at the time of the actual App Store release may differ slightly to improve usability.

While the existing desktop application is based on Rust EGUI, the iOS (iPhone) version is developed using native Swift, with image processing implemented via Rust FFI. As a result, a significant portion of the codebase is shared between the desktop and mobile applications.