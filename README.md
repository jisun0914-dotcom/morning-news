# 📰 오늘의 아침뉴스

날씨 · 경제 · 미국증시 · 금리 위주의 1~2분 아침 뉴스 브리핑입니다.
매일 새벽 GitHub Pages에 오늘의 음원과 메타 JSON이 갱신됩니다.

- 페이지: https://jisun0914-dotcom.github.io/morning-news/
- 메타: https://jisun0914-dotcom.github.io/morning-news/today.json
- 오늘 음원: `news-YYYY-MM-DD.mp3` (24kHz mono MP3)
- 대본: `script-YYYY-MM-DD.txt`

## today.json

```json
{
  "date": "2026-12-29",
  "title": "2026-12-29 오늘의 아침뉴스",
  "summary": "한 줄 요약",
  "audioUrl": "https://jisun0914-dotcom.github.io/morning-news/news-2026-12-29.mp3",
  "durationSec": 120,
  "topics": ["날씨", "미국증시", "금리", "경제"]
}
```

## 소비처

- 아침나무 기상송 8번째 `morning_news` (`📰 오늘의 아침뉴스`) 미리듣기 — `today.json`을 `cache: 'no-store'`로 읽어 `audioUrl || audio` 재생
- Android 알람 앱 v1.9.0 — `today.json` → `filesDir/alarm_cache/morning_news_latest.mp3` 프리페치 후 알람 재생
- 매일 05:50 자동 업데이트: `scheduled-actions/📰-오늘의-아침뉴스-오디오/action.md`
