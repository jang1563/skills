# 탭 가능한 텍스트 패턴

## 개요
텍스트 내 특정 단어/용어를 강조하고 탭하면 추가 정보(정의, 링크 등)를 표시하는 패턴입니다.

## 사용 사례
- 성경 용어 사전
- 기술 문서 용어 설명
- 교육 앱 단어 학습
- 번역 앱 단어별 번역

## 구현 구조

```
1. 용어 사전 (services/dictionary.ts)
   ↓
2. 텍스트 파서 (세그먼트 분리)
   ↓
3. 탭 가능한 텍스트 컴포넌트
   ↓
4. 정의 모달
```

## 1. 용어 사전 서비스

```typescript
// src/services/dictionary.ts

export interface WordDefinition {
  word: string;
  language: string;
  definition: string;
  pronunciation?: string;
  original?: string;      // 원어
  examples?: string[];
  relatedWords?: string[];
}

// 용어 데이터
const TERMS: Record<string, WordDefinition> = {
  '예시단어': {
    word: '예시단어',
    language: 'ko',
    definition: '이것은 예시 정의입니다.',
    pronunciation: '예시 발음',
  },
  // ... 더 많은 용어
};

// 단어 정의 검색
export function lookupWord(word: string): WordDefinition | null {
  const normalized = word.toLowerCase().trim();
  return TERMS[normalized] || null;
}

// 정의 가능한 단어인지 확인
export function isDefinable(word: string): boolean {
  return lookupWord(word) !== null;
}

// 텍스트에서 정의 가능한 단어 목록 추출
export function findDefinableWords(text: string): string[] {
  const terms = Object.keys(TERMS);
  return terms.filter(term => text.includes(term));
}
```

## 2. 텍스트 파서

```typescript
// 텍스트 세그먼트 타입
interface TextSegment {
  text: string;
  isTerm: boolean;
  termKey?: string;
}

// 텍스트를 세그먼트로 분리
function parseTextIntoSegments(
  text: string,
  terms: string[]
): TextSegment[] {
  const segments: TextSegment[] = [];

  // 긴 용어부터 매칭 (겹침 방지)
  const sortedTerms = [...terms].sort((a, b) => b.length - a.length);
  const pattern = new RegExp(`(${sortedTerms.join('|')})`, 'gi');

  let lastIndex = 0;
  let match;

  while ((match = pattern.exec(text)) !== null) {
    // 매칭 전 일반 텍스트
    if (match.index > lastIndex) {
      segments.push({
        text: text.slice(lastIndex, match.index),
        isTerm: false,
      });
    }

    // 매칭된 용어
    segments.push({
      text: match[0],
      isTerm: true,
      termKey: match[0],
    });

    lastIndex = match.index + match[0].length;
  }

  // 남은 텍스트
  if (lastIndex < text.length) {
    segments.push({
      text: text.slice(lastIndex),
      isTerm: false,
    });
  }

  return segments;
}
```

## 3. 탭 가능한 텍스트 컴포넌트

```typescript
// src/components/TappableText.tsx

import React, { useState, useMemo } from 'react';
import { Text, StyleSheet, TextStyle } from 'react-native';
import { useThemeColors } from '@/src/stores/theme';
import { lookupWord, type WordDefinition } from '@/src/services/dictionary';
import { DefinitionModal } from './DefinitionModal';

interface TappableTextProps {
  text: string;
  style?: TextStyle;
  terms: string[];  // 강조할 용어 목록
}

export function TappableText({ text, style, terms }: TappableTextProps) {
  const themeColors = useThemeColors();
  const [selectedDef, setSelectedDef] = useState<WordDefinition | null>(null);
  const [modalVisible, setModalVisible] = useState(false);

  const segments = useMemo(
    () => parseTextIntoSegments(text, terms),
    [text, terms]
  );

  const handleTermPress = (term: string) => {
    const definition = lookupWord(term);
    if (definition) {
      setSelectedDef(definition);
      setModalVisible(true);
    }
  };

  return (
    <>
      <Text style={style}>
        {segments.map((segment, index) => {
          if (segment.isTerm && segment.termKey) {
            return (
              <Text
                key={index}
                style={[
                  styles.term,
                  {
                    color: themeColors.primary,
                    backgroundColor: themeColors.primaryLight + '30',
                  },
                ]}
                onPress={() => handleTermPress(segment.termKey!)}
                accessibilityLabel={`${segment.text}, 탭하여 뜻 보기`}
                accessibilityRole="button"
              >
                {segment.text}
              </Text>
            );
          }
          return <Text key={index}>{segment.text}</Text>;
        })}
      </Text>

      <DefinitionModal
        visible={modalVisible}
        onClose={() => setModalVisible(false)}
        definition={selectedDef}
      />
    </>
  );
}

const styles = StyleSheet.create({
  term: {
    fontWeight: '600',
    borderRadius: 4,
    paddingHorizontal: 2,
  },
});
```

