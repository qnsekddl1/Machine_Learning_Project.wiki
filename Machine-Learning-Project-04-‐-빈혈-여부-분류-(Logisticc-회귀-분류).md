## 📃 Logitstic 회귀 분류 프로젝트

### 🏥 빈혈 여부 회귀 분류 프로젝트

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/f897c51d-cfe9-48bd-b0e5-b146dc32e0c1' width='700px'>

#### 🏷️ 데이터 세트 주제
<li>이 프로젝트에서 혈액의 특성들을 가지고 빈혈을 앓고 있는지 없는지를 분류 하려고 합니다.</li>

#### 🏷️ 데이터 세트 설명
- Gender: 성별  
- Hemoglobin: 혈중 헤모글로빈 수치  
- MCH: 평균 혈구내 혈색소양  
- MCHC: 평균 혈구내 헤모글로빈농도  
- MCV: 평균 적혈구 용적
- Result: 0: 빈혈 없음(음성), 1: 빈혈 있음(양성)

#### 💡 정밀도와 재현율 수립
- TP (True Positive): 실제로 빈혈이 있는 경우(1)인데, 모델이 빈혈이 있다고 예측한 경우  
- FP (False Positive): 실제로 빈혈이 없는 경우(0)인데, 모델이 빈혈이 있다고 예측한 경우 (error 1)  
- TN (True Negative): 실제로 빈혈이 없는 경우(0)인데, 모델이 빈혈이 없다고 예측한 경우  
- FN (False Negative): 실제로 빈혈이 있는 경우(1)인데, 모델이 빈혈이 없다고 예측한 경우 (error 2)  

∴ (error 2) 더 치명적 오류입니다. TP를 향상 시켜 재현율을 향상 시켜야합니다.

#### 🏷️데이터 세트

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/4e35c81b-9b94-4a9e-bf22-b9ac8e2b1da4' width='400px'>

#### 🏷️데이터 탐색 및 1차 전처리

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/134ecd51-9506-44e4-8f12-5f2d883192d8' width='400px'>

- 결측치는 없었지만, 중복치가 887개나 있었습니다.
- 해당 중복치들을 삭제 해주었습니다.

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/b1dd08d6-0c2a-45b6-8c11-ad4da09cac21' width='400px'>

#### 🏷️데이터 분포 확인

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/3e7e0fc8-f271-49b8-9977-9bcbc4ecccbf' width='400px'>

- 데이터의 분포를 확인 했을 때, 종속변수이 Result의 비중이 0: 287, 1: 247로 약간 맞지 않았습니다.

#### 📝 데이터 1차 전처리 결과

1. 결측치가 없었습니다.
2. 중복치가 887개가 있어서 중복치를 제거 했습니다.
3. target 데이터의 비중이 약간 다르기 때문에 언더 샘플링으로 비중을 맞춰줘야할듯 합니다.

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/de7e7a30-2ec4-46e9-b1d5-b03cdbb1878e' width='400px'>

- 언더 샘플링을 통해 Result의 비중을 맞춰 주었습니다.

#### 🏷️ OLS와 다중 공선성, Correlation 확인

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/2bc25990-033e-4677-a3e8-184a5b6c06cf' width='500px'><br>
- P-value 값이 0.05를 넘어가는 독립변수 MCH가 있었습니다.
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/abe87c1e-f3f3-4b66-ba2c-e858c2b23855' width='400px'><br>
- Correlation을 확인 했었을 때, 독립변수들이 종속변수들과 대체적으로 연괂성이 적다는 걸 알 수 있었습니다.
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/215f2c62-13b9-46dc-bfa4-ff3d44677da2' width='400px'><br>
- 다중 공선성도 아주 크게 문제 되는 부분도 없었습니다.
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/0026623c-5339-4724-8a60-13575b426745' width='400px'>
- 히트맵 상으로도 변수들끼리의 상관관계가 높은 것들이 없었습니다.

#### 📍Cycle 1 최초 훈련
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/b0d520d1-4920-43ac-865a-abf124aa75e9' width='700px'>

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/77468175-7110-4a7c-8b65-ce15690a08b5' width='400px'>

- 최초 훈련을 진행 했을 때, 평가 지표들을 종합해볼 때,
- 1. 정밀도와 재현율이 균형을 이루고 있습니다.
- 2. F1 점수와 AUC 점수도 양호한 편입니다.
- 3. 전체적으로 높은 점수가 나온 것에 대해 과적합을 의심해볼 필요가 있다고 생각 합니다.


#### 📍Cycle 2 과적합 여부 확인