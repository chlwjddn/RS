# H4 후보 생성: 순위 투표 소스 15개

H4 후보(유저당 220개)는 `claude/handoff/cache/w*.npz` 의 `cand` 이다. 이 캐시는
`claude/handoff/src/build_cache.py` 가 `solve2.OPT["krr"]=True` 로 켠 상태에서
`solve2.build_features(sequences, NI, s, 220, sessions=True, chronology=True)` 를 호출해 만든다.
투표 소스는 기본 recipe 9개 + 세션 이웃 4개 + KRR 2개 = 15개.

- `rebuild/h4fix/src/solve.py` 는 handoff 의 `solve.py` 와 같은 파일이며 KRR 이 없다(이것으로 돌리면 13개).
- h4fix 에는 `solve2.py`·`krr.py`·`build_cache.py` 가 없고, handoff 캐시를 읽어 쓴다.

## 투표 방식 (`solve2.py` L182-190)

- 각 소스에서 본 아이템·콜드 아이템을 빼고 상위 200개를 뽑아, 순위 r(0부터)마다 `w/√(8+r)` 를 더한다.
- 최종 우선순위 = `voting + 0.035·best` (`best` = pop 을 뺀 투표 소스들의 `max 1/(5+r)`). 상위 220개가 후보.
- 실효 가중치: 기본 recipe(합 1.00) → 세션 4개 추가 시 기본에 ×0.78 → KRR 2개 추가 시 앞의 13개 전부에 ×0.84. 15개 합 = 1.000.

## 공통 쿼리 가중 (`solve2.py` L57-76)

- `age`: 가장 최근 아이템이 0
- `rate_scale = clip(1 + 0.24·(r − 유저평균), .35, 1.55)`
- `q_all` = 1
- `q_mid = rate_scale·exp(−age/50)`
- `q_relative = rate_scale·exp(−age/(0.22·len + 4))`
- `q_recent = exp(−age/14)`
- `high` 행렬 = `0.35 + 0.65·[r≥4]`

## 소스 목록

| # | 소스 | 계열 | 핵심 설정 | 원래 w | 실효 w | top-N | 코드 위치 |
|---|---|---|---|---|---|---|---|
| 1 | `ease100_mid` | EASE (eigh, dual 형태) | X=이진 implicit, λ=100, 쿼리 `q_mid`, 대각 보정 `pred/denom` | .30 | .1966 | 200 | `solve2.py` `build_features` 안 `ease()` L98, 호출 L112-114 |
| 2 | `ease25_relative` | EASE | λ=25, 쿼리 `q_relative` | .13 | .0852 | 200 | 위와 같음 |
| 3 | `ease100_all` | EASE | λ=100, 쿼리 = 전체 이력 균등 | .09 | .0590 | 200 | 위와 같음 |
| 4 | `ease_high40_mid` | EASE (고평점 가중) | 소스 = `high`, λ=40, 쿼리 `q_mid` | .07 | .0459 | 200 | L115 |
| 5 | `knn_high_mid` | 유저 kNN | 쿼리 `q_mid`, idf=1/√(6+pop), 정규화 √(6+‖s‖²), 이웃 35명, sim^1.5, 이웃의 `high` 로 집계 | .09 | .0590 | 200 | L118-128 |
| 6 | `knn_late_relative` | 유저 kNN | 쿼리 `q_relative`, 이웃 35명, sim^1.5, 이웃 쪽 `q_relative`(이력 후반 가중)로 집계 | .08 | .0524 | 200 | L131-132 |
| 7 | `seq_forward_recent` | 전이 | lag 1~21, 가중 1/√lag, 순방향 a→b, 쿼리 `q_recent`×pop^−.48, 출력 /pop^.26 | .12 | .0786 | 200 | L139-156 |
| 8 | `seq_sym_mid` | 전이 | 같은 lag, 대칭(T+Tᵀ), 쿼리 `q_mid`×pop^−.48, 출력 /pop^.45 | .10 | .0655 | 200 | L152-157 |
| 9 | `pop` | 인기도 | log1p(학습 등장 수), `best` 에서 제외 | .02 | .0131 | 200 | L85 |
| 10 | `session_dir20` | 세션 이웃 (방향) | 컷 직전 창 20 + 직후 9개, 컷 간격 5, 문서 상위 160, sim^1.75, 결과 implicit × exp(−k/9) | .055 | .0462 | 200 | `session_neighbors.py` `neighborhood_scores` L21-72 |
| 11 | `session_dir55` | 세션 이웃 (방향) | 창 55 + 직후 22개, 컷 간격 11 | .045 | .0378 | 200 | 위와 같음 |
| 12 | `session_sym20` | 세션 이웃 (무방향) | 구간 폭 20(간격 10), 문서 상위 100, sim^1.85, /(1+pop)^.25 | .065 | .0546 | 200 | L44-51, L71-74 |
| 13 | `session_sym55` | 세션 이웃 (무방향) | 구간 폭 55(간격 27) | .055 | .0462 | 200 | 위와 같음 |
| 14 | `krr10_hi` | KRR (prefix→다음 구간) | λ=10, prefix 비율 .3~.8, horizon .25, τ=14, base .25, idf=0, out_decay .6, 타깃 r≥4 | .09 | .0900 | 200 | `krr.py` `krr_scores`, 호출 `solve2.py` L171-175 |
| 15 | `krr10_all` | KRR | 위와 같고 타깃 = 전체 상호작용 | .07 | .0700 | 200 | 위와 같음 |

세션 이웃 4개의 공통 쿼리: `(6+pop)^−.33 · exp(−상대age) · (.65 + .35·[r≥4])`.

## 투표 밖 소스 (가중치 0, top-20 만 뽑힘)

EASE 의 다른 λ·쿼리 조합, `knn_*`·`rp3_*` 나머지, `seq_fast`, `positive_count`, `item_late_count`,
`session_dirhi*`, `krr30_*`, `krr100_*`.

파일 경로: `solve2.py`, `krr.py`, `session_neighbors.py`, `build_cache.py` 는 모두 `claude/handoff/src/` 에 있다.
줄 번호는 `solve2.py` 기준.
