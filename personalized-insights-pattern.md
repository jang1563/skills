# 개인화 인사이트 패턴

## 개요
사용자 데이터를 분석하여 개인화된 인사이트와 격려 메시지를 생성하는 패턴입니다. 게이미피케이션 요소로 사용자 참여도를 높입니다.

## 사용 사례
- QT/묵상 앱 통계
- 운동 앱 성과 분석
- 학습 앱 진도 리포트
- 습관 추적 앱

## 구현 구조

```
통계 데이터 수집
      ↓
조건별 인사이트 생성
      ↓
우선순위 정렬 및 제한
      ↓
UI 컴포넌트 렌더링
```

## 1. 인사이트 타입 정의

```typescript
interface InsightItem {
  icon: string;           // 아이콘 이름
  iconColor: string;      // 아이콘 색상
  title: string;          // 인사이트 제목
  description: string;    // 설명 메시지
  highlight?: string;     // 강조 배지 (숫자, %)
  priority?: number;      // 표시 우선순위
}
```

## 2. 인사이트 생성 로직

```typescript
function generateInsights(stats: UserStats): InsightItem[] {
  const items: InsightItem[] = [];

  // 1. 최적 활동 시간대 분석
  if (stats.timeDistribution?.length > 0) {
    const peakHour = stats.timeDistribution.reduce((max, curr) =>
      curr.count > max.count ? curr : max
    );

    if (peakHour.count > 0) {
      const timeLabel = getTimeLabel(peakHour.hour);
      items.push({
        icon: 'sunny-outline',
        iconColor: '#F59E0B',
        title: '최적의 활동 시간',
        description: `주로 ${timeLabel}에 활동하시네요! 이 시간대가 잘 맞는 것 같아요.`,
        highlight: timeLabel,
        priority: 1,
      });
    }
  }

  // 2. 연속 기록(스트릭) 격려
  const { currentStreak, longestStreak } = stats.streaks;
  if (currentStreak >= 7) {
    items.push({
      icon: 'flame',
      iconColor: '#EF4444',
      title: '놀라운 연속 기록!',
      description: `${currentStreak}일 연속 진행 중! 꾸준함이 대단합니다.`,
      highlight: `${currentStreak}일`,
      priority: 2,
    });
  } else if (currentStreak >= 3) {
    items.push({
      icon: 'flame',
      iconColor: '#F59E0B',
      title: '잘하고 계세요!',
      description: `${currentStreak}일 연속 이어가고 있어요. 일주일까지 화이팅!`,
      highlight: `${currentStreak}일`,
      priority: 3,
    });
  } else if (longestStreak > 0 && currentStreak === 0) {
    items.push({
      icon: 'trophy-outline',
      iconColor: '#8B5CF6',
      title: '다시 시작해요',
      description: `최장 기록 ${longestStreak}일에 도전해보세요!`,
      highlight: `${longestStreak}일`,
      priority: 4,
    });
  }

  // 3. 월간 성장 비교
  if (stats.thisMonth && stats.lastMonth) {
    const growth = stats.thisMonth.count - stats.lastMonth.count;
    const growthPercent = stats.lastMonth.count > 0
      ? Math.round((growth / stats.lastMonth.count) * 100)
      : 0;

    if (growth > 0) {
      items.push({
        icon: 'trending-up',
        iconColor: '#10B981',
        title: '성장 중!',
        description: `지난 달보다 ${growthPercent}% 증가했어요!`,
        highlight: `+${growthPercent}%`,
        priority: 5,
      });
    } else if (growth < 0) {
      items.push({
        icon: 'heart-outline',
        iconColor: '#EC4899',
        title: '힘내세요',
        description: '이번 달 조금 바쁘셨나봐요. 천천히 다시 시작해봐요.',
        priority: 6,
      });
    }
  }

  // 4. 마일스톤 달성
  const totalHours = Math.floor(stats.totalMinutes / 60);
  const milestones = [
    { hours: 100, icon: 'star', color: '#F59E0B', title: '100시간 달성!' },
    { hours: 50, icon: 'star-outline', color: '#6366F1', title: '50시간 돌파!' },
    { hours: 10, icon: 'ribbon-outline', color: '#10B981', title: '10시간 달성!' },
  ];

  for (const milestone of milestones) {
    if (totalHours >= milestone.hours) {
      items.push({
        icon: milestone.icon,
        iconColor: milestone.color,
        title: milestone.title,
        description: `총 ${totalHours}시간 활동하셨어요!`,
        highlight: `${totalHours}시간`,
        priority: 7,
      });
      break; // 가장 높은 마일스톤만 표시
    }
  }

  // 5. 완료율 분석
  if (stats.thisMonth) {
    const completionRate = Math.round(
      (stats.thisMonth.completedDays / stats.thisMonth.totalDays) * 100
    );

    if (completionRate >= 80) {
      items.push({
        icon: 'checkmark-circle',
        iconColor: '#10B981',
        title: '이번 달 완주 도전!',
        description: `${completionRate}% 달성! 끝까지 화이팅!`,
        highlight: `${completionRate}%`,
        priority: 8,
      });
    }
  }

  // 우선순위 정렬 및 최대 개수 제한
  return items
    .sort((a, b) => (a.priority || 99) - (b.priority || 99))
    .slice(0, 4);
}
```

