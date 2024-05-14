## 📃 선형 회귀 분석 프로젝트

### 🚕 우버 운행요금 회귀 분석 프로젝트

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/47559b38-d92a-4e5e-afe0-be8c6b5b46d0'  width='700px'>


#### 🏷️ 데이터 세트 주제
<li>이 프로젝트에서 탑승한 위도, 경도와 하차한 위도,경도 등의 독립변수들로 종속변수(운행요금) 대한 예측하려고 합니다.</li>


#### 🏷️ 독립변수 설명
<li>key: 각 운행의 고유 식별 코</li>
<li>Fare_amount: 운행 요금</li>
<li>pickup_datetime: 미터기가 작동된 날짜 및 시</li>
<li>passenger_count: 승객 </li>
<li>pickup_longitude: 승차한 경도 </li>
<li>pickup_latitude: 승차한 위도 </li>
<li>dropoff_longitude: 하차한 경도</li>
<li>dropoff_latitude: 하차한 위도</li>



#### 데이터 세트  

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/ffec0a26-45cc-48ba-a235-0116a6e85d2a' width='700px'>

#### 전처리 작업

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/553924a2-16b3-4510-bac9-ffa8a07f34bd' width='700px'>
<li>결측치가 dropoff_longitude, dropoff_latitude에 각각 1개씩 있었습니다.</li>
<li>중복치는 없었습니다.</li>
<li>결측치가 매우 적었기 때문에 결측치가 있는 행을 삭제 했습니다.</li> 

<img src='https://github.com/qnsekddl1/Machine_Learning_Project/assets/156397913/d3815247-85b0-4c2b-878e-37d013840f56' width='700px'>
<li>도메인 지식을 활용하여 필요하지 않는 독립변수들에 대해선 삭제를 하였습니다.<li>