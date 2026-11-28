# 해링턴 플레이스 용산 리버뷰 · 계약 현황

효창공원앞역 인근 **해링턴 플레이스 용산 리버뷰**(공공지원민간임대, 현장코드 `26065Z`)의 계약 현황을 30분 간격으로 확인해 보여 주는 정적 페이지입니다.

- 사이트: https://hammotto.github.io/yongsan-riverview/
- 인포그래픽 원본: [`infographic.png`](infographic.png)
- 요약 데이터: [`status.json`](status.json)

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 현황 페이지 (반응형) |
| `status.json` | 최신 요약 수치·변동 호실·등록 호실 목록 |
| `infographic.png` | 동별·호실별 배치 인포그래픽 |
| `.nojekyll` | GitHub Pages Jekyll 처리 비활성화 |

## 갱신 방법

`/workspace/update_web.py` 가 인포그래픽 렌더 → `status.json`·`index.html` 생성 → commit/push 를 한 번에 처리합니다.

```bash
python3 /workspace/update_web.py '{"101":[...],"102":[...],"103":[...],"104":[...]}' '2026.11.28 14:36 기준'
```

`--no-push`, `--no-render`, `--dry-run` 옵션 사용 가능.

## 판별 기준

하자이걸로(26065Z)에서 동을 선택했을 때 **선택 가능한 호수 = 계약 완료**, **선택창에 없는 호수 = 계약 예정(가능)**입니다. 전체 988세대 중 SH선매입·공공임대 353세대를 제외한 공공지원민간임대 635세대를 집계합니다.

출처: 하자이걸로 현장 26065Z, 당첨자·예비당첨자 발표(2026-11-17), 모집공고(2026-11-03).
