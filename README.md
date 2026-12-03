# anaconda-study2
2026112940강윤성
 
 이번 실습에서는 GitHub에 공개된 오픈소스 프로젝트인 PyTorch Image Models를 활용하여 이미지 분류 모델을 실행하였다. 오픈소스 프로젝트를 실행하기 위해 프로젝트에서 요구하는 Python 버전과 패키지 라이브러리를 확인하고, 이에 맞는 실행 환경을 구축했다. 또한 사전 학습된 이미지 분류 모델을 이용하여 입력 이미지가 어떤 객체에 해당하는지 예측하는 과정을 수행하였다.
 독립적인 python 가상환경을 생성하고 Github에서 오픈소스 프로젝트를 내려받아 실행 환경을 구축하는 것을 목표로 하였으며 mobilNewV3 large 100 모델을 활용하여 수업에서 사용한 이미지가 아닌 새로운 이미지 5개를 분류하고 각 이미지에 대한 예측결과를 확인하고자 하였다.
 먼저 새로운 실습 폴더인 condastudy2를 생성하고 해당 폴더로 이동하였다.
 <img width="569" height="306" alt="image" src="https://github.com/user-attachments/assets/635666e0-fa27-4a42-b61f-c362a39506be" />
 새롭게 생성한 condastudy2 폴더에서 GitHub에 공개된 Hugging Face의 PyTorch Image Models 저장소를 Clone하였다. 이를 통해 이미지 분류 모델 실행에 필요한 소스 코드와 관련 파일을 로컬 환경으로 가져왔다.
 <img width="569" height="95" alt="image" src="https://github.com/user-attachments/assets/4d485e8b-70f3-41b3-8da0-923834d5ca68" />
프로젝트 실행을 위해 Conda를 이용하여 timm2라는 이름의 새로운 가상환경을 생성하였다. Python 버전은 3.12로 설정하였으며, 생성한 가상환경을 활성화하였다.
<img width="569" height="79" alt="image" src="https://github.com/user-attachments/assets/2981268e-0a70-497e-9f42-d3432d42a7a3" />
<img width="569" height="89" alt="image" src="https://github.com/user-attachments/assets/1b14ebb4-4341-4563-be52-3683e8421f79" />

복제한 프로젝트 폴더로 이동한 후 requirements.txt 파일을 이용하여 프로젝트 실행에 필요한 패키지를 설치하였다.
<img width="569" height="72" alt="image" src="https://github.com/user-attachments/assets/c8d71b00-b78d-4a96-b005-b9acd5d0c7b7" />
프로젝트 최상위 경로에 images 폴더를 생성하고, 분류할 이미지 5개를 저장하였다. 이후 MobileNetV3 Large 100 모델을 사용하여 이미지 분류를 진행하였다.
<img width="569" height="20" alt="image" src="https://github.com/user-attachments/assets/14f7ca5c-7190-40a0-99f6-616dd0954203" />

<img width="569" height="483" alt="image" src="https://github.com/user-attachments/assets/e2a13615-713a-42d4-a616-426a218a1250" />

<img width="569" height="367" alt="image" src="https://github.com/user-attachments/assets/5239dd02-24dc-42ff-a482-fb042b6347f2" />

MobileNetV3 Large 100 모델을 이용하여 새로운 이미지 5개에 대한 분류를 진행하였다. 각 이미지에 대해 모델이 예측한 객체의 이름과 확률을 확인하였다.
이번 실습을 통해 오픈소스 프로젝트는 단순히 GitHub에서 소스 코드를 내려받는 것만으로 실행할 수 있는 것이 아니라, 프로젝트의 구조와 실행에 필요한 환경을 먼저 파악해야 한다는 것을 느꼈다. 앞으로 다른 오픈소스 프로젝트를 활용할 때도 README와 requirements.txt를 먼저 확인하고, 필요한 환경을 직접 구성하여 실행해 보는 습관을 들여야겠다고 생각했다.


