# Skills Collection

Claude Code에서 재사용 가능한 개발 패턴과 템플릿 모음입니다.

## 스킬 목록

### React Native / Mobile

| 스킬 | 설명 | 사용 사례 |
|------|------|----------|
| [react-native-feature-template](react-native-feature-template.md) | RN 기능 구현 템플릿 | 북마크, CRUD |
| [tappable-text-pattern](tappable-text-pattern.md) | 탭 가능한 텍스트 | 용어 사전, 번역 |
| [personalized-insights-pattern](personalized-insights-pattern.md) | 개인화 인사이트 | 통계, 리포트 |

### Python / Backend

| 스킬 | 설명 | 사용 사례 |
|------|------|----------|
| [korean-pdf-fpdf2](korean-pdf-fpdf2.md) | fpdf2로 한글 PDF 생성 | 리포트, 문서 |
| [audio-timeout-calculation](audio-timeout-calculation.md) | 오디오 처리 타임아웃 | Demucs, Spleeter |
| [streamlit-session-state](streamlit-session-state.md) | Streamlit 상태 관리 | 웹앱 세션 |
| [python-e2e-test-template](python-e2e-test-template.md) | E2E 테스트 구조 | 통합 테스트 |

## 스킬 구조

각 스킬 파일은 다음을 포함합니다:
- **핵심 문제**: 해결하려는 문제
- **해결 패턴**: 코드 예시
- **체크리스트**: 구현 시 확인사항

## 사용법

Claude Code에서 새로운 기능을 구현할 때 관련 스킬 파일을 참조:

```
"북마크 기능을 추가해줘. skills/react-native-feature-template.md 패턴을 따라서"
"PDF 생성 추가해줘. skills/korean-pdf-fpdf2.md 참고해서"
```

## 최근 추가 (2026-01-31)

- `korean-pdf-fpdf2.md` - Worship Vocal AI 프로젝트
- `audio-timeout-calculation.md` - Demucs 타임아웃 개선
- `streamlit-session-state.md` - 세션 관리 패턴
- `python-e2e-test-template.md` - E2E 테스트 템플릿

---

*마지막 업데이트: 2026-01-31*
