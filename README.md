# Silly Auto Encoder v3
Activation Space가 얼마나 복잡한지 알아보며 이를 해석하기 위한 SAE의 파라미터들을 수정해 봅니다.

## 개요
- 이 프로젝트는 SAE, transformer-lens 등을 사용해서 GPT2-small을 해석합니다.
- '다의적인 특성들로 만들어진 결과를 단일 의미의 특성들로 만들어진 결과와 비슷하게 만들어주는' 단일 의미의 특성들을 발견하게 해주는 Sparse Auto Encoder를 활용했습니다.
- Activation Space를 탐험하고 SAE의 학습이 완벽한지 알아봅니다.
Alive-Neuron과 함께 SAE의 파라미터들을 수정해보고 변화를 관찰합니다.

## 프로젝트 다운로드

### 1. Clone the repository
```bash
git clone https://github.com/kimh-code/silly-auto-encoder.git
cd silly-auto-encoder
```

### 2. Create virtual environment (optional but recommended)
```bash
python -m venv .venv
source .venv/bin/activate  # Mac/Linux
# or
.venv\Scripts\activate  # Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run Jupyter
```bash
jupyter lab
```

| 버전 | 주제 | 학습에 쓰인 데이터 | 100epoch에서 MSE |
|-----|------|-----------------|-----------------|
|v1|기초적인 SAE를 만들기|dictionary + manual combinations|-|
|v2_1|decoder weight normalization, steering 방식|dictionary + manual combinations|-|
|v2_2|decoder weight normalization, steering 방식|template-generated synthetic sentences|-|
|v3_1|cross entopy loss, 다양한 basis|template-generated synthetic sentences|-|
|v3_2|특정 feature vector의 강도를 비슷한 문장의 activation에서 구한 같은 index인 feature vector의 강도로 교체했을 때 reconstruction과 다음 토큰에 미치는 영향|template-generated synthetic sentences|-|
|v3_3|v3_2와 같은 내용|dictionary + manual combinations|-|
|v3_4|v3_2와 같은 내용|wikipedia|-|
|v3_5|Alive-Neuron을 사용하지 않은 원본 SAE, in-context learning, 레이어 패칭, perturbation, induction head 등|wikipedia|0.026257|
|v3_6|인코더-디코더 변화량 동기화(제약조건) 하에 70개 정도의 셀에 대해서 셀선택&값조정 한 SAE를 초기값으로 학습|wikipedia|0.025658|
|v3_7|인코더-디코더 매칭 기능으로 w_dec를 w_enc에 맞게 조금씩 변화시켜서(6.1%) 일반화테스트에서 MSE가 제일 낮았던 SAE를 초기값으로 학습|wikipedia|0.025650|
|v3_8_1|Dead Neuron 부활 기능 중 부호 반전 기능만 사용, 변화 원소만 혼합|wikipedia|0.025623|
|v3_8_2|Dead Neuron 부활 기능 중 부호 반전 기능만 사용, 변화 원소만 혼합, 인코더-디코더 매칭 3.1%|wikipedia|0.025630|
|v3_8_3|Dead Neuron 부활 기능 중 부호 반전 기능만 사용, 변화 원소만 혼합, 인코더-디코더 매칭 6.1%|wikipedia|0.025638|
|v3_8_4|Dead Neuron 부활 기능 중 부호 반전 기능만 사용, 전체 원소 혼합 (표본들 중에서 100epoch에서 MSE가장 낮음) |wikipedia|0.025621|
|v3_8_5|Dead Neuron 부활 기능 중 부호 반전 기능만 사용, 전체 원소 혼합, 인코더-디코더 매칭 3.1%|wikipedia|0.025796|
|v3_8_6|Dead Neuron 부활 기능 중 부호 반전 기능만 사용, 전체 원소 혼합, 인코더-디코더 매칭 6.1%|wikipedia|0.025642
|v3_9|Dead Neuron 부활 기능 중 여러 방식을 섞어서 부활|wikipedia|0.025657|
|v3_10_1|Dead Neuron 부활 기능 중 여러 방식을 섞어서 부활, 변화 원소만 혼합|wikipedia|0.025659|
|v3_10_2|Dead Neuron 부활 기능 중 여러 방식을 섞어서 부활, 변화 원소만 혼합, 인코더-디코더 매칭 3.1%|wikipedia|0.025643|
|v3_10_3|Dead Neuron 부활 기능 중 여러 방식을 섞어서 부활, 변화 원소만 혼합, 인코더-디코더 매칭 6.1%|wikipedia|0.025657|
|v3_10_4|Dead Neuron 부활 기능 중 여러 방식을 섞어서 부활, 소스뉴런 고정, 소스뉴런이면서 데드뉴런은 b_enc=0으로 수정 (표본들 중에서 100 epoch에서 MSE 낮은 편)|wikipedia|0.025629|
|v3_10_5|Dead Neuron 부활 기능 중 여러 방식을 섞어서 부활, 소스뉴런 고정, 소스뉴런이면서 데드뉴런은 b_enc=0으로 수정, 인코더-디코더 매칭 3.1%|wikipedia|0.025653|
|v3_10_6|Dead Neuron 부활 기능 중 여러 방식을 섞어서 부활, 소스뉴런 고정, 소스뉴런이면서 데드뉴런은 b_enc=0으로 수정, 인코더-디코더 매칭 6.1%|wikipedia|0.025660|
|v3_11_1|Dead Neuron 부활 기능 중 랜덤 초기화만 사용, 변화 원소만 혼합|wikipedia|0.025665|
|v3_11_2|Dead Neuron 부활 기능 중 랜덤 초기화만 사용, 변화 원소만 혼합, 인코더-디코더 매칭 3.1%|wikipedia|0.025697|
|v3_11_3|Dead Neuron 부활 기능 중 랜덤 초기화만 사용, 변화 원소만 혼합, 인코더-디코더 매칭 6.1%|wikipedia|0.025731|
|v3_11_4|Dead Neuron 부활 기능 중 랜덤 초기화만 사용, 변화 원소만 혼합, 소스뉴런 고정, 소스뉴런이면서 데드뉴런은 b_enc=0으로 수정|wikipedia|0.025636|
|v3_11_5|Dead Neuron 부활 기능 중 랜덤 초기화만 사용, 변화 원소만 혼합, 소스뉴런 고정, 소스뉴런이면서 데드뉴런은 b_enc=0으로 수정, 인코더-디코더 매칭 3.1%|wikipedia|0.025709|
|v3_11_6|Dead Neuron 부활 기능 중 랜덤 초기화만 사용, 변화 원소만 혼합, 소스뉴런 고정, 소스뉴런이면서 데드뉴런은 b_enc=0으로 수정, 인코더-디코더 매칭 6.1%|wikipedia|0.025673|

## 한계 및 배운 점
- activation space에 존재하는 superposition은 해석과 steering을 어렵게 만들지만 feature vector의 방향이 유효하게 작동하는 경우도 있습니다.
- SAE는 대체로 잘 학습하지만 local minimum에 빠진 경우 조금의 수정이 MSE감소에 효과적일 수 있습니다.
- monosemantic과 polysemantic은 인간의 주관적인 정의일 뿐입니다. ' the' feature을 보고 monosemantic하다고 말할 수도 있지만, 다른 측면에서 보면 polysemantic하다고 말할 수도 있습니다. 수많은 조건들(문법, 위치 등)을 만족한다는 측면에서는 오히려 여러 의미를 담고 있다고 볼 수도 있기 때문입니다.
- 표본 갯수가 제한적이라서 일반화하기는 어렵겠지만 제 실험에서는 부호 반전 기능을 사용해서 죽은 뉴런들을 살리는 것이 제일 MSE가 감소했습니다. 10epoch에서는 변화원소만 혼합이 더 낮은 MSE를 보였지만 장기적으로 100epoch에서는 전체원소만 혼합이 더 낮은 MSE를 보였습니다.
- 데드뉴런에 대해서 b_enc를 높여서 새로운 초기값으로 사용하는 것만으로도 MSE 감소에 효과적이었습니다.
- v3_6 ~ v3_11_6 모두 sparcity를 유지하며 MSE가 감소했다는 것은 원본 SAE가 local minimum에 빠져있었다는 것으로 볼 수 있습니다.
- ver2에서 발견한 5개 이상 같은 토큰을 출력하는 도플갱어는 첫 번째 토큰 a만 같다면 모델이 자연스럽게 같은 토큰을 출력할 수밖에 없는 것이었습니다.
('I think cats are a bit of a weird'에서 of 위치의 activation을 are위치에 넣으면 a를 다음 토큰으로 만들기 때문에 모델은 'I think cats are a'를 보고 자연스럽게 'bit'을 생성)

## 참고 사항
- 실험에 대한 더 자세한 사항은 docs폴더에 있습니다.
- ver3_6 ~ ver3_11_6은 Repositories에 있는 Alive-Neuron을 활용했습니다.
- 오타 혹은 버그들이 많이 존재할 수 있습니다.
- Claude의 답변을 참고했습니다.
- 피드백 환영합니다.

## Contact
For questions, suggestions, or issues, please contact:

Email: kimh.dev@gmail.com
GitHub: @kimh-code