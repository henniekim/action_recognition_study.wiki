# Table
  
  

  | #file | 1 | 2 | 3 | 4
-- | -- | -- | -- | -- | --
Abuse 1 | 57 | 14 | 14 | 14 | 15
Arrest 2 | 46 | 12 | 11 | 12 | 11
Arson 3 | 53 | 13 | 13 | 13 | 14
Assault 4 | 52 | 13 | 13 | 13 | 13
Burglary   5 | 102 | 26 | 25 | 26 | 25
Explosion   6 | 54 | 14 | 13 | 14 | 13
Fighting   7 | 72 | 18 | 18 | 18 | 18
Normal_Videos_event   8 | 950 | 238 | 237 | 238 | 237
RoadAccidents   9 | 157 | 39 | 39 | 39 | 40
Robbery   10 | 170 | 43 | 42 | 43 | 42
Shooting   11 | 57 | 14 | 14 | 14 | 15
Shoplifting   12 | 64 | 16 | 16 | 16 | 16
Stealing   13 | 144 | 36 | 36 | 36 | 36
Vandalism   14 | 67 | 17 | 17 | 17 | 16
total | 2045 | 513 | 508 | 513 | 511



* 각 label별 평균 프레임 수  
![image](https://user-images.githubusercontent.com/33209778/43762263-6b3046dc-9a62-11e8-9d32-1a0289f8c7e4.png)
  

# File list
[file list.txt](https://github.com/henniekim/action_recognition_study/files/2259474/trimmed_ucfcrimes-list.txt)
  
## split file  
[ucfcrimes1.txt](https://github.com/henniekim/action_recognition_study/files/2260934/ucfcrimes1.txt)  
[ucfcrimes2.txt](https://github.com/henniekim/action_recognition_study/files/2260935/ucfcrimes2.txt)  
[ucfcrimes3.txt](https://github.com/henniekim/action_recognition_study/files/2260936/ucfcrimes3.txt)  
[ucfcrimes4.txt](https://github.com/henniekim/action_recognition_study/files/2260937/ucfcrimes4.txt)  

## csv file
[전체 리스트(flow frame 경로) & classification용 50개 분할 리스트](https://github.com/henniekim/action_recognition_study/files/2265152/Trimmed_UCF_Crimes_list_csv.zip)  
  
[Trimmed_UCF_Crimes_training_test.zip](https://github.com/henniekim/action_recognition_study/files/2268546/Trimmed_UCF_Crimes_training_test.zip) - label 0 부터 시작

## tsn-torch
RGB 학습 명령어  
```
ucf101 RGB 
/datahdd/Dataset/Trimmed_UCF_Crimes/trimmed_ucfcrimes_trainingset.txt
/datahdd/Dataset/Trimmed_UCF_Crimes/trimmed_ucfcrimes_testset.txt
--arch BNInception --num_segments 10 --gd 20 --lr 0.001 --lr_steps 30 60 --epochs 100 -b 16 -j 2 --dropout 0.8
--snapshot_pref ucf101_bninception_
```