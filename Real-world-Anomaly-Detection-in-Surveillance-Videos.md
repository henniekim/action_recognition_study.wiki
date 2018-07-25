# Real-world Anomaly Detection in Surveillance Videos

## Related Works
**Anomaly detection**
- Datta et al [Detect human violence by exploiting motion and limbs orientation of people]()
- Kooij et al [Video and audio data to detect aggressive actions in surveillance video]()
- Gao et al [Violent flow descriptors to detect violence in crowd videos]()
- Mohammadi et al [A new behavior heuristic based approach to classify violent and non-violent videos]()

## Proposed Method 
### Multiple Instance Learning
- At least one of these instances contains the anomaly.
- In the negative bag, none of the instances contain an anomaly.

## Dataset
UCF Crime
- long untrimmed surveillance video로 구성 
- abuse, arrest, arson, assault, accident, burglary, explosion, fighting, robbery, shooting, stealing, shoplifting and vandalism 13개의 label로 구성됨
- 10명의 computer vision expertise에게 annotating을 맡긴 후 결과를 평균냄
- training set 800 normal, 810 anomalous videos
- testing set 150 normal, 140 anomalous videos
- 몇몇 비디오는 multiple anomalies를 가짐

## Experiments

## 이 논문을 직접 REFER한 프로젝트
1. [Prediction of Anomalous Activities In A Video](https://www.irjet.net/archives/V5/i3/IRJET-V5I3819.pdf)