## 4. 정의 모달 컴포넌트

```typescript
// src/components/DefinitionModal.tsx

import React from 'react';
import {
  Modal,
  View,
  Text,
  TouchableOpacity,
  TouchableWithoutFeedback,
  ScrollView,
  StyleSheet,
} from 'react-native';
import { Ionicons } from '@expo/vector-icons';
import { useThemeColors } from '@/src/stores/theme';
import type { WordDefinition } from '@/src/services/dictionary';

interface DefinitionModalProps {
  visible: boolean;
  onClose: () => void;
  definition: WordDefinition | null;
}

export function DefinitionModal({
  visible,
  onClose,
  definition,
}: DefinitionModalProps) {
  const themeColors = useThemeColors();

  if (!definition) return null;

  return (
    <Modal
      visible={visible}
      transparent
      animationType="fade"
      onRequestClose={onClose}
    >
      <TouchableWithoutFeedback onPress={onClose}>
        <View style={styles.overlay}>
          <TouchableWithoutFeedback>
            <View style={[styles.container, { backgroundColor: themeColors.surface }]}>
              {/* 헤더 */}
              <View style={styles.header}>
                <Text style={[styles.word, { color: themeColors.text }]}>
                  {definition.word}
                </Text>
                <TouchableOpacity onPress={onClose}>
                  <Ionicons name="close" size={24} color={themeColors.textSecondary} />
                </TouchableOpacity>
              </View>

              <ScrollView>
                {/* 정의 */}
                <Text style={[styles.definition, { color: themeColors.text }]}>
                  {definition.definition}
                </Text>

                {/* 발음 */}
                {definition.pronunciation && (
                  <Text style={[styles.pronunciation, { color: themeColors.textSecondary }]}>
                    발음: {definition.pronunciation}
                  </Text>
                )}

                {/* 원어 */}
                {definition.original && (
                  <View style={[styles.originalBox, { backgroundColor: themeColors.background }]}>
                    <Text style={[styles.originalText, { color: themeColors.text }]}>
                      {definition.original}
                    </Text>
                  </View>
                )}

                {/* 예문 */}
                {definition.examples?.map((ex, i) => (
                  <Text key={i} style={[styles.example, { color: themeColors.textSecondary }]}>
                    • {ex}
                  </Text>
                ))}
              </ScrollView>
            </View>
          </TouchableWithoutFeedback>
        </View>
      </TouchableWithoutFeedback>
    </Modal>
  );
}

const styles = StyleSheet.create({
  overlay: {
    flex: 1,
    backgroundColor: 'rgba(0,0,0,0.5)',
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
  },
  container: {
    width: '100%',
    maxWidth: 400,
    maxHeight: '80%',
    borderRadius: 20,
    padding: 20,
  },
  header: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginBottom: 16,
  },
  word: {
    fontSize: 24,
    fontWeight: '700',
  },
  definition: {
    fontSize: 16,
    lineHeight: 24,
    marginBottom: 16,
  },
  pronunciation: {
    fontSize: 14,
    marginBottom: 12,
  },
  originalBox: {
    padding: 16,
    borderRadius: 12,
    marginBottom: 16,
  },
  originalText: {
    fontSize: 20,
    fontWeight: '500',
  },
  example: {
    fontSize: 14,
    lineHeight: 22,
    marginBottom: 4,
  },
});
```

## 사용 예시

```tsx
import { TappableText } from '@/src/components/TappableText';

const BIBLE_TERMS = ['하나님', '예수', '그리스도', '복음', '은혜'];

function BiblePassage({ text }) {
  return (
    <TappableText
      text={text}
      terms={BIBLE_TERMS}
      style={{ fontSize: 16, lineHeight: 26 }}
    />
  );
}
```

## 성능 최적화

1. **useMemo로 파싱 결과 캐싱** - 텍스트가 변경될 때만 재파싱
2. **긴 용어부터 매칭** - 겹침 문제 방지
3. **정규식 한 번 실행** - 각 용어별로 반복하지 않음

## 접근성

- `accessibilityLabel`: 용어와 동작 설명
- `accessibilityRole="button"`: 탭 가능함을 명시
- `accessibilityHint`: 추가 안내 (선택적)

## 관련 파일 예시

- [dictionary.ts](../projects/qt-app/app/src/services/dictionary.ts)
- [TappablePassageText.tsx](../projects/qt-app/app/src/components/TappablePassageText.tsx)
- [WordDefinitionModal.tsx](../projects/qt-app/app/src/components/WordDefinitionModal.tsx)
