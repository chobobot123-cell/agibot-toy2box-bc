# 평가 명령 준비본

최종 모델 대응 및 전체 IsaacLab 환경 코드 확보 후 사용합니다. 아래 파일명은 제출 저장소 내 예정 경로이며 가중치는 아직 포함되지 않았습니다. 제공된 play.py에서 인자 이름과 기본 horizon 800을 확인했습니다.

IsaacLab_RS 루트에서 실행하고 TOY_SUBMISSION_ROOT를 이 저장소 경로로 지정합니다.

```bash
cd "$HOME/IsaacLab_RS"
export TOY_SUBMISSION_ROOT="$HOME/agibot-toy2box-bc"
for seed in 101 111; do
  ./isaaclab.sh -p "$TOY_SUBMISSION_ROOT/scripts/imitation_learning/robomimic/play.py" \
    --task Isaac-Place-Toy2Box-Agibot-Right-Arm-RmpFlow-v0 \
    --checkpoint "$TOY_SUBMISSION_ROOT/models/seed${seed}/model.pth" \
    --seed 42 --num_rollouts 100 --horizon 800 --headless
done
```

등록 환경이 존재하는지, 모델이 로드되는지, 기존 평가와 같은 동작인지 사용자 PC에서 검증해야 합니다. 최종 제출 전 이 준비본 상태 설명을 실제 검증 결과와 모델 링크로 갱신합니다.
