#### convert_imageset 툴이 있는데 이미지 넣으면 lmdb로 바꿔줌
##### // Usage:
##### //   convert_imageset [FLAGS] ROOTFOLDER/ LISTFILE DB_NAME
#### LISTFILE의 구조는 그냥 파일명 라벨 나열
##### formula1.png 7
##### formula2.png 14

### 그래서 우리가 해야할것
#### 1. 이미지 사이즈 64x64(?)로 통일
#### 2. 레이텍 기호마다 라벨 부여(정수)
#### 3. LISTFILE 만들기
#### 4. 디비만들기
#### 5. 솔버 돌려서 모델 만들기
#### 6. Notebook Examples - ImageNet classification 보고 분류
#### + 6번보면 Classifier라는 파이썬 인터페이스를 쓰고 있는데, Detector를 쓰면 슬라이딩 윈도우도 해주는것 같은데 아직 안써봐서 정확히는;;
