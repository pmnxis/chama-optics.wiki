# Theme EXIF Parameter Placeholders
<img width="890" height="810" alt="image" src="https://github.com/user-attachments/assets/401980a6-99ae-4e23-831f-e35f899b0cd8" />

This document lists all available EXIF parameter placeholders that can be used in theme text templates. These placeholders are automatically replaced with actual EXIF data from images.

## Basic Camera Information

| Placeholder | Description | Example Output |
|------------|-------------|----------------|
| `{camera_mnf}` | Camera manufacturer | `SONY`, `Canon`, `Nikon` |
| `{camera_model}` | Camera model name | `ILCE-7M4`, `EOS R5`, `Z6 II` |
| `{lens_mnf}` | Lens manufacturer | `Sony`, `Canon`, `Nikon` |
| `{lens_model}` | Lens model name | `FE 24-70mm F2.8 GM II`, `RF 50mm F1.2L USM` |

## Shooting Parameters

| Placeholder | Description | Example Output |
|------------|-------------|----------------|
| `{focal}` | Focal length in mm | `50mm`, `35mm`, `24-70mm` |
| `{fnumber}` | Lens aperture (F-number) | `2.8`, `4.0`, `1.4` |
| `{exposure}` | Exposure time (shutter speed) | `1/60`, `1/125`, `2.5` |
| `{iso_speed}` | ISO speed setting | `100`, `400`, `3200` |

## Date and Time

| Placeholder | Description | Example Output |
|------------|-------------|----------------|
| `{datetime}` | Full date and time | `2025.11.30  21:41:15` |
| `{date}` | Date only | `2025.11.30` |
| `{YYYY}` | 4-digit year | `2025` |
| `{YY}` | 2-digit year | `25` |
| `{MM}` | Month with leading zero | `01`, `11`, `12` |
| `{%M}` | Month without leading zero | `1`, `11`, `12` |
| `{DD}` | Day with leading zero | `01`, `15`, `30` |
| `{%D}` | Day without leading zero | `1`, `15`, `30` |
| `{time}` | Time only | `21:41:15` |
| `{hh}` | Hour with leading zero (24h) | `00`, `09`, `21` |
| `{%h}` | Hour without leading zero (24h) | `0`, `9`, `21` |
| `{mm}` | Minute with leading zero | `00`, `05`, `41` |
| `{%m}` | Minute without leading zero | `0`, `5`, `41` |
| `{ss}` | Second with leading zero | `00`, `07`, `15` |
| `{%s}` | Second without leading zero | `0`, `7`, `15` |

## Photo Style (MakeNote)

| Placeholder | Description | Example Output |
|------------|-------------|----------------|
| `{photo_style}` | Photo style name | `Standard`, `Vivid`, `Neutral` |
| `{lut_detail}` | LUT detail information | Details about color profile used |

## Conditional Blocks

You can use conditional blocks with `[...]` syntax to hide sections when EXIF data is missing:

```
[{camera_mnf}  •  ][{camera_model}][  •  {lens_model}]
```

The block `[...]` will only be displayed if at least one of the variables inside contains non-empty data.

## Usage Examples

### Example 1: Basic Camera Info
```
[{camera_mnf}  ][{camera_model}]
```
Output: `SONY ILCE-7M4`

### Example 2: Shooting Parameters
```
ISO{iso_speed}  •  {focal}mm  •  F{fnumber}  •  {exposure}s
```
Output: `ISO100  •  50mm  •  F2.8  •  1/60s`

### Example 3: Custom Date Format
```
{YYYY}.{%M}.{%D} {%h}:{%m}:{%s}
```
Output: `2025.11.30 9:41:15`

### Example 4: Photo Style
```
[{photo_style}][ = {lut_detail}]
```
Output: `Vivid = Vivid LUT`

## Notes

- Missing or invalid EXIF data will result in empty strings
- For `{fnumber}`, values like `0`, `0.0`, `0.1`, `0.2` are considered invalid and will be replaced with empty string
- For `{exposure}`, values like `0`, `0.0`, `0.00`, `1/0`, `0/1` are considered invalid and will be replaced with empty string
- Date/time placeholders will return empty strings if no datetime information is available in EXIF