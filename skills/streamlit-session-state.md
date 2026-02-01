# Streamlit Session State Patterns

Streamlit에서 session_state를 안전하게 사용하는 패턴입니다.

## 핵심 문제

```python
# 이 코드는 AttributeError를 발생시킴!
if st.session_state.my_key:
    do_something()

# AttributeError: st.session_state has no attribute "my_key"
```

## 해결 패턴

### 1. 안전한 접근 방법

```python
import streamlit as st

# 방법 1: 'in' 키워드 사용 (권장)
if 'my_key' in st.session_state and st.session_state.my_key:
    do_something()

# 방법 2: get() 메서드 사용
value = st.session_state.get('my_key', default_value)

# 방법 3: 초기화 후 사용
if 'my_key' not in st.session_state:
    st.session_state.my_key = default_value
```

### 2. 초기화 패턴

```python
def init_session_state():
    """앱 시작 시 session_state 초기화"""
    defaults = {
        'first_visit': True,
        'analysis_history': [],
        'current_result': None,
        'user_preferences': {},
        'team_profiles': {},
    }

    for key, default in defaults.items():
        if key not in st.session_state:
            st.session_state[key] = default

# 앱 시작 시 호출
init_session_state()
```

### 3. 온보딩 가이드 패턴

```python
# 첫 방문 체크 및 온보딩
if 'first_visit' not in st.session_state:
    st.session_state.first_visit = True

if st.session_state.first_visit:
    with st.expander("🎉 처음 오셨나요? 시작 가이드", expanded=True):
        st.markdown("""
        ### 3단계로 시작하세요!
        1️⃣ 파일 업로드
        2️⃣ 옵션 선택
        3️⃣ 분석 시작
        """)
        if st.button("알겠어요, 시작할게요!"):
            st.session_state.first_visit = False
            st.rerun()
```

### 4. 히스토리 관리 패턴

```python
from datetime import datetime

# 히스토리 초기화
if 'analysis_history' not in st.session_state:
    st.session_state.analysis_history = []

# 분석 완료 후 히스토리에 추가
def save_to_history(result: dict, title: str):
    st.session_state.analysis_history.append({
        'timestamp': datetime.now(),
        'title': title,
        'result': result,
    })
    # 최대 10개만 유지
    if len(st.session_state.analysis_history) > 10:
        st.session_state.analysis_history = st.session_state.analysis_history[-10:]

# 사이드바에 히스토리 표시
def show_history_sidebar():
    if st.session_state.analysis_history:
        st.sidebar.markdown("### 📋 최근 분석")
        for i, record in enumerate(reversed(st.session_state.analysis_history[-5:])):
            time_str = record['timestamp'].strftime("%H:%M")
            st.sidebar.caption(f"{time_str} - {record['title']}")
```

### 5. 콜백에서 session_state 사용

```python
# 버튼 콜백에서 상태 업데이트
def on_analyze_click():
    st.session_state.analyzing = True
    st.session_state.current_step = 1

st.button("분석 시작", on_click=on_analyze_click)

# 콜백 후 상태 확인
if st.session_state.get('analyzing', False):
    show_analysis_progress()
```

### 6. 팀/프로필 관리 패턴

```python
# 팀원 프로필 저장
if 'team_profiles' not in st.session_state:
    st.session_state.team_profiles = {}

def add_team_member(name: str, result: dict):
    st.session_state.team_profiles[name] = {
        'added_at': datetime.now(),
        'vocal_type': result.get('type'),
        'scores': result.get('scores'),
    }

def remove_team_member(name: str):
    if name in st.session_state.team_profiles:
        del st.session_state.team_profiles[name]

# UI에서 사용
if st.session_state.team_profiles:
    st.subheader("팀원 목록")
    for name, profile in st.session_state.team_profiles.items():
        col1, col2 = st.columns([3, 1])
        col1.write(f"{name}: {profile['vocal_type']}")
        if col2.button("삭제", key=f"del_{name}"):
            remove_team_member(name)
            st.rerun()
```

## 안티패턴

```python
# ❌ 잘못된 방법
if st.session_state.result:  # AttributeError!
    show_result()

# ❌ 초기화 없이 직접 접근
st.session_state.counter += 1  # AttributeError!

# ✅ 올바른 방법
if 'result' in st.session_state and st.session_state.result:
    show_result()

if 'counter' not in st.session_state:
    st.session_state.counter = 0
st.session_state.counter += 1
```

## 체크리스트

- [ ] 앱 시작 시 필요한 키 초기화
- [ ] 접근 전 `in` 키워드로 존재 확인
- [ ] None/빈 값 체크 함께 수행
- [ ] 콜백에서 상태 변경 시 `st.rerun()` 고려
- [ ] 히스토리는 개수 제한 설정

## 디버깅 팁

```python
# 현재 session_state 전체 확인
st.write(dict(st.session_state))

# 특정 키만 확인
st.write(f"first_visit: {st.session_state.get('first_visit', 'NOT SET')}")
```
