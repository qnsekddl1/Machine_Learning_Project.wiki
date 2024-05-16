## 📃 선형 회귀 예측 프로젝트(선형 데이터)

### 🚕 우버 운행요금 회귀 예측 프로젝트

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/47559b38-d92a-4e5e-afe0-be8c6b5b46d0'  width='700px'>


#### 🏷️ 데이터 세트 주제
<li>이 프로젝트에서 탑승한 위도, 경도와 하차한 위도,경도 등의 독립변수들로 종속변수(운행요금) 대한 예측하려고 합니다.</li>


#### 🏷️ 데이터 세트 설명
<li>key: 각 운행의 고유 식별 코</li>
<li>Fare_amount: 운행 요금</li>
<li>pickup_datetime: 미터기가 작동된 날짜 및 시</li>
<li>passenger_count: 승객 </li>
<li>pickup_longitude: 승차한 경도 </li>
<li>pickup_latitude: 승차한 위도 </li>
<li>dropoff_longitude: 하차한 경도</li>
<li>dropoff_latitude: 하차한 위도</li>



#### 🏷️데이터 세트  

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/ffec0a26-45cc-48ba-a235-0116a6e85d2a' width='700px'>

#### 🏷️1차 전처리 작업

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/553924a2-16b3-4510-bac9-ffa8a07f34bd' width='700px'>
<li>결측치가 dropoff_longitude, dropoff_latitude에 각각 1개씩 있었습니다.</li>
<li>중복치는 없었습니다.</li>
<li>결측치가 매우 적었기 때문에 결측치가 있는 행을 삭제 했습니다.</li> 

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/daaf487b-8efd-4f7d-8166-6d928bf6d2ff' width='700px'>
<li>도메인 지식을 활용하여 필요하지 않는 독립변수들에 대해선 삭제를 하였습니다.</li>

#### 🤔 운행 요금을 정확히 예측하기 위해선 운행 거리가 필요로 합니다.
<li>해당 데이터 세트에선 독립변수 중 탑승한 위도, 경도와 하차한 위도, 경도가 있었습니다.</li>
<li>이 4가지의 독립변수를 활용하여 '운행 거리' 라는 새로운 독립변수를 만들었습니다.</li>

#### 💡 운행거리 를 계산하는 코드
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/fdb5fb87-7846-47c8-9961-3d6f48a35b54' width='700px'>

<li>위의 코드를 통해 pre_df 데이터 세트에 'distance_km'(운행 거리) 라는 독립변수를 추가 해주었습니다.</li>
<li>위 과정에서 유효한 위도와 경도만을 필터링을 하여서 pre_df(기존 데이터 프레임)에 추가될 수 있게 설정하였습니다.</li>

<li>만약 distance_km의 값이 없는 것들은 애초에 위도와 경도가 이상치 이기 때문에 해당 행을 삭제하여야 합니다.
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/83f92c1c-e075-4e49-ae03-0b3b0d5aa9da' width='700px'>
<li>distance_km에 총 12개의 결측치가 생겼습니다.</li>
<li>해당 행은 삭제하였습니다.</li>

#### 🏷️추가 전처리
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/b67d99d7-2229-4e2e-8a7d-f380d6d3b242' width='700px'>

<li>해당 코드를 통해서 각 독립변수의 극단적인 값(이상치)들을 제거하였습니다.</li>

#### 1차 전처리 완료

<li>1차 전처리 전 데이터들의 사분위 표이다.</li>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/7bc22b93-5242-4dc2-af37-73ccee4a31ec' width='700px'>
<li>1차 전처리를 완료한 후의 데이터들의 사분위 표이다. </li>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/01a2a9db-349a-4f13-b988-eb6c8cfbba98' width='700px'>

#### 1차 전처리 전후 비교
<li>1. 전체적으로 정상범위를 벗어나는 데이터들이 삭제 되었습니다.</li>

#### 📍Cycle 1 최초 훈련
#### 📝 Cycle 1 결과
1. Multivariate Linear Regression Model  
MSE: 7.7953, RMSE: 2.7920, <strong>R2: 0.7308</strong>  

2. Polynomial Regression Model  
MSE: 6.7137, RMSE: 2.5911, MSLE: 0.0440, RMSLE: 0.2098, <strong>R2: 0.7681</strong>  

