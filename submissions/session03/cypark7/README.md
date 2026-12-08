\# Session 03 — Prefix cache는 언제, 얼마나 이득인가



\## Part B. "언제 이득인가" 곡선 (GPU)



공유 비율 0%, 50%, 75% 비교



RTX 4090 한 장에서 Qwen3-1.7B를 띄웠다. 입력은 총 2,048토큰으로 맞추고 그중 공통으로 쓰는 앞부분만 0, 1,024, 1,536토큰으로 바꿈. 출력은 128토큰으로 고정. 각 조건에서 캐시를 비운 뒤 동시성 16으로 요청 64개 보냈고 요청 오류는 세 조건 모두 0개임.



| 공유 비율 | 출력 처리량 (tokens/s) | TTFT p50 (ms) | TTFT p95 (ms) | 실측 캐시 적중률 | 과제식 상한 |

|---|---:|---:|---:|---:|---:|

| 0% | 1,066.63 | 424.68 | 745.16 | 0.00% | 0.00% |

| 50% | 683.86 | 310.53 | 7,129.21 | 47.66% | 49.22% |

| 75% | 1,999.50 | 179.21 | 275.60 | 71.48% | 73.83% |



!\[공유 비율별 출력 처리량과 TTFT p50](figures/s03\_share.png)



처리량 그래프에서 먼저 눈에 들어온 건 50% 지점이었음. 첫 토큰 시간은 중앙값 기준으로 424.68ms에서 310.53ms로 줄었는데 처리량은 1,067에서 684 tokens/s 로 떨어졌다. CSV에서 p95를 보면 50% 조건만 7.13초까지 올라갔다. 전체 실행 시간도 0%의 7.68초에서 50%의 11.98초로 늘었음. 대부분의 요청을 볼 때랑 배치 전체가 끝나는 시간을 볼 때 결과가 달라 보인 이유. 50% 조건에서 긴 지연이 왜 생겼는지는 이번 측정만으로 판단하긴 어려움.



75%에서는 0%보다 처리량이 1.87배 높았고 TTFT 중앙값은 58% 줄었음. 공통 prefix가 캐시에 있으면 첫 토큰 만들기 전에 그 부분을 다시 계산하는 시간을 아낄 수 있음. 이후 출력 토큰 만들 때는 캐시에 저장된 KV를 계속 읽는다. 그래서 prefill에서 아낀 시간만큼 전체 생성이 빨라지지는 않음.



캐시 적중률도 확인해봤는데 첫 요청만 miss이고 나머지 63개가 공통 prefix를 전부 재사용한다고 계산하면 50%와 75% 조건의 상한은 각각 49.22%, 73.83%다. 실제로는 47.66%, 71.48%로 둘 다 조금 낮았다. 동시성 16으로 보냈기 때문에 처음 들어온 요청 중에서 일부는 공통 prefix가 캐시에 들어가기 전에 조회했을 수 있다.



\### 실행 명령



&#x20;   bash common/launch.sh baseline

&#x20;   for SHARE in 0 1024 1536; do

&#x20;     SUFFIX=$((2048 - SHARE))

&#x20;     python3 common/loadgen.py --num 64 --concurrency 16 \\

&#x20;       --shared-prefix-len "$SHARE" --input-len "$SUFFIX" \\

&#x20;       --output-len 128 --flush --tag "share$SHARE" --out results/s03\_share.csv

&#x20;   done

&#x20;   bash common/stop.sh



&#x20;   python3 common/plot.py results/s03\_share.csv --x sharing\_ratio \\

&#x20;     --y output\_tok\_per\_s,ttft\_ms\_p50 --out figures/s03\_share.png



\- \[원본 CSV](results/s03\_share.csv)

\- \[실행 환경](logs/env.txt)

\- \[서버 로그](logs/server\_baseline.log)



\## Part D. 코드 리딩



1\. \*\*기본 설정\*\*  

registry.py에서 기본 분기부터 따라가봤더니 실험에 쓴 SGLang 0.5.23 기준으로 Qwen3-1.7B는 146번 줄의 return create_unified_radix_cache(ctx)로 가서 UnifiedRadixCache를 씀


2\. \*\*`--disable-radix-cache`를 준 경우\*\*  

옵션을 주면 91번줄 분기로 들어가는데 99번 줄을 보면 여기서도 create_unified_radix_cache(ctx)를 호출하고 있었음. 그래서 match_prefix()쪽을 따라가 봤더니 트리 조회로 넘어가면 unified_radix_cache.py 620–621번 줄에서 self.disable이 켜져 있을 때 self.tree_core.empty_match_result를 바로 반환함. 이 경로에서는 재사용할 prefix KV가 0개


3\. \*\*split할 때 `lock\_ref`를 복사하는 이유\*\*  

split 직전에 child 쓰고 있던 요청을 생각해 보니까 노드를 쪼개면 child 앞부분이 새 부모로 옮겨가는데 그 요청은 앞부분 KV도 여전히 쓰고 있음. 새 부모의 lock_ref`가 0이면 아직 쓰는 KV가 eviction 대상이 될 수 있어서 new_node.lock_ref = child.lock_ref`로 기존 참조 수를 넘겨준다



\## GPU 사용 기록



\- GPU: RTX 4090 1장

\- 실제 청구 시간: 5분

\- GPU 청구 금액: $0.08

