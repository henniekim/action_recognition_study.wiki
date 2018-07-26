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
- [Hinge loss](https://en.wikipedia.org/wiki/Hinge_loss) function
- At least one of these instances contains the anomaly.
- In the negative bag, none of the instances contain an anomaly.
### Deep MIL Ranking Model
- Anomalous behavior는 주관적(subjective)이고 사람 마다 매우 크게 변할 수 (can vary largely)있어 정의 하기 어려움
- 기존 anomaly detection은 classification이 아니라 low likelihood pattern detection으로 취급됨 
- 제안하는 방법은 regression 문제로 다룸 : Anomalous video segments가 normal segments 보다 높은 anomaly score를 갖게 하고 싶음
- Segment-level annotation을 모르기 때문에 아래와 같은 object function 이용  
![eqn4](http://latex.codecogs.com/svg.latex?%5Cmax_%7Bi%5Cin%5Cmathcal%7BB%7D_a%7Df%28%5Cmathcal%7BV%7D_a%5Ei%29%3E%5Cmax_%7Bi%5Cin%5Cmathcal%7BB%7D_n%7Df%28%5Cmathcal%7BV%7D_n%5Ei%29)  
- positive bag에 있는 가장 높은 점수에 해당하는 segment는 anomalous segment가 될 가능성이 높고 (most likely to be true positive instance ), negative bag에 있는 가장 높은 점수에 해당하는 segment는 실제로 정상(normal)비디오 이지만 그 중에서는 가장 비정상과 유사한 것 처럼 보이는 segment임
- 위에서 언급한 negative instance는 anomaly detection에서 false alarm을 발생시킬 가능성이있기 때문에(정상 비디오이지만 비정상 비디오와 유사하기 때문에), hard instance로 취급된다.
- 따라서 위의 수식을 이용하여 positive instances와 negative instance를 anomaly score 관점에서 가장 멀리 떨어뜨릴 필요가 있고 이를 반영한 ranking loss in the hinge-loss formulation은 다음과 같다.  
![rankingloss](http://latex.codecogs.com/svg.latex?l%28%5Cmathcal%7BB%7D_a%2C%5Cmathcal%7BB%7D_n%29%3D%5Cmax%280%2C1-%5Cmax_%7Bi%5Cin%5Cmathcal%7BB%7D_a%7Df%28%5Cmathcal%7BV%7D_a%5Ei%29%2B%5Cmax_%7Bi%5Cin%5Cmathcal%7BB%7D_n%7Df%28%5Cmathcal%7BV%7D_n%5Ei%29%29)

### Bags Formations
- 각 비디오를 겹치지 않는(non-overlapping) 같은 개수의 temporal segments로 나눔, 그리고 이 segments를 bag instances로 사용.
- 각 video segment에 대해 3DConv feature를 추출함
- 
## 4. Dataset
### Previous Dataset
- UMN : 5 단계의 비디오로 구성됨, 사람들이 돌아다니고 어느 시점에 서로 다른 방향으로 달린다. 비정상 상황은 오직 달리기만으로 characterized 됨
- UCSD Ped1 Ped2 : 각 70, 28개의 surveillance 비디오 포함. 오직 한 장소에서만 촬영됨. 실제 환경을 잘 반영하지 못함
- Avenue : 37개의 비디오로 이루어짐. UCSD 처럼 오직 한 장소에서만 촬영됨. 일부 비정상 상황은 비현실적이다 (ex. throwing paper)
- Subway Exit / Subway Entrance : 각각 하나의 긴 surveillance 비디오. Walking in the wrong direction / skipping payment 등의 단순한 anomalies 캡쳐
- BOSS : train에 탑재된 surveillance 카메라로 촬영. harassment, person with a disease, panic situation, + normal video 로 이루어짐. 모든 anomalies는 배우들이 연기함. 
- Abnormal Crowd : crowd scene-only 31개의 비디오. 비정상 행동의 다양성이 부족하고, 일부는 비현실적이다.

### UCF Crime
- long untrimmed surveillance video로 구성 
- abuse, arrest, arson, assault, accident, burglary, explosion, fighting, robbery, shooting, stealing, shoplifting and vandalism 13개의 label로 구성됨
- 10명의 computer vision expertise에게 annotating을 맡긴 후 결과를 평균냄
- training set 800 normal, 810 anomalous videos
- testing set 150 normal, 140 anomalous videos
- 몇몇 비디오는 multiple anomalies를 가짐  
![ucfcrime](https://user-images.githubusercontent.com/33209778/43184821-dbe89b2e-9024-11e8-99b2-90abad87a4cb.png)

## 5. Experiments
### Implementation detail
- C3D 네트워크의 FC6레이어에서 visual feature를 추출함
- 비디오 프레임을 240 x 320 으로 resize 하고, frame rate 30으로 고정함
- 16 frame 마다 C3D feature를 추출  
input [4096D]  
[ReLU]  
[fc1 512]  
[dropout 0.6]  
[fc2 32]  
[dropout 0.6]  
[Sigmoid]  
[fc3 1]   
- Adagrad 0.001, Lambda1 = Lambda2 = 8 x 10e-5, Lambda3 = 0.01
- 각 비디오를 32개의 겹치지 않는 segment로 나눔 (실험 값)
- multi-scale overlap도 고려했지만, 실험 결과 잘 나오지 않았다.
- 임의로 30의 p / n bag을 선택하여 mini batch로 사용
- eq 6, 7의 loss를 계산, whole batch에 대해 loss를 back-propagate함

### Comparison with the state-of-the-art
### Analysis of the Proposed Method
### Anomaly Activity Recognition Results
- 각 이벤트 당 50개의 비디오를 사용 / 각 75:25 비율로 train:test를 나눔
- C3D Baseline (23%) / TCNN Baseline (28.4%) -> 이 Baseline을 타겟으로 진행해봐도 좋을듯!
## 6. 이 논문을 직접 REFER한 프로젝트
1. [Prediction of Anomalous Activities In A Video](https://www.irjet.net/archives/V5/i3/IRJET-V5I3819.pdf)