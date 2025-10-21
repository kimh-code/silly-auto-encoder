# Silly Auto Encoder
Sparse Auto Encoder를 따라하며 만들었는데 작동은 합니다.

## 개요
- 이 프로젝트는 SAE, transformer-lens 등을 사용해서 AI를 해석합니다.
- '다의적인 특성들로 만들어진 결과를 단일의 특성들로 만들어진 결과와 비슷하게 만들어주는' 단일의 특성들을 발견하게 해주는 Sparse Auto Encoder를 활용했습니다.

## 프로젝트 다운로드

### 1. Clone the repository
```bash
git clone https://github.com/kimh-code/silly-auto-encoder.git
cd sill-auto-encoder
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

## 배운 점
- AI에 원래 있던 특성들을 SAE를 통해서 인간이 해석할 수 있는 형태로 바꾸어준다는 점이 제일 인상 깊었습니다.

## 참고 사항
- 아직 논문을 보지 않아서 Silly입니다. 나중에 논문을 보게 된다면 좀 더 발전시켜서 만들겠습니다.
- Claude의 답변을 참고했습니다.