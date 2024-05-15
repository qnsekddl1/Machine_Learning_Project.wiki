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

#### 🏷️ OLS와 다중 공선성, Correlation을 확인

<img src='' width='400px'>
<img src='' width='400px'>
<img src='' width='400px'>