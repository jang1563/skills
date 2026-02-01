# Audio Processing Timeout Calculation

Demucs, Spleeter 등 오디오 처리 도구의 타임아웃을 동적으로 계산하는 패턴입니다.

## 핵심 문제

- 파일 크기 기반 타임아웃은 부정확
  - 128kbps MP3 (11MB) = 9.5분
  - 320kbps MP3 (11MB) = 3.8분
  - WAV (11MB) = 1분
- 같은 파일 크기라도 오디오 길이가 다름
- 처리 시간은 **오디오 길이**에 비례

## 해결 패턴

### 1. 오디오 길이 기반 타임아웃

```python
import librosa
import subprocess
import os

def calculate_audio_timeout(audio_path: str) -> int:
    """오디오 길이 기반 동적 타임아웃 계산

    Returns:
        타임아웃 (초)
    """
    try:
        duration_seconds = librosa.get_duration(path=audio_path)
    except Exception:
        # Fallback: 128kbps MP3 기준 추정
        file_size_mb = os.path.getsize(audio_path) / (1024 * 1024)
        duration_seconds = (file_size_mb * 1024 * 1024 * 8) / (128 * 1000)

    # 타임아웃 = 오디오 길이의 3배 + 5분 (모델 로딩/시스템 부하 여유)
    timeout_seconds = int(duration_seconds * 3 + 300)

    # 범위 제한
    timeout_seconds = max(timeout_seconds, 900)   # 최소 15분
    timeout_seconds = min(timeout_seconds, 5400)  # 최대 90분

    return timeout_seconds
```

### 2. Demucs 적용 예시

```python
def run_demucs(audio_path: str, output_dir: str, device: str = "mps"):
    """Demucs 보컬 분리 실행"""

    timeout = calculate_audio_timeout(audio_path)
    duration = librosa.get_duration(path=audio_path)

    print(f"🎭 Demucs 분리 중...")
    print(f"   오디오 길이: {duration/60:.1f}분")
    print(f"   예상 타임아웃: {timeout//60}분")

    cmd = [
        "python", "-m", "demucs",
        "-d", device,
        "-n", "htdemucs",
        "-o", output_dir,
        audio_path
    ]

    try:
        result = subprocess.run(
            cmd,
            capture_output=True,
            text=True,
            timeout=timeout
        )
        return result.returncode == 0
    except subprocess.TimeoutExpired:
        print(f"⚠️ 타임아웃 ({timeout}초)")
        return False
```

### 3. 타임아웃 가이드라인

| 오디오 길이 | 권장 타임아웃 | 비고 |
|-----------|-------------|------|
| 3분 | 14분 (840초) | 짧은 곡 |
| 5분 | 20분 (1200초) | 일반 곡 |
| 10분 | 35분 (2100초) | 긴 곡 |
| 15분 | 50분 (3000초) | 메들리 |
| 30분+ | 90분 (5400초) | 최대값 |

### 4. GPU vs CPU 고려

```python
def calculate_timeout_with_device(audio_path: str, device: str) -> int:
    """디바이스에 따른 타임아웃 조정"""

    base_timeout = calculate_audio_timeout(audio_path)

    if device == "cpu":
        # CPU는 3-5배 느림
        return min(base_timeout * 3, 10800)  # 최대 3시간
    elif device == "mps":
        # MPS (Metal)는 약간의 여유 필요
        return int(base_timeout * 1.2)
    else:
        # CUDA는 가장 빠름
        return base_timeout
```

## 기존 코드 vs 개선 코드

### Before (파일 크기 기반)

```python
# 문제: 같은 11MB라도 오디오 길이가 다름
file_size_mb = os.path.getsize(audio_path) / (1024 * 1024)
timeout_seconds = int(600 + (file_size_mb * 36))  # 10MB당 6분
```

### After (오디오 길이 기반)

```python
# 해결: 실제 오디오 길이로 정확한 타임아웃
duration = librosa.get_duration(path=audio_path)
timeout_seconds = int(duration * 3 + 300)  # 3배 + 5분
```

## 체크리스트

- [ ] librosa.get_duration으로 정확한 길이 측정
- [ ] 파일 크기 fallback 포함 (librosa 실패 시)
- [ ] 최소/최대 타임아웃 범위 설정
- [ ] 디바이스별 조정 고려 (CPU/MPS/CUDA)
- [ ] 진행 상황 로깅 추가

## 의존성

```bash
pip install librosa
```
