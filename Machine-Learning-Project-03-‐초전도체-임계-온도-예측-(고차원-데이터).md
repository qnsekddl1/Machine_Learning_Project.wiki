## 📃 선형 회귀 예측 프로젝트(고차원 데이터)

### 🧲 초전도체 임계 온도 예측 프로젝트

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/12595ae8-f7ae-405a-8772-2fd51a27ddd3' width='700px'>


#### 🏷️ 데이터 세트 주제
<li>해당 프로젝트에서 초전체의 여러가지 특성(독립벼순)들을 기반으로 임계 온도(종속변수)를 예측하는 것이 목표 입니다.</li>

#### 🏷️ 종속변수, 독립변수 설명
<li>critical_temp: 임계 온도(종속변수)</li>
<li>종속변수를 제외한 변수 81개: 독립변수</li>


#### 🏷️데이터 세트  

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/1119f957-51c3-497a-8cb4-490dbd7919fe' width='700px'>

<li>총 81개의 독립변수와 1개의 종속변수, 21263개의 행으로 이루어진 데이터 세트 입니다.</li>


#### 🏷️데이터 탐색 및 1차 전처리

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/a1ac1fbe-dc69-4071-96f3-4e07b21172eb' width='700px'>

<li>제일 기본적으로 결측치와 중복치를 확인 했습니다.</li>
<li>결측지는 없었지만 중복치가 66개가 있다는 것을 확인 했습니다.</li>
<li>총 66개의 종복치를 삭제 했습니다.</li>


#### 🔖 종변수와 독립변수들간의 연관성과 전체 히트맵 확인
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/3dd78647-2ab8-4705-8148-540889efd60a' width='700px'>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/eb7d26cf-f663-4442-99a0-5bbe49916e8d' width='700px'>

<li>그 다음으로 OLS와 다중 공선성을 확인하여 1차적으로 변수들을 줄이고 StandardScaler로 이상치를 제거 했습니.</li>

#### 🏷️ 데이터 전처리 이전 이후 데이터 세트 비교
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/6400e5b1-b428-4016-b647-eff58a513399' width='700px'>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/d5d77096-7402-4a75-9a08-84338ad7bc57' width='700px'>

<li>총 변수들의 갯수가 82개에서 54개로 줄어들었습니다.</li>
<li>총 데이터의 수도 21197개에 10056개로 줄어들었습니다.</li>

#### 📍Cycle 1 최초 훈련
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/03c04daf-4696-4519-9d0c-a15d92e808cb' width='700px'>


1. Multivariate Linear Regression
MSE: 797.6211, RMSE: 28.2422, R2: 0.2434

2. Polynomial Regression
MSE: 690.8409, RMSE: 26.2839, R2: 0.3447

3. DecisionTreeRegressor
MSE: 221.9945, RMSE: 14.8995, MSLE: 0.2430, RMSLE: 0.4929, R2: 0.7894

4. RandomForestRegressor
MSE: 129.9712, RMSE: 11.4005, MSLE: 0.1447, RMSLE: 0.3803, R2: 0.8767

5. GradientBoostingRegressor
MSE: 227.3806, RMSE: 15.0791, MSLE: nan, RMSLE: nan, R2: 0.7843

6. XGBRegressor
MSE: 138.1694, RMSE: 11.7545, MSLE: nan, RMSLE: nan, R2: 0.8689

7. LGBMRegressor
MSE: 139.4583, RMSE: 11.8092, MSLE: nan, RMSLE: nan, R2: 0.8677

<li>선형 회귀 모델들으 사용 했을 때, R2 점수가 매우 낮게 나왔다.</li>
<li>나머지 다른 모델들을 사용 했을 때, R2 점수가 전체적으로 높게 나왔다.</li>

∴ 해당 데이터 세트는 비선형 데이터인 것을 알 수 있다.
<li>위의 모델 중에선 RandomForestRegressor의 점수가 제일 높게 나왔지만, XGBRegressor을 사용하여 과적합을 확인 해보도록 하겠다.</li>

#### 📍Cycle 2 과적합 확인

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/117e6e8a-6048-44a9-8bd7-e550cd7bb1e3' width='700px'>

<li>검증 데이터와 테스트 데이터의 MSE loss 값과 R2 값의 차이 크지 않은 것을 보아 훈련에는 문제가 없는 듯 하다.</li>

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/ae175c70-2c7e-4b6b-88a6-3eef61e3dd48' width='700px'>

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/a9874929-2a2e-48ee-ace5-0eec83433e2a' width='400px'>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/56531e40-08be-47dc-b345-739f846a1128' width='400px'>

<li>테스트 데이터에 대한 평가 지표가 검증 데이터에 비해 현저히 나쁘다는 점에서 해당 모델이 과적합임을 알 수 있었습니다.</li>

#### 📍Cycle 3 하이퍼 파라미터 조정을 통한 과적합 해소를 해보도록 하겠습니다.