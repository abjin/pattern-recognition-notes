# Pattern Recognition Notes

패턴 인식의 기본 개념, 회귀/분류 모델, 최적화와 일반화 등 통계적 학습 전반을 정리한 노트입니다.

> 이 노트들은 Velog 에서도 확인할 수 있습니다: https://velog.io/@abjin/series/pattern-recognition

## Contents

### Fundamentals
- [01. 패턴 인식 소개](pattern-recognition/01-pattern-recognition.md)
  - 패턴 인식의 정의와 실제 적용 예시
  - 지도/비지도 학습 개요

### Regression & Estimation
- [02. 회귀](pattern-recognition/02-regression.md)
  - 선형 회귀
  - 기저 함수

- [03. 최소제곱법](pattern-recognition/03-least-square.md)
  - 최소제곱법의 기하학적 해석
  - 수학적 유도

- [04. 최대우도추정(MLE)](pattern-recognition/04-mle.md)
  - 우도/로그우도와 오차항

- [05. 최소제곱 vs MLE](pattern-recognition/05-ls-vs-mle.md)
  - 최소제곱법/MLE 차이점과 공통점
  - 최소제곱법/MLE 계산

### Classification
- [06. 로지스틱 회귀](pattern-recognition/06-logistic-regression.md)
  - 시그모이드, 로지스틱 함수, 오즈와 로그오즈
  - 우도함수와 크로스엔트로피 비교

- [10. SVM](pattern-recognition/10-svm.md)
  - 마진 최대화와 라그랑주 해법
  - 커널 트릭

### Optimization
- [07. 경사하강법과 최적화](pattern-recognition/07-gradient-descent-and-optimization.md)
  - GD/SGD, Momentum, Adam

### Generalization & Evaluation
- [08. 정규화](pattern-recognition/08-regularization.md)
  - 과적합과 L1/L2 정규화
  - 편향-분산 분해

- [09. 모델 평가](pattern-recognition/09-model-evaluation.md)
  - 분류와 평가메트릭스(정확도, 정밀도, 재현율, F1)
  - ROC 커브와 AUC