## 3. 시간대 라벨 헬퍼

```typescript
function getTimeLabel(hour: number): string {
  if (hour >= 5 && hour < 9) return '이른 아침';
  if (hour >= 9 && hour < 12) return '오전';
  if (hour >= 12 && hour < 14) return '점심 시간';
  if (hour >= 14 && hour < 18) return '오후';
  if (hour >= 18 && hour < 21) return '저녁';
  if (hour >= 21 || hour < 5) return '밤';
  return '아침';
}
```

## 4. UI 컴포넌트

```typescript
// src/components/Insights.tsx

import React, { useMemo } from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { Ionicons } from '@expo/vector-icons';
import { useThemeColors } from '@/src/stores/theme';

interface InsightsProps {
  stats: UserStats;
}

export function Insights({ stats }: InsightsProps) {
  const themeColors = useThemeColors();
  const insights = useMemo(() => generateInsights(stats), [stats]);

  if (insights.length === 0) return null;

  return (
    <View style={[styles.container, { backgroundColor: themeColors.surface }]}>
      {/* 헤더 */}
      <View style={styles.header}>
        <Ionicons name="bulb-outline" size={20} color={themeColors.primary} />
        <Text style={[styles.title, { color: themeColors.text }]}>
          나의 인사이트
        </Text>
      </View>

      {/* 인사이트 목록 */}
      <View style={styles.list}>
        {insights.map((insight, index) => (
          <View
            key={index}
            style={[
              styles.item,
              index < insights.length - 1 && {
                borderBottomWidth: 1,
                borderBottomColor: themeColors.divider,
              },
            ]}
          >
            {/* 아이콘 */}
            <View
              style={[
                styles.iconBox,
                { backgroundColor: insight.iconColor + '20' },
              ]}
            >
              <Ionicons
                name={insight.icon as any}
                size={20}
                color={insight.iconColor}
              />
            </View>

            {/* 내용 */}
            <View style={styles.content}>
              <View style={styles.titleRow}>
                <Text style={[styles.itemTitle, { color: themeColors.text }]}>
                  {insight.title}
                </Text>
                {insight.highlight && (
                  <Text
                    style={[
                      styles.badge,
                      {
                        backgroundColor: insight.iconColor + '20',
                        color: insight.iconColor,
                      },
                    ]}
                  >
                    {insight.highlight}
                  </Text>
                )}
              </View>
              <Text style={[styles.description, { color: themeColors.textSecondary }]}>
                {insight.description}
              </Text>
            </View>
          </View>
        ))}
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    borderRadius: 16,
    padding: 20,
    marginBottom: 16,
  },
  header: {
    flexDirection: 'row',
    alignItems: 'center',
    gap: 8,
    marginBottom: 16,
  },
  title: {
    fontSize: 18,
    fontWeight: '600',
  },
  list: {
    gap: 0,
  },
  item: {
    flexDirection: 'row',
    paddingVertical: 12,
    gap: 12,
  },
  iconBox: {
    width: 40,
    height: 40,
    borderRadius: 12,
    alignItems: 'center',
    justifyContent: 'center',
  },
  content: {
    flex: 1,
  },
  titleRow: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'space-between',
    marginBottom: 4,
  },
  itemTitle: {
    fontSize: 15,
    fontWeight: '600',
  },
  badge: {
    fontSize: 12,
    fontWeight: '600',
    paddingHorizontal: 8,
    paddingVertical: 2,
    borderRadius: 10,
    overflow: 'hidden',
  },
  description: {
    fontSize: 13,
    lineHeight: 18,
  },
});
```

## 인사이트 아이디어 모음

### 긍정적 피드백
- 연속 기록 달성
- 성장률 증가
- 마일스톤 달성
- 완료율 높음
- 꾸준한 시간대

### 격려/동기부여
- 스트릭 끊김 후 재시작 유도
- 성장률 감소 시 응원
- 목표 달성까지 남은 양

### 재미있는 인사이트
- 가장 활발한 요일
- 가장 많이 사용한 카테고리
- 독특한 패턴 발견

## 메시지 톤 가이드

1. **격려와 응원**: "대단해요!", "화이팅!", "잘하고 계세요!"
2. **구체적 수치**: 숫자와 퍼센트 활용
3. **행동 유도**: "다시 도전해보세요", "끝까지 화이팅"
4. **개인화**: "당신의", "나의" 등 소유격 사용

## 관련 파일 예시

- [QTInsights.tsx](../projects/qt-app/app/src/components/QTInsights.tsx)
- [statistics.ts](../projects/qt-app/app/src/services/statistics.ts)
