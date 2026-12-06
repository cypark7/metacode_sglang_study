## Session 02 과제 제출

- GitHub ID: cypark7
- GPU: RTX 4090 ×1
- 모델: Qwen3-1.7B
- GPU 사용 시간: 1시간 12분 30초
- GPU 사용 비용: $1.075

## 과제 수행 내용

- [x] Part A. Closed-loop 측정, 반복 측정, Open-loop 교차 확인
- [x] Part B. 그래프 작성 및 결과·로그 분석
- [x] Part C. 소스 코드 추적 및 아키텍처 다이어그램
- [x] GPU 사용 기록 작성

## Part B. 결과 분석
## Part A. 측정에 사용한 명령

Runpod의 RTX 4090에서 Qwen3-1.7B를 SGLang 1.0.0으로 실행했다. 환경 정보는 [env.txt](env.txt)에 기록했다.

### 초기 측정

```bash
bash common/launch.sh s02_base
bash session02_architecture_batching/code/sweep_concurrency.sh base "1 8 32 64 128" 512 256

bash common/stop.sh
bash common/launch.sh in2k
bash session02_architecture_batching/code/sweep_concurrency.sh in2k "1 8 32 64 128" 2048 256
```

### 반복 측정

매 회차마다 `bash common/stop.sh`로 기존 서버를 종료한 뒤, 아래 태그로 `common/launch.sh`를 실행하고 같은 `sweep_concurrency.sh`로 측정했다.

| 서버 및 측정 태그 | 동시성 | 입력 / 출력 토큰 |
|---|---|---|
| `base_r2`, `base_r3` | `32 64` | 512 / 256 |
| `in2k_r2`, `in2k_r3` | `8 32` | 2048 / 256 |

### Open-loop 교차 확인

```bash
bash common/stop.sh
bash common/launch.sh s02_open
bash session02_architecture_batching/code/sweep_rate.sh open "6.00682 12.0136" 512 256 64
bash common/stop.sh
```

각 실행의 원시 JSONL은 `bench_to_csv.py`로 변환했다. 아래는 A1 변환과 판정에 사용한 명령이다.

```bash
python3 session02_architecture_batching/code/bench_to_csv.py results/s02_base.jsonl --tag base
python3 session02_architecture_batching/code/find_capacity.py results/s02_base.csv --slo p95_ttft_ms=500 --slo p95_itl_ms=50

python3 session02_architecture_batching/code/find_capacity.py results/s02_base.csv --slo p95_ttft_ms=500 --slo p95_itl_ms=50
```

## Part B. 결과 분석

### A1·A2 판정과 반복 측정

판정 기준은 p95 TTFT 500 ms 이하, p95 ITL 50 ms 이하다.

| 조건 | 동시성 | 1회 출력 처리량 (tok/s) | 1회 p95 TTFT / ITL (ms) | 2회 p95 TTFT / ITL (ms) | 3회 p95 TTFT / ITL (ms) | 판정 |
|---|---:|---:|---:|---:|---:|---|
| A1 · 입력 512 | 32 | 3075.49 | 412.01 / 9.46 | 414.29 / 10.52 | 422.83 / 10.06 | 최고 통과점 · 3회 통과 |
| A1 · 입력 512 | 64 | 2446.81 | 776.94 / 25.45 | 782.72 / 27.36 | 783.47 / 24.87 | 첫 실패점 · 3회 TTFT 초과 |
| A2 · 입력 2048 | 8 | 845.37 | 423.95 / 8.29 | 434.88 / 9.09 | 434.46 / 9.97 | 최고 통과점 · 3회 통과 |
| A2 · 입력 2048 | 32 | 1433.73 | 1593.85 / 18.70 | 1603.79 / 17.85 | 1610.39 / 18.06 | 첫 실패점 · 3회 TTFT 초과 |

### 실험결과

