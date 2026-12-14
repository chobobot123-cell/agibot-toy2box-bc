# Agibot Toy2Box BC 성공률 향상 연구

상태: 제공된 코드·설정·평가 로그를 공개한 연구 기록입니다. 최종 모델 업로드는 아직 완료되지 않았습니다. IsaacLab 환경 소스, 데이터 수집·Mimic 생성 코드 및 데이터 출처가 추가로 필요합니다.

## 연구 결과

환경: `Isaac-Place-Toy2Box-Agibot-Right-Arm-RmpFlow-v0`.

| 조건 | seed 101 | seed 111 | 평균 ± 표본 표준편차 |
|---|---:|---:|---:|
| Baseline (Mimic 500개) | 27/100 | 27/100 | 27.0 ± 0.0% |
| 길이 ≤800 step인 353개 선택 | 36/100 | 47/100 | 41.5 ± 7.78% |

개선 폭은 +14.5 percentage points입니다. SD는 학습 seed 101·111의 성공률 두 개에 대한 표본 표준편차(ddof=1)입니다. Baseline SD=0은 두 관측값이 같다는 의미이며 불확실성이 없다는 뜻이 아닙니다. 400개 trial 결과를 로그의 합계와 대조했습니다. 네 평가 로그에서 `Setting seed: 42`를 확인했습니다. 당시 horizon 및 체크포인트 경로는 로그에 출력되지 않아 실제 실행 명령과 대조가 필요합니다.

## 진단과 개입

원본 데이터 500개 중 길이 ≤800인 시범 353개만 선택했습니다. `demo_selection.csv`의 500개 행을 검사해 선택 규칙과 353개 개수를 확인했습니다. 긴 시범을 잘라 사용하는 방식이 아니라, 길이 조건을 만족하는 시범을 선택하는 방식입니다.

진단 자료에 따르면 선택군은 176,102 transitions, 제외군 147개는 232,755 transitions입니다. 그리퍼 부호 전환 평균은 각각 2.10과 2.12로 비슷합니다. 이 수치로 재파지 횟수나 물체 파지 성공 여부를 단정할 수 없습니다.

가설 해석: 평가 시간 내에 끝나는 짧은 성공 시범에 학습을 집중하면 성공률이 높아질 수 있다는 가설과 결과가 부합합니다. 다만 시범 수, 길이 분포 및 상태 분포가 함께 달라지므로 길이 하나의 인과 효과를 분리한 결과는 아닙니다. 실제 단계별 실패 진단은 추가 자료가 필요합니다.

## 통제 조건

두 조건의 동일 seed 설정을 비교하면 `train.data`, `experiment.name`만 다릅니다. BC-RNN(LSTM), batch 100, 2000 epochs, epoch당 100 학습 steps, sequence length 10, 학습 seed 101·111을 사용했습니다. 학습 중 rollout은 비활성화되어 있습니다. 설정의 rollout horizon 400은 비활성화된 학습 중 평가 설정으로, 제출 평가 horizon 800과 구분합니다.

## 파일

- `scripts/imitation_learning/robomimic/`: 제공받은 train.py, play.py, robust_eval.py 원본.
- `reports/toy2box/ppt_evidence/`: 4개 학습 설정, 데이터 진단 및 시범 길이 CSV.
- `reports/toy2box/short_demo_experiment/`: 선택 목록과 학습 완료 로그 발췌본(`*_completion.txt`).
- `reports/toy2box/*scores*/`: 성공률 계산에 사용한 평가 로그.
- `results.csv`, `results_summary.json`: 검증한 성공률.
- `EVALUATION.md`: 제공된 play.py의 인자에 맞춘 평가 명령.

## 재현 순서와 미확인 항목

1. 실제 사용한 IsaacLab_RS commit, 수정 환경 코드, 로봇 asset 및 의존성 버전을 확보합니다. 현재 패키지는 전체 IsaacLab 프로젝트가 아닙니다.
2. 사람 시범 수(20~100), 키보드 수집 절차 및 Mimic 500개 생성 절차를 확인합니다. 사람 시범 개수는 이 첨부자료만으로 확인할 수 없습니다.
3. 원본 `datasets/toy2box_agibot_mimic_v1_500.hdf5`와 선택된 `datasets/toy2box_agibot_mimic_le800_353.hdf5`를 준비합니다. 데이터 파일은 포함되지 않았습니다.
4. task에 등록된 `robomimic_bc_cfg_entry_point` 설정에 각 seed의 JSON을 반영한 뒤 train.py를 실행합니다. 제공된 train.py에는 `--config` 인자가 없으므로 임의의 --config 명령을 사용하지 않습니다. 등록 설정 파일 위치 확인이 필요합니다.
5. 최종 모델 후보는 아래의 short_demo epoch 2000 두 개입니다. 두 학습 로그의 저장 완료는 확인했습니다. 보고된 평가가 이 파일을 사용했는지는 아직 미확인입니다.

```text
logs/robomimic/Isaac-Place-Toy2Box-Agibot-Right-Arm-RmpFlow-v0/short_demo353_seed101/20261103001851/models/model_epoch_2000.pth
logs/robomimic/Isaac-Place-Toy2Box-Agibot-Right-Arm-RmpFlow-v0/short_demo353_seed111/20261103021932/models/model_epoch_2000.pth
```

평가 모델 대응을 확인한 뒤 최종 두 가중치만 `models/seed101/model.pth`, `models/seed111/model.pth`로 배치하고 Git LFS로 업로드합니다. 원본의 다른 체크포인트는 삭제하지 않고 업로드 대상에서 제외합니다.

## 검증 범위

로그 집계, 설정 비교, CSV 선택 규칙을 검사했습니다. 이 환경에서는 시뮬레이터와 모델 가중치가 없어 재학습·재평가를 실행하지 않았습니다. 코드 라이선스 헤더를 보존했으며 전체 프로젝트를 공개할 때 upstream LICENSE와 필요한 asset 라이선스도 함께 확인해야 합니다.
