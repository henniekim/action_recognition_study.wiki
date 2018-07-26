# Real-world Anomaly Detection in Surveillance Videos
## 1. Introduction
## 2. Related Works
### Anomaly detection
- Datta et al [Detect human violence by exploiting motion and limbs orientation of people]()
- Kooij et al [Video and audio data to detect aggressive actions in surveillance video]()
- Gao et al [Violent flow descriptors to detect violence in crowd videos]()
- Mohammadi et al [A new behavior heuristic based approach to classify violent and non-violent videos]()

## 3. Proposed Method 
### Multiple Instance Learning
- At least one of these instances contains the anomaly.
- In the negative bag, none of the instances contain an anomaly.
### Deep MIL Ranking Model
- Anomalous behavior는 주관적(subjective)이고 사람 마다 매우 크게 변할 수 (can vary largely)있어 정의 하기 어려움
- 기존 anomaly detection은 classification이 아니라 low likelihood pattern detection으로 취급됨 
- 제안하는 방법은 regression 문제로 다룸 : Anomalous video segments가 normal segments 보다 높은 anomaly score를 갖게 하고 싶음  
![rankingloss](http://latex.codecogs.com/svg.latex?l%28%5Cmathcal%7BB%7D_a%2C%5Cmathcal%7BB%7D_n%29%3D%5Cmax%280%2C1-%5Cmax_%7Bi%5Cin%5Cmathcal%7BB%7D_a%7Df%28%5Cmathcal%7BV%7D_a%5Ei%29%2B%5Cmax_%7Bi%5Cin%5Cmathcal%7BB%7D_n%7Df%28%5Cmathcal%7BV%7D_n%5Ei%29%29)

### Bags Formations
- 각 비디오를 겹치지 않는(non-overlapping) 같은 개수의 temporal segments로 나눔, 그리고 이 segments를 bag instances로 사용.
- 각 video segment에 대해 3DConv feature를 추출함
- 
## 4. Dataset
### UCF Crime
- long untrimmed surveillance video로 구성 
- abuse, arrest, arson, assault, accident, burglary, explosion, fighting, robbery, shooting, stealing, shoplifting and vandalism 13개의 label로 구성됨
- 10명의 computer vision expertise에게 annotating을 맡긴 후 결과를 평균냄
- training set 800 normal, 810 anomalous videos
- testing set 150 normal, 140 anomalous videos
- 몇몇 비디오는 multiple anomalies를 가짐  
![](https://user-images.githubusercontent.com/33209778/43184821-dbe89b2e-9024-11e8-99b2-90abad87a4cb.png)

## 5. Experiments

## 6. 이 논문을 직접 REFER한 프로젝트
1. [Prediction of Anomalous Activities In A Video](https://www.irjet.net/archives/V5/i3/IRJET-V5I3819.pdf)