# Trimmed UCF Crimes
## UCF Crimes and temporal annotation  
- UCF Crimes dataset은 UCF (University of Central Florida)에서 발표하였으며,  
13종류의 범죄 영상과 평범한 영상을 포함하고 있다.  
- 각 클래스는 Abuse, Arrest, Arson, Assault, Road accident, Burglary, Explosion,  
Fighting, Normal, Rob-bery, Shooting, Stealing, Shoplifting, Vandalism으로 총 14개이다.  
- 각 영상은 다양한 길이로 구성되어 있으며,  
특정한 비정상적 상황을 담고 있지만 어느 시점에서 그 행동이 발생했는지 여부는 알 수 없다.
- 따라서, Action Classification을 위해 UCF Crimes 전체 영상에 대해 temporal annotation을 진행하였다.

## 각 label별 평균 프레임 수  
![image](https://user-images.githubusercontent.com/33209778/45474945-f12b3f00-b775-11e8-96ab-3f85f54919f4.png)
  
## temporal annotation csv file for UCF Crimes dataset(UCF Crimes -> Trimmed UCF Crimes)  
[UCF Crimes temporal annotation.txt](https://github.com/henniekim/action_recognition_study/files/2378218/UCF.Crimes.temporal.annotation.txt)
  
## training/test set list  
[trim_shooting_re_trainingset.txt](https://github.com/henniekim/action_recognition_study/files/2378278/trim_shooting_re_trainingset.txt)
[trim_shooting_re_testset.txt](https://github.com/henniekim/action_recognition_study/files/2378279/trim_shooting_re_testset.txt)  
각 클래스 당 50 videos, 총 700 videos  

  | Training | Test | sum
:--: | :--: | :--: | :--:
Abuse | 37 | 13 | 50
Arrest | 38 | 12 | 50
Arson | 37 | 13 | 50
Assault | 38 | 12 | 50
Burglary | 37 | 13 | 50
Explosion | 38 | 12 | 50
Fighting | 37 | 13 | 50
Normal | 38 | 12 | 50
RoadAccid. | 37 | 13 | 50
Robbery | 38 | 12 | 50
Shooting | 37 | 13 | 50
Shoplifting | 38 | 12 | 50
Stealing | 37 | 13 | 50
Vandalism | 38 | 12 | 50
Total | 525 | 175 | 700

  
