<img width="500" alt="image" src="https://github.com/user-attachments/assets/a875eaac-4c12-4d80-803c-68bae29329ac" />

## Photo Style / LUT Placeholder Description

Some themes allow displaying Photo Style and LUT information either through a dedicated UI option or via placeholder parameters.

### Supported themes

| Theme Name | How Photo Style / LUT is displayed |
| :---- | :---- |
| Film | Controlled by Show Photo Style button |
| Film Glow | Controlled by Show Photo Style button |
| Film Date | Controlled by Show Photo Style button |
| One Line | Displayed via placeholder parameters |
| Two Line | Displayed via placeholder parameters |
| Shot on one line | Displayed via placeholder parameters |
| Shot on two line | Displayed via placeholder parameters |
| Strap | Displayed via placeholder parameters |
| Monitor | Displayed via placeholder parameters |
| Lightroom | Displayed via placeholder parameters |

For themes that support placeholder parameters, you can insert the following expression anywhere to display Photo Style and LUT details.

[{photo_style}][ = {lut_detail}]

This expression always displays the Photo Style name and conditionally appends LUT information only when available.

### Placeholder details

| Placeholder Name | Description | Supported Cameras |
|------------------|------------|-------------------|
| photo_style | Photo Style name configured in the camera | Panasonic / Nikon |
| lut_detail | Applied LUT file name(s), displayed as LUT1.CUBE + LUT2.CUBE when two LUTs are used | Panasonic |

### Output behavior

On Panasonic cameras with two LUTs applied, the output is:

NostalgicKintex = Nostalgic.cube + KintexYellow.cube

On Nikon cameras, LUT information is not available, so only the Photo Style name is shown.

VitalityFilm_Pmango

### Conditional rendering rule

[ = {lut_detail}] is rendered only when data exists inside the braces. If no data is available, the entire block is omitted.

| With LUT data → PhotoStyle = LUT | Without LUT data → PhotoStyle |
| ----- | ----- |
| <img width="500" alt="lumix" src="https://github.com/user-attachments/assets/3294899e-8fcf-44a8-9d85-2b48aa30aa2b"> | <img width="500" alt="nikon" src="https://github.com/user-attachments/assets/47b8759a-9872-4ee8-a5e4-3003220aa891"> |

