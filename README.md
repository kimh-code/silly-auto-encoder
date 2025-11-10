# Silly Auto Encoder with Doppelgangers
Sparse Auto Encoder를 사용해서 같은 토큰을 생성하는 activations(doppelgangers)를 해석합니다.

## 개요
- 이 프로젝트는 SAE, transformer-lens 등을 사용해서 GPT2-small을 해석합니다.
- '다의적인 특성들로 만들어진 결과를 단일 의미의 특성들로 만들어진 결과와 비슷하게 만들어주는' 단일 의미의 특성들을 발견하게 해주는 Sparse Auto Encoder를 활용했습니다.
- Activation Space를 탐험하며 Doppelgangers를 찾습니다.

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

## 한계
- 여러 layer들의 출력이 누적되기 때문에 하나의 layer에서의 특정 feature을 수정한다고 하더라도 원하는 결과를 얻지 못할 수도 있습니다.
- 발견된 feature은 단일의 특성에 가깝지만 완전한 단일은 아닐 수 있습니다.
- SAE는 인간에게 일관성 있는 힌트를 제시해주지만 정답은 SAE를 다루는 인간이 주관적으로 정의합니다.

## 실험 과정 요약
1. 기초적인 SAE를 만들기
2. decoder weight normalization, steering 방식 변경(sae encoder의 결과를 수정한 후 reconstruct VS sae decoder의 feature vector를 원본 activation에 원하는 강도로 더하기)
3. 같은 다음 토큰 1개를 출력하는 Doppelganger Activation 찾기
4. 다음 토큰 5개 이상을 똑같이 출력하는 더욱 정교한 Dopplegangers를 찾기 실패(random vector)
5. 다음 토큰 5개 이상을 똑같이 출력하는 더욱 정교한 Dopplegangers를 찾기 성공(hyperplane reflection VS 미래의 Activation에서 출발해서 과거의 Activation과 동일한 출력을 내는 같은 문장/문맥 내의 Dopplegangers를 찾기)
6. Dopplegangers를 SAE를 통해서 분석하고 steering

## 배운 점
- SAE는 Sparcity를 통해 feature vector들 간의 실질적인 interference를 최소화하는 방식으로 학습합니다.
- cosine simularity가 상대적으로 낮은 도플갱어가 존재하는 이유는 GPT2-small이 학습했던 시점부터 다양한 데이터를 학습해서 W_U가 다양한 데이터를 일반화할 수 있도록 학습되었기 때문입니다. 따라서 W_U는 새로운 데이터를 입력받더라도 같은 출력이 필요할 때 같은 출력을 생성하도록 할 수 있습니다.
- SAE로 분석했을 때 도플갱어들 사이의 겹치는 features가 전혀 없는 도플갱어가 존재할 수 있습니다.

## 참고 사항
- v1은 논문 읽기 전, v2는 읽은 후 입니다.
- v2_1과 v2_2는 SAE의 학습에 사용된 데이터가 다릅니다.
- Claude의 답변을 참고했습니다.
- 피드백 환영합니다.

## Contact
For questions, suggestions, or issues, please contact:

Email: kimh.dev@gmail.com
GitHub: @kimh-code