동시성 32에서 A1은 통과했는데 A2는 바로 실패했다. 입력을 512에서 2048토큰으로 늘리니까 첫 토큰이 나오기까지 412ms에서 1,594ms로 거의 4배가 걸렸다. 토큰 사이 간격도 9.46ms에서 18.70ms로 늘긴 했지만 50ms 안에는 들어왔다. 혹시 첫 측정만 튄 건가 싶어서 반복 결과도 봤는데, A2는 세 번 다 첫 토큰에서 500ms를 넘겼다.

### Open-loop 교차 확인

| 설정 도착률 (req/s) | 실제 완료 처리율 (req/s) | 성공 요청 | p95 TTFT (ms) | p95 ITL (ms) | 최대 동시 요청 |
|---:|---:|---:|---:|---:|---:|
| 6.00682 | 5.49 | 64/64 | 39.91 | 13.27 | 22 |
| 12.0136 | 9.13 | 64/64 | 54.26 | 17.23 | 45 |

처음엔 성공 요청 수부터 봤음. 초당 약 6개 보냈을 때도 12개로 올렸을 때도 64개가 전부 끝났음. p95 TTFT와 ITL도 둘 다 기준 안에 들어왔다. 12 req/s 조건에서 완료 처리율은 9.13 req/s였고 동시에 진행 중인 요청은 최대 45개까지 올라감. 이번엔 64개만 보냈고 마지막 요청이 끝나는 시간도 계산에 들어가서 12 req/s를 계속 보내도 이 정도 지연이 유지되는지는 더 길게 돌려봐야 알 것 같다.

### 처리량과 첫 토큰 지연

![동시성에 따른 출력 처리량](figure_1.png)

![출력 처리량과 p95 TTFT의 관계](figure_2.png)

#### 그래프 분석

A1에서 동시성 64의 출력 처리량은 세 번 모두 32보다 낮았음.

### 2K 입력의 영향과 서버 로그

동시성 32에서 첫 토큰이 늦어진 이유가 궁금해서 A1과 A2의 서버 로그에서 같은 측정 구간을 봤음.
같은 128개 요청인데 2K 입력에서는 prefill 배치가 31개에서 75개로 늘었음. 이미 요청을 처리하는 중에도 새 prefill이 들어오는 걸 보니 decode가 잠깐 밀렸을 수 있음.
캐시를 비운 뒤 대기 요청도 9개에서 23개로 늘었음. 그때 token usage는 0.11과 0.17이어서 그 시점에 KV 캐시가 꽉 찼다고 보기는 어려웠음.

비교한 로그: server_s02_base.log 07:39:05 / server_in2k.log 08:03:31

## Part C. 아키텍처 다이어그램

수업 코드 지도 기준인 SGLang v0.5.23에서 `POST /generate` 스트리밍 요청의 흐름을 정리했다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant T as HTTP 서버와 TokenizerManager
    participant S as Scheduler
    participant D as DetokenizerManager

    C->>T: POST /generate
    T->>T: generate_request에서 입력을 토큰 ID로 변환
    T->>S: ZMQ로 토큰화한 요청 전송
    S->>S: get_next_batch_to_run으로 배치 선택
    S->>S: GPU에서 prefill 실행 후 첫 토큰 ID 생성
    S->>D: ZMQ로 생성된 토큰 ID 전송
    D->>D: handle_batch_token_id_out에서 텍스트 복원
    D->>T: ZMQ로 텍스트 조각 반환
    T-->>C: SSE로 첫 토큰에 해당하는 텍스트 전달
    Note over C,T: TTFT는 요청 전송부터 첫 토큰 수신까지
    loop 후속 토큰
        S->>S: GPU에서 decode 진행
        S->>D: ZMQ로 새 토큰 ID 전송
        D->>T: ZMQ로 새 텍스트 조각 반환
        T-->>C: SSE로 다음 텍스트 전달
    end
    Note over C,T: ITL은 연속한 두 토큰 수신 사이의 시간
```

`get_next_batch_to_run은 실행할 prefill 배치가 있으면 그 배치를 먼저 고르고 없으면 진행 중인 요청의 decode 배치를 갱신해서 실행