다음 Cycle에서는 OLS와 VIF를 확인해서 다중 공선성을 해소 해보도록 하겠습니다.

#### 📍Cycle 2 다중 공선성 조정
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/c259e58b-dbb2-41f2-9328-aa177ab22c72' width='700px'>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/f5651e57-83ce-4989-917d-e8ae273f552c' width='700px'>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/c68e9024-2c57-4da2-ae19-2b406fa2c9c2' width='700px'>
<li>종속변수와 각각의 독립변수들의 연관성을 확인 해보았을 때, 도메인 지식으로도 쉽게 예측 가능한 결과인 distance_km와 연관성이 제일 높았습니다.</li>
<li>그리고 반대로 passenger_count가 연관성이 제일 낮았습니다.</li>
<li>OLS를 확인 했을 떄에도 P-value의 값이 문제가 되는 독립변수들은 없습니다.</li>
<li>VIF를 확인 했을 때엔 pickup_longitude, pickup_latitude, dropoff_longitude, dropoff_latitude 간의 다중 공산성이 매우 높았습니다.</li>
<li>그 이유가 4개의 독립변수를 이용하여 distance_km 라는 독립변수를 만들어 내었기 때문입니다.</li>

<span>∴ pickup_longitude, pickup_latitude, dropoff_longitude, dropoff_latitude 독립변수를 삭제하도록 하겠습니다.</span>

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/d0d907cd-91b4-465a-b7ce-cb493edef32d' width='700px'>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/5a168d39-4886-4f10-87b8-1092cf756dfc' width='700px'>
<li>4개의 독립변수를 삭제 후 P-value의 문제점이 보이지 않았습니다.</li>
<li>다중 공선성을 확인 했을 때에도 해소된 것을 확인 할 수 있습니다.</li>

<li>다시 훈련을 시켜보도록하겠습니다.</li>

#### 📝Cycle 2 결과
1. Multivariate Linear Regression Model  
MSE: 7.9817, RMSE: 2.8252, <strong>R2: 0.7243</strong>  

2. Polynomial Regression Model  
MSE: 7.6954, RMSE: 2.7741, MSLE: 0.0487, RMSLE: 0.2206, <strong>R2: 0.7302</strong>  

<li>다중 공선성을 해소하며 독립변수들을 삭제 했기 때문에 점수가 미세하게 조금씩 떨어졌습니다.</li>
<li>다음은 독립변수와 종속변수의 분포를 확인하고 필요 시 분포를 조정해보도록 하겠습니다.</li>

#### 📍 Cycle 3 분포 확인 후 조정
<li>먼저 독립변수와 종속변수의 분포를 확인 했다.</li>
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/ec854dae-8440-4f93-8904-30910c8531f3' width='700px'>
<li>종속변수는 yeo-jonhson 변환을 하여 분포를 맞춰주도록 하고, 독립변수 distance_km는 로그 치환을 사용하여 분포를 맞춰주도록 하겠습니다.</li>

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/dc47ee40-4ce6-4765-8395-c41cae5396ba' width='700px'>
<li>분포를 조정하여 종속변수와 독립변수의 분포를 정규분포화 했습니다.</li>
<li>다음으론 분포를 조정한 데이터 세트로 훈련을 시켜보도록 하겠습니다.</li>

#### 📝 Cycle 3 결과
1. Polynomial Regression Model 
MSE: 0.2823, RMSE: 0.5313, R2: 0.7182

<li>Polynomial Regression을 사용하여 degree=7일 때, R2 점수가 0.7182로 제일 높았습니다.</li>
<li>다음으로는 과적합을 확인 해보도록 하겠습니다.</li>

#### Cycle 4 과적합 확인
<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/39aa60e5-96df-404f-8491-4400961d3019' width='700px'>

#### 📝 Cycle 4 결과
<li>예측 데이의 로스값과 검증 데이터의 로스값이 거즌 일치하는 형태를 나타냅니다.</li>
<li>이로 인해 해당 훈련에는 과적합이 없었다는 것을 알 수 있습니다.</li>



#### 📝 Total Result
- 해당 데이터 세트는 선형성을 뛰며 Polynomial Regression을 사용 했을 떄 점수가 제일 높았습니다.