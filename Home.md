# Action Recognition Study (Curating)
## 1. Introduction
이 페이지는 'Action Recognition' 연구를 위해 작성되었습니다. 소개되는 링크들은 모두 연구 목적으로만 사용되었음을 알립니다.  
This page is a collection to study 'Action Recognition'. Notice that following links are used only for study purpose.  
우선적인 목표는 일상적인 상황에서 발생할 수 있는 사고, 화재 등을 감지하는 비디오 감시 시스템을 개발하는 것입니다.  
Our main goal is to develop a surveillance system which detect accidents, fire etc..

## 2. Data set

### 2.1 Video Surveillance
1. [i-LIDs](https://www.gov.uk/guidance/imagery-library-for-intelligent-detection-systems) : 영국 정부에서 진행 -> 현재는 [CPNI](https://www.bre.co.uk/page.jsp?id=2770)에서 test 만 진행 / 원래 데이터 자체도 유료 구매 해야함. / 현재 진행 불가 -> BRE 담당자에게 데이터셋 구매 가능을 안내 받음 -> [application form](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/143872/ilids-dataset-application.pdf) / 
Unfortunately BRE do not distribute the datasets. To obtain them, please forward a completed application form to DCD@directcorporatedesign.co.uk (you may need to check the cost and other details with DCD first as this was set up by the Home Office [CAST](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/143872/ilids-dataset-application.pdf) [now integrated with [Dstl](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/143872/ilids-dataset-application.pdf)], and not BRE).

 
2. [i-LIDs tracking set](http://www.eecs.qmul.ac.uk/~xiatian/downloads_qmul_iLIDS-VID_ReID_dataset.html) -> 멀티 카메라 트래킹용이라 우리 목적이랑은 별로 잘 안맞을듯 
2. [TRECVID_2007-9](https://www-nlpir.nist.gov/projects/trecvid/SV.2010.forms/) : 양식 작성 필요 **회신 대기중**
3. [TRECVID](https://www-nlpir.nist.gov/projects/trecvid/) 여기가 메인, 각종 컨테스트 진행 
4. [Yahoo Flickr Creative Commons 100M](https://webscope.sandbox.yahoo.com/catalog.php?datatype=i&did=67&guccounter=1) - [아마존 AWS](https://us-east-2.console.aws.amazon.com/console/home?region=us-east-2) 계정 필요. - [[paper]](https://webscope.sandbox.yahoo.com/files/W14-5406.pdf)
5. [KISA](https://www.kisa.or.kr/notice/press_View.jsp?mode=view&p_No=8&b_No=8&d_No=1497) (한국) KISA 지능형 CCTV 성능 평가 - [[안내 PDF]](https://www.kisis.or.kr/common/proc/kisis/bbs/28/fileDownLoad/1882.do) 배포용 - 시험용 - 인증용 3단계로 이루어짐: **배회 침입** 유기 쓰러짐 싸움 방화 6 카테고리 분류 (볼드체는 필수 항목) / 배포용 DB의 양이 많지 않아 실험 진행에 어려움이 많을 듯 
6. [VIRAT Video Dataset](http://www.viratdata.org/) 차량 관련 surveillance 데이터 - 왜 인지 모르겠지만 압축파일이 손상됨, 메일 보냄 회신 대기중 
7. [VIOLENT SCENES DATASET](https://www.technicolor.com/dream/research-innovation/violent-scenes-dataset) - 메일보내고 회신대기중
8. [UCF-crime](http://crcv.ucf.edu/projects/real-world/)  
![](https://user-images.githubusercontent.com/33209778/43184821-dbe89b2e-9024-11e8-99b2-90abad87a4cb.png)

### 2.2 Human Action 
1. [Kinetics-400](https://deepmind.com/research/open-source/open-source-datasets/kinetics/) - 400개 action / 10초 비디오 [[paper]](https://arxiv.org/pdf/1705.07750.pdf)
2. [Moments in Time](http://moments.csail.mit.edu/) - 330개 action / 3초 비디오 80만개 [[paper]](http://moments.csail.mit.edu/data/moments_paper.pdf)
3. [UCF-101](http://crcv.ucf.edu/data/UCF101.php) - 101개 action /  1)Human-Object Interaction 2) Body-Motion Only 3) Human-Human Interaction 4) Playing Musical Instruments 5) Sports. 
4. [HMDB-51](http://serre-lab.clps.brown.edu/resource/hmdb-a-large-human-motion-database/#Downloads)
5. [Youtube-BB](https://research.google.com/youtube-bb/) - [[paper]](https://arxiv.org/pdf/1702.00824)
 

## 3. Related Works

### 3.1 Papers about video 

1. temporal segment network - [[code]]() [[paper]]()
2. C3D - [[code]]() [[paper]]()
3. pseudo-3D residual network (P3D) - [[code]]() [[paper]]()
4. TRN - [[code]]() [[paper]]()
5. non-local neural networks]() - [[code]]() [[paper]]()
6. Inception-ResnetV2 - [[code]]() [[paper]]()
7. ARTNet - [[code]]() [[paper]]()

### 3.2 Papers about surveillance
1. [Real-Time Action Detection in Video Surveillance using Sub-Action Descriptor with Multi-CNN]
(https://arxiv.org/pdf/1710.03383) [2017] 아카이브지만 우리가 하려는거랑 가장 비슷한 듯  
2. [Violent Interaction Detection in Video Based on Deep Learning](http://iopscience.iop.org/article/10.1088/1742-6596/844/1/012044/meta) TSN 적용, 기존 방법 서술 보는중
3. [Action Recognition for Surveillance Applications Using Optic Flow and SVM](https://link.springer.com/chapter/10.1007/978-3-540-76390-1_45) 2007년 논문 조금 오래되었지만, application으로 scope 잘 좁혀서 적용한듯 
4. [A computationally efficient approach to indoor/outdoor scene classification](https://ieeexplore.ieee.org/abstract/document/1047420/) 이것 또한 매우 옛날 거지만... outdoor / indoor인 지 분류
5. [Human detection in surveillance videos and its applications - a review](https://asp-eurasipjournals.springeropen.com/track/pdf/10.1186/1687-6180-2013-176) surveillance 관련 리뷰 논문 - 특히 human detection에 초점이 맞춰져 있음 (surveillance의 다양한 application 들을 생각해볼 수 있음 - gait, gender classification, abnormal event, fall detection, person counting...)
6. [Video Understanding: From Video Classification to Captioning](http://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=26&ved=2ahUKEwisgIv3zrbcAhWWd94KHUw8DKc4FBAWMAV6BAgFEAI&url=http%3A%2F%2Fcs231n.stanford.edu%2Freports%2F2017%2Fpdfs%2F709.pdf&usg=AOvVaw0CXFRO76-YhUKmLLQNlZdk) Video classification의 application을 찾아본 것, 정식으로 출판된 paper는 아닌듯 (CS231n final 프로젝트로 진행한 학생들의 paper인듯) C3D + LSTM 기법을 사용하여 Video에 captioning을 함.
7. [Real-world Anomaly Detection in Surveillance Videos](http://crcv.ucf.edu/projects/real-world/)   
CVPR2018 논문 dataset은 ucf-crime (보는중) [논문](http://openaccess.thecvf.com/content_cvpr_2018/papers/Sultani_Real-World_Anomaly_Detection_CVPR_2018_paper.pdf)  
[code link](https://github.com/WaqasSultani/AnomalyDetectionCVPR2018)   : 이 논문에 대한 정리는 [여기](https://github.com/henniekim/action_recognition_study/wiki/Real-world-Anomaly-Detection-in-Surveillance-Videos)에서 진행하자.

### 3.3 Collections
1. [Awesome action recognition](https://github.com/jinwchoi/awesome-action-recognition) - 사람 액션 관련 다 있음 !! 
2. [Deep Learning for Videos: A 2018 Guide to Action Recognition](http://blog.qure.ai/notes/deep-learning-for-videos-action-recognition-review) - **이건 꼭 봐야 한다 비디오를 위한 딥러닝, 방법론이 매우 잘 소개되어 있다.** - 여기서 소개하는 논문은 꼭 숙지하도록 하자 

## 4. Progress

- 데이터 셋 조사 (~2018.07.20)
- 관련 기술 조사 (~2018.07.20)
- Video Surveillance 분야로 한정하여 선행 기술 survey (~2018.07.27)
- UCF-CRIME temporal annotation 진행 중
- UCF-CRIME Data parsing : [참조](https://github.com/yjxiong/temporal-segment-networks/wiki/Working-on-custom-datasets.)
- TRN training 중
- TSN training 중 

## 5. Miscellaneous
1. [URL 형식에 맞게 변형해주는 사이트](https://www.url-encode-decode.com/)
1. [URL을 통해 수식을 이미지로 변형해주는 사이트](http://latex.codecogs.com/svg.latex?)
- 먼저 1번 사이트에 LaTeX 수식을 입력한다.
- encode 버튼을 눌러 해당 수식을 URL format에 맞게 변경한다.
- 2번 사이트의 ?뒤에 해당 양식을 붙여넣는다. 