## 📃 선형 회귀 분석 프로젝트(비선형 데이터)

### 🏠 보스턴 주택 가격 회귀 예측 프로젝트

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/a1ea9ed2-b41c-4c37-a650-9ba8ee40e3b4' width='700px'>


#### 🏷️ 데이터 세트 주제
<li>이 프로젝트에서 도시의 특성을 통해 주택의 가격을 예측하는 프로젝트 입니다.</li>

#### 🏷️ 데이터 세트 설명
- RM: 주택당 평균 방 개수  
- LSTAT: 저소득층 비율   
- PTRATIO: 학생-교사 비율  
- MEDV: 주택 가격 (단위: $1000)

#### 🏷️데이터 세트  

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/ecdb6450-4ad4-450d-afc8-1a5cc9c382ee' width='400px'>

#### 🏷️데이터 탐색 및 1차 전처리

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/38f869b9-f9c6-4462-b630-86817a25735e' width='400px'>

- 중복치와 결측치가 없었습니다.

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/f2faf73e-eadf-485f-907d-b8c4fbaa3325' width='400px'>

- 데이터의 비중도 크게 문제가 없었습니다.

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/77c7f40f-89e2-44fd-a2cf-d60376c2115d' width='400px'>

### 📝 산점도 확인 결과
1. RM(방 개수)이 높아지면 MEDV(가격)가 올라가는 양의 상관관계를 보여줍니다.
2. LSTAT(저소득층 비율)이 높아지만 MEDV(가격)가 낮아지는 음의 상관관계를보여줍니다.
3. PTRAIO(학생-교사 비율)은 어떠한 상관관계가 있다고 단정 짓기 어려운 형태를 보여주고 있습니다.

∴ RM과 LSTAT 변수는 선형적인 경향을 보이지만, 완전히 선형적이라고 단정하기는 어렵습니다.  
PTRATIO 변수는 비선형적 요소가 더 두드러지게 나타납니다.

#### 📍Cycle 1 최초 훈련

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/6c9215e6-b925-4008-b044-c6cda7c8cfbc' width='800px'>

1. Multivariate Linear Regression  
MSE: 6388828041.6699, RMSE: 79930.1448, MSLE: 0.0452, RMSLE: 0.2126, <strong>R2: 0.7811</strong>

2. Polynomial Regression  
SE: 4177374843.9170, RMSE: 64632.6144, MSLE: 0.0341, RMSLE: 0.1847, <strong>R2: 0.8568</strong>

3. DecisionTreeRegressor  
MSE: 8885250000.0000, RMSE: 94261.6041, MSLE: 0.0658, RMSLE: 0.2566, <strong>R2: 0.6871</strong>

4. RandomForestRegressor  
MSE: 5451429513.3300, RMSE: 73833.7966, MSLE: 0.0391, RMSLE: 0.1977, <strong>R2: 0.8080</strong>

5. GradientBoostingRegressor  
MSE: 5477458768.3950, RMSE: 74009.8559, MSLE: 0.0390, RMSLE: 0.1975, <strong>R2: 0.8071</strong>

6. XGBRegressor  
MSE: 7057310374.5096, RMSE: 84007.7995, MSLE: 0.0493, RMSLE: 0.2221, <strong>R2: 0.7515</strong>

7. LGBMRegressor  
MSE: 5610625870.6026, RMSE: 74904.1112, MSLE: 0.0356, RMSLE: 0.1888, <strong>R2: 0.8024</strong>

#### 📝 Cycle 1 결과

1. Linear Regression 보다 Polynomial Regression과 같은 비선형 모델들이 더 높은 성능을 보이는 것으로 보아, 비선형 데이터입니다.
2. RandomForest, GradientBoosting 과 같은 앙방블 모델 역시 비선형성을 잘 포착하며, 높은 성능을 보입니다.
3. Multivariate Linear Regression은 비교적 성능이 낮으며, 이는 데이터의 비선형적 패턴을 충분히 설명하지 못함을 의미합니다.  

∴ 주어진 데이터 세트는 비선형적인 특성을 가지고 있으며, 이를 잘 반영하는 비선형 모델을 사용하는 것이 적합할듯 합니다.

다음 Cycle에서는 RandomForest 방식을 사용하여 과적합 여부를 확인하고 필요 시 과적합을 해소해보도록 하겠습니다.

#### 📍Cycle 2 과적합 여부 확인

- 교차 검즘을 통해 학습 세트와 테스트 세트를 나눠 각각의 평가지표를 비교하여 과적합 여부를 판단하겠습니다.
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/b16c958e-7bb7-4dca-8b55-ce9ea8841c2a' width='800px'>

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/4abf9b3b-a3a9-4d8f-9b0b-c3586a2e9e79)' width='400px'>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/865a5de4-3eda-4a66-a364-3e87c4003261' width='400px'>

#### 📝 Cycle 2 과적합 여부 확인 결과
1. 학습 세트에서 매우 높은 R2 점수를 얻은 것에 비해 테스트 세트에서는 낮아진 R2 점수를 보입니다.
2. RMSE 또한 학습 세트에 비해 테스트 세트에서 크게 증가합니다.  
   이는 모델이 학습 데이터에 비해 테스트 데이터에서 더 큰 오차를 발생시키고 있다는 것을 나타냅니다.

위의 평가 지표들을 종합해 보면, 모델이 학습 데이터에 비해 테스트 데이터에서 성능이 많이 떨어지는 것을 볼 수 있습니다.  
이는 과적합임을 보여주는 결과들 입니다.

#### 📍 Cycle 3 과적합 해소

- 과적합임을 확인 후에 해당 모델을 GridSearchCV와 하이퍼 파라미터를 조정하여 과적합을 해소 해보도록 하겠습니다.

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/495c9965-02fb-4090-9417-e7b9ba825f9b' width='775px'>

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/1f896c1d-1da1-44bb-b4fa-facb4d1528e3' width='375px'>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/8a35d007-ed04-45d7-8d82-282296028f9a' width='400px'>

#### 📍 Cycle 3 과적합 해소 결과
- 하이퍼 파라미터를 조정하여 학습 세트와 테스트 세트의 R2 점수, MSE를 최대한으로 줄여 보았습니다.
- 하지만 여전히 학습 세트의 R2 점수가 더 높지만 큰 차이는 아닙니다.
- RMSE도 학습 세트와 테스트 세트 사이에서 큰 차이가 나지 않으며, 이전 결과보다 개선 되었습니다.

- 최적의 하이퍼파라미터를 사용한 후 모델의 성능이 더 균형을 이루었으며, 과적합 문제가 완화되었습니다.  
  학습 세트와 테스트 세트 모두에서 높은 R2 점수를 기록하면서도 과적합 문제를 줄일 수 있었습니다.
