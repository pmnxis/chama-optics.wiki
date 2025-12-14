<img width="500" alt="image" src="https://github.com/user-attachments/assets/a875eaac-4c12-4d80-803c-68bae29329ac" />

## Photo Style / LUT Placeholder 설명

일부 테마에서는 Photo Style 및 LUT 정보를 전용 UI 옵션 또는 placeholder 파라미터를 통해 표시할 수 있습니다.

### 지원 테마

| 테마 이름 | Photo Style / LUT 표시 방식 |
| :---- | :---- |
| Film | Show Photo Style 버튼으로 표시 |
| Film Glow | Show Photo Style 버튼으로 표시 |
| Film Date | Show Photo Style 버튼으로 표시 |
| One Line | placeholder 파라미터로 표시 |
| Two Line | placeholder 파라미터로 표시 |
| Shot on one line | placeholder 파라미터로 표시 |
| Shot on two line | placeholder 파라미터로 표시 |
| Strap | placeholder 파라미터로 표시 |
| Monitor | placeholder 파라미터로 표시 |
| Lightroom | placeholder 파라미터로 표시 |

placeholder 파라미터를 지원하는 테마에서는 아래 표현식을 원하는 위치에 삽입하여 Photo Style 이름과 LUT 정보를 함께 표시할 수 있습니다.

[{photo_style}][ = {lut_detail}]

이 표현식은 Photo Style을 기본으로 표시하며, LUT 정보는 데이터가 존재할 경우에만 조건부로 출력됩니다.

### Placeholder 상세 설명

| Placeholder 이름 | 설명 | 지원 기종 |
|------------------|------|-----------|
| photo_style | 카메라에서 설정한 Photo Style 이름 | Panasonic / Nikon |
| lut_detail | 적용된 LUT 파일 이름, 2개 사용 시 LUT1.CUBE + LUT2.CUBE 형태로 출력 | Panasonic |

### 출력 동작

Panasonic 카메라에서 LUT가 2개 적용된 경우 다음과 같이 출력됩니다.

NostalgicKintex = Nostalgic.cube + KintexYellow.cube

Nikon 카메라는 LUT 정보를 제공하지 않으므로 Photo Style 이름만 출력됩니다.

VitalityFilm_Pmango

### 조건부 출력 규칙

`[ = {lut_detail}]` 는 {} 내부에 데이터가 존재할 경우에만 출력되며, 데이터가 없으면 전체가 생략됩니다.

| LUT 있음 → PhotoStyle = LUT | LUT 없음 → PhotoStyle |
| ----- | ----- |
| <img width="500" alt="lumix" src="https://github.com/user-attachments/assets/3294899e-8fcf-44a8-9d85-2b48aa30aa2b"> | <img width="500" alt="nikon" src="https://github.com/user-attachments/assets/47b8759a-9872-4ee8-a5e4-3003220aa891"> |
