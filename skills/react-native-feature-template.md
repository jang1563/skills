# React Native 기능 구현 템플릿

## 개요
React Native/Expo 앱에서 새로운 기능을 추가할 때 사용하는 일관된 아키텍처 패턴입니다.

## 구현 순서

```
1. 서비스 레이어 (src/services/)
   ↓
2. Zustand 스토어 (src/stores/)
   ↓
3. UI 컴포넌트 (src/components/)
   ↓
4. 기존 화면 통합 (app/)
```

## 1. 서비스 레이어 템플릿

```typescript
// src/services/[feature-name].ts

import { supabase } from '@/src/lib/supabase';
import { appStorage } from '@/src/lib/storage';

// 타입 정의
export interface FeatureItem {
  id: string;
  user_id: string;
  // ... 필드들
  created_at: string;
}

// 로컬 스토리지 키
const STORAGE_KEY = 'user.[feature]';

// 로컬 데이터 가져오기
function getLocalData(): FeatureItem[] {
  try {
    const data = appStorage.getString(STORAGE_KEY);
    return data ? JSON.parse(data) : [];
  } catch {
    return [];
  }
}

// 로컬 데이터 저장
function saveLocalData(items: FeatureItem[]): void {
  appStorage.setString(STORAGE_KEY, JSON.stringify(items));
}

// CRUD 함수들
export async function addItem(data: Partial<FeatureItem>): Promise<FeatureItem | null> {
  try {
    const { data: { user } } = await supabase.auth.getUser();

    const item: FeatureItem = {
      id: `${Date.now()}-${Math.random().toString(36).substr(2, 9)}`,
      user_id: user?.id || 'local',
      ...data,
      created_at: new Date().toISOString(),
    };

    // 로컬 저장
    const items = getLocalData();
    items.unshift(item);
    saveLocalData(items);

    // TODO: Supabase 동기화

    return item;
  } catch (error) {
    console.error('[Feature] Add error:', error);
    return null;
  }
}

export async function getItems(limit = 50): Promise<FeatureItem[]> {
  try {
    return getLocalData().slice(0, limit);
  } catch (error) {
    console.error('[Feature] Get error:', error);
    return [];
  }
}

export async function removeItem(id: string): Promise<boolean> {
  try {
    const items = getLocalData();
    saveLocalData(items.filter(item => item.id !== id));
    return true;
  } catch (error) {
    console.error('[Feature] Remove error:', error);
    return false;
  }
}
```

## 2. Zustand 스토어 템플릿

```typescript
// src/stores/[feature-name].ts

import { create } from 'zustand';
import {
  getItems,
  addItem,
  removeItem,
  type FeatureItem,
} from '@/src/services/[feature-name]';

interface FeatureState {
  // 데이터
  items: FeatureItem[];
  isLoading: boolean;

  // 액션
  loadAll: () => Promise<void>;
  add: (data: Partial<FeatureItem>) => Promise<FeatureItem | null>;
  remove: (id: string) => Promise<boolean>;
}

export const useFeatureStore = create<FeatureState>((set, get) => ({
  items: [],
  isLoading: false,

  loadAll: async () => {
    set({ isLoading: true });
    try {
      const items = await getItems();
      set({ items, isLoading: false });
    } catch (error) {
      console.error('[FeatureStore] Load error:', error);
      set({ isLoading: false });
    }
  },

  add: async (data) => {
    const item = await addItem(data);
    if (item) {
      set(state => ({ items: [item, ...state.items] }));
    }
    return item;
  },

  remove: async (id) => {
    const success = await removeItem(id);
    if (success) {
      set(state => ({ items: state.items.filter(i => i.id !== id) }));
    }
    return success;
  },
}));
```

## 3. UI 컴포넌트 템플릿

```typescript
// src/components/FeatureComponent.tsx

import React, { useState, useEffect } from 'react';
import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';
import { Ionicons } from '@expo/vector-icons';
import { useThemeColors } from '@/src/stores/theme';
import { useFeatureStore } from '@/src/stores/[feature-name]';

interface FeatureComponentProps {
  // props
}

export function FeatureComponent({ }: FeatureComponentProps) {
  const themeColors = useThemeColors();
  const { items, loadAll, add, remove } = useFeatureStore();

  useEffect(() => {
    loadAll();
  }, []);

  return (
    <View style={[styles.container, { backgroundColor: themeColors.surface }]}>
      {/* UI 구현 */}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    // 스타일
  },
});
```

## 4. 화면 통합 체크리스트

- [ ] 설정 화면에 메뉴 추가 (`app/(tabs)/settings.tsx`)
- [ ] 전용 화면 생성 (`app/[feature].tsx`)
- [ ] 라우트 파라미터 처리 (`useLocalSearchParams`)
- [ ] 접근성 레이블 추가

## 사용 예시

북마크 기능 구현:
1. `src/services/highlights.ts` - 북마크 CRUD
2. `src/stores/bookmark.ts` - 상태 관리
3. `src/components/BilingualPassage.tsx` - 북마크 버튼
4. `app/bookmarks.tsx` - 북마크 목록 화면

## 관련 파일 예시

- 서비스: [highlights.ts](../projects/qt-app/app/src/services/highlights.ts)
- 스토어: [bookmark.ts](../projects/qt-app/app/src/stores/bookmark.ts)
