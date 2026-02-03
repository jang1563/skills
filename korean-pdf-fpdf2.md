# Korean PDF Generation with fpdf2

macOS에서 fpdf2를 사용하여 한글 PDF를 생성할 때의 패턴입니다.

## 핵심 문제

- `.ttc` (TrueType Collection) 파일은 fpdf2에서 불안정
- 이모지는 대부분의 폰트에서 지원되지 않음
- 폰트 경로가 시스템마다 다름

## 해결 패턴

### 1. TTF 폰트 우선 사용

```python
from fpdf import FPDF
import os

class KoreanPDF:
    def __init__(self):
        self.pdf = FPDF()
        self.font_name = 'Helvetica'  # 기본값 (fallback)

        # 폰트 경로 우선순위 (TTF 파일만)
        font_paths = [
            # NanumGothic TTF (가장 안정적)
            ('/Library/Fonts/NanumGothic-Regular.ttf',
             '/Library/Fonts/NanumGothic-Bold.ttf'),
            # 사용자 폰트 디렉토리
            ('~/Library/Fonts/NanumGothic-Regular.ttf',
             '~/Library/Fonts/NanumGothic-Bold.ttf'),
            # Linux
            ('/usr/share/fonts/truetype/nanum/NanumGothic.ttf',
             '/usr/share/fonts/truetype/nanum/NanumGothicBold.ttf'),
        ]

        for regular_path, bold_path in font_paths:
            regular_path = os.path.expanduser(regular_path)
            bold_path = os.path.expanduser(bold_path)

            if os.path.exists(regular_path):
                try:
                    self.pdf.add_font('KoreanFont', '', regular_path, uni=True)
                    if os.path.exists(bold_path):
                        self.pdf.add_font('KoreanFont', 'B', bold_path, uni=True)
                    else:
                        self.pdf.add_font('KoreanFont', 'B', regular_path, uni=True)
                    self.font_name = 'KoreanFont'
                    break
                except Exception as e:
                    print(f"폰트 로딩 실패 ({regular_path}): {e}")
                    continue
```

### 2. 이모지 Sanitize 함수

```python
def sanitize_emoji(text: str) -> str:
    """이모지를 PDF에서 안전한 심볼로 대체"""
    emoji_map = {
        '🕊️': '[dove]',
        '🔥': '[fire]',
        '🎤': '[mic]',
        '🌊': '[wave]',
        '⚡': '[bolt]',
        '💫': '[star]',
        '🎵': '[note]',
        '🎶': '[notes]',
        '✨': '*',
        '🎯': '[target]',
        '📊': '[chart]',
        '🧬': '[DNA]',
        '🤖': '[AI]',
        '♪': '[note]',
        '◆': '-',
        '█': '#',
        '░': '-',
        '•': '-',
    }
    result = text
    for emoji, replacement in emoji_map.items():
        result = result.replace(emoji, replacement)
    return result

# 사용 예시
safe_text = sanitize_emoji("🎵 찬양 분석 결과")
pdf.cell(0, 10, safe_text)  # "[note] 찬양 분석 결과"
```

### 3. 완전한 예제

```python
from fpdf import FPDF
import os

def generate_korean_pdf(title: str, content: str) -> bytes:
    pdf = FPDF()
    pdf.set_auto_page_break(auto=True, margin=15)

    # 폰트 설정
    font_name = 'Helvetica'
    regular_font = '/Library/Fonts/NanumGothic-Regular.ttf'

    if os.path.exists(regular_font):
        try:
            pdf.add_font('Korean', '', regular_font, uni=True)
            font_name = 'Korean'
        except:
            pass

    pdf.add_page()
    pdf.set_font(font_name, '', 16)
    pdf.cell(0, 10, sanitize_emoji(title), ln=True)

    pdf.set_font(font_name, '', 12)
    pdf.multi_cell(0, 7, sanitize_emoji(content))

    return bytes(pdf.output())
```

## 체크리스트

- [ ] `.ttc` 대신 `.ttf` 파일 사용
- [ ] 폰트 경로 여러 개 시도 (fallback)
- [ ] 이모지 sanitize 적용
- [ ] `uni=True` 옵션 필수
- [ ] Helvetica fallback 설정

## 폰트 설치 (macOS)

```bash
# Homebrew로 NanumGothic 설치
brew install --cask font-nanum-gothic

# 또는 직접 다운로드
# https://hangeul.naver.com/font
```

## 관련 에러

```
# 이 에러가 나면 .ttc 파일 문제
Font MPDFAA+AppleSDGothicNeo is missing the following glyphs: '🕊'

# 해결: .ttf 파일 사용 + 이모지 sanitize
```
