# Python E2E Test Template

pytest 없이 간단하게 E2E 테스트를 구성하는 패턴입니다.
모듈 임포트, 상수 검증, 기능 테스트를 체계적으로 수행합니다.

## 기본 구조

```python
"""
프로젝트명 E2E Test
===================
자동화된 E2E 테스트 스크립트
"""

import sys

# 테스트 결과 저장
RESULTS = {
    "passed": [],
    "failed": [],
    "skipped": []
}

def log_pass(test_name, detail=""):
    RESULTS["passed"].append(test_name)
    print(f"  ✅ {test_name}" + (f" - {detail}" if detail else ""))

def log_fail(test_name, error=""):
    RESULTS["failed"].append((test_name, error))
    print(f"  ❌ {test_name}" + (f" - {error}" if error else ""))

def log_skip(test_name, reason=""):
    RESULTS["skipped"].append((test_name, reason))
    print(f"  ⏭️ {test_name}" + (f" - {reason}" if reason else ""))
```

## 테스트 섹션 구성

### 1. 모듈 임포트 테스트

```python
print("\n" + "="*60)
print("🧪 1. 모듈 임포트 테스트")
print("="*60)

# 외부 라이브러리
libraries = [
    ("streamlit", "streamlit"),
    ("numpy", "numpy"),
    ("librosa", "librosa"),
    ("plotly", "plotly.graph_objects"),
    ("fpdf2", "fpdf"),
]

for name, module in libraries:
    try:
        __import__(module)
        log_pass(f"{name} 임포트")
    except ImportError as e:
        log_fail(f"{name} 임포트", str(e))

# 프로젝트 모듈
project_modules = [
    ("vocal_mbti", "VocalFeatures, classify_vocal_type"),
    ("vocal_separator", "auto_separate, SeparationMode"),
    ("components.pdf_report", "generate_vocal_report_pdf"),
]

for module_name, imports in project_modules:
    try:
        exec(f"from {module_name} import {imports}")
        log_pass(f"{module_name} 모듈")
    except ImportError as e:
        log_fail(f"{module_name} 모듈", str(e))
```

### 2. 상수/설정 테스트

```python
print("\n" + "="*60)
print("🧪 2. 상수/설정 테스트")
print("="*60)

try:
    with open("app.py", "r") as f:
        app_content = f.read()

    # 필수 상수 확인
    required_constants = [
        ("TERM_TRANSLATIONS", "용어 번역 사전"),
        ("PERCENTILE_THRESHOLDS", "백분위 기준"),
        ("ANALYSIS_STEPS", "분석 단계 정의"),
    ]

    for const_name, description in required_constants:
        if const_name in app_content:
            log_pass(f"{description} ({const_name})")
        else:
            log_fail(f"{description}", f"{const_name} 없음")

except Exception as e:
    log_fail("설정 파일 읽기", str(e))
```

### 3. 알고리즘 테스트

```python
print("\n" + "="*60)
print("🧪 3. 알고리즘 테스트")
print("="*60)

try:
    with open("app.py", "r") as f:
        content = f.read()

    # 알고리즘 구현 확인
    algorithms = [
        ("onset_env = librosa.onset.onset_strength", "리듬 오프셋 실측"),
        ("spectral_flux", "발음 명료도"),
        ("vibrato_rate", "비브라토 분석"),
    ]

    for code_pattern, name in algorithms:
        if code_pattern in content:
            log_pass(f"알고리즘: {name}")
        else:
            log_fail(f"알고리즘: {name}", "구현 없음")

except Exception as e:
    log_fail("알고리즘 테스트", str(e))
```

### 4. 기능 테스트 (실제 실행)

```python
print("\n" + "="*60)
print("🧪 4. PDF 생성 테스트")
print("="*60)

try:
    from components.pdf_report import generate_vocal_report_pdf

    # 테스트 데이터
    test_data = {
        "scorecard": {"intimacy": 0.7, "dynamics": 0.6},
        "features": {"pitch_accuracy_cents": 18.5},
    }

    pdf_bytes = generate_vocal_report_pdf(
        style_name="테스트 스타일",
        style_name_en="Test Style",
        icon="🎤",
        description="테스트 설명입니다.",
        strengths=["강점 1", "강점 2"],
        best_fit=["상황 1"],
        scorecard=test_data["scorecard"],
        features=test_data["features"],
    )

    if pdf_bytes and len(pdf_bytes) > 100:
        log_pass("PDF 생성", f"{len(pdf_bytes)} bytes")
    else:
        log_fail("PDF 생성", "빈 파일")

except Exception as e:
    log_fail("PDF 생성 테스트", str(e))
```

### 5. 데이터 구조 테스트

```python
print("\n" + "="*60)
print("🧪 5. 데이터 구조 테스트")
print("="*60)

try:
    from vocal_mbti import VOCAL_TYPES

    required_fields = ['name_kr', 'name_en', 'description', 'strengths']

    for type_code, type_info in VOCAL_TYPES.items():
        missing = [f for f in required_fields if not hasattr(type_info, f)]
        if missing:
            log_fail(f"VOCAL_TYPES[{type_code}]", f"누락: {missing}")
        else:
            log_pass(f"VOCAL_TYPES[{type_code}]", type_info.name_kr)

except Exception as e:
    log_fail("데이터 구조 테스트", str(e))
```

## 결과 요약

```python
print("\n" + "="*60)
print("📊 테스트 결과 요약")
print("="*60)

total = len(RESULTS["passed"]) + len(RESULTS["failed"]) + len(RESULTS["skipped"])
passed = len(RESULTS["passed"])
failed = len(RESULTS["failed"])
skipped = len(RESULTS["skipped"])

print(f"\n총 {total}개 테스트")
print(f"  ✅ 통과: {passed}")
print(f"  ❌ 실패: {failed}")
print(f"  ⏭️ 스킵: {skipped}")

if failed > 0:
    print("\n❌ 실패한 테스트:")
    for test_name, error in RESULTS["failed"]:
        print(f"  - {test_name}: {error}")

success_rate = (passed / total * 100) if total > 0 else 0
print(f"\n🎯 성공률: {success_rate:.1f}%")

if success_rate >= 90:
    print("\n🎉 E2E 테스트 통과!")
elif success_rate >= 70:
    print("\n⚠️ 일부 테스트 실패 - 확인 필요")
else:
    print("\n🚨 주요 테스트 실패 - 수정 필요")

# 종료 코드 (CI/CD용)
sys.exit(0 if failed == 0 else 1)
```

## 실행 방법

```bash
# Conda 환경에서 실행
conda activate my-env
python test_e2e.py

# 또는 직접 실행
python test_e2e.py
```

## 체크리스트

- [ ] 모듈 임포트 테스트 포함
- [ ] 상수/설정 존재 확인
- [ ] 알고리즘 구현 확인
- [ ] 실제 기능 실행 테스트
- [ ] 데이터 구조 검증
- [ ] 결과 요약 및 종료 코드

## 확장 아이디어

```python
# 환경별 테스트
import platform
if platform.system() == "Darwin":
    # macOS 전용 테스트
    pass

# 조건부 스킵
if not os.path.exists("/path/to/resource"):
    log_skip("리소스 테스트", "파일 없음")

# 성능 측정
import time
start = time.time()
# ... 테스트 실행 ...
elapsed = time.time() - start
log_pass("성능 테스트", f"{elapsed:.2f}초")
```
