# science_sim

중학교 과학 실험 시뮬레이션 모음입니다. 각 실험은 `experiments/` 아래 주제별 폴더에 있고, `index.html` 을 브라우저로 열면 바로 실행됩니다.

## 실험 목록

| 주제 | 단원 | 열기 |
|---|---|---|
| 별까지의 거리 (연주 시차·등급) | 별과 우주 | [열기](experiments/star-distance/index.html) |
| 전기 회로 (옴의 법칙·직렬·병렬) | 전기와 자기 | [열기](experiments/electric-circuit/index.html) |
| 바다의 층과 해류 | 수권과 해수의 순환 | [열기](experiments/ocean-layers-and-currents/index.html) |
| 등속 운동과 자유 낙하 | 운동과 에너지 | [열기](experiments/motion-and-free-fall/index.html) |
| 체세포 분열과 생식세포 분열 | 생식과 유전 | [열기](experiments/cell-division/index.html) |
| 복사 평형과 온실 효과 | 날씨와 기후변화 | [열기](experiments/greenhouse-effect/index.html) |
| 기압·전선과 날씨 | 날씨와 기후변화 | [열기](experiments/pressure-and-fronts/index.html) |
| 상대 습도와 구름 생성 | 날씨와 기후변화 | [열기](experiments/humidity-and-clouds/index.html) |
| 일과 역학적 에너지 | 운동과 에너지 | [열기](experiments/work-and-mechanical-energy/index.html) |
| 멘델 유전 | 생식과 유전 | [열기](experiments/mendelian-genetics/index.html) |

## 새 실험 만들기 (Claude Code)

```
/new-experiment 빛의 굴절
```

조사(researcher) → 제작(builder) → 검증(verifier) 에이전트가 차례로 일하고, 결과가 `experiments/<주제>/` 폴더에 저장되어 업로드됩니다.
