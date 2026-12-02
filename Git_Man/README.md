# Git은 파일의 변경 이력을 내 컴퓨터에 기록하고 관리한다.

GitHub은 그 저장소를 인터넷에 보관하고 다른 사람과 공유하는 원격 서비스이다.

Repository(저장소): 파일과 변경 이력을 관리하는 공간

Commit(커밋): 특정 시점의 변경 사항을 저장한 기록

Branch(브랜치): 기존 작업과 분리해서 변경하는 작업 줄기

Remote(원격 저장소): GitHub에 있는 저장소, 기본 원격 이름으로 origin을 흔히씀

Stage(스테이징): 다음 커밋에 포함할 파일과 변경 사항을 고르는 단계


## 1. Git 설치 확인 및 사용자 정보 설정

git --verison

커밋 작성자 이름과 이메일도 설정함
get config --global user.name "devops"
get config --global user.email "euihwanscott@gmail.com"

설정 값은 아래 명령어로 확인
get config --global --list


## 2. 기존 프로젝트 폴더를 로컬 저장소로 만들기

cd (project 경로)

위 설정 경로 저장소를 초기화 하고 기본 브랙치를 main으로 만듬
git init -b main

변경 상태 확인
git status

Git에 올리면 안되는 비밀번호, 토큰, 개인 설정 파일은 .gitignore로 제외


## 3. 첫 커밋 만들기

git add . ( .은 현재 폴더의 변경 파일을 추가하라는 뜻)

git status

커밋을 만들때
git commit -m "Initial commit" 
=> -m 뒤에는 짧게 내용 작성


## 4. Github에 빈 저장소 만들고 연결하기

repositories 생성후 해당 레포지토리 https 주소 복사후
git remote add origin https~~~.git

등록한 주소 확인
git remove -v

첫 커밋 올리기
git push -u origin main
(1) origin : 등록한 원격 저장소를 가리킴
(2) main : 올릴 브랜치 이름
(3) -u : 로컬 main과 원격 origin/main 을 연결함. 이후에는 보통 git push 만 해도됨


## 5. 브랜치에서 기능 작업하기

git switch -c feature/login  (자유변경)
=> 이 명령어는 feature/login 이라는 브랜치를 새로 만들고 그 브랜치로 이동하는것이다

git branch
=> *별표 붙은것이 현재 브랜치

git status
git add . 
git commit -m "Add login page"

git push -u origin feature/login


## 6. 다른 사람의 변경 사항 가져오기 ( PULL )

git switch main
git pull
=> 첫 push 에서 -u로 브랜치 연결해두었다면 현재 브랜치의 원격 변경을 가져온다.

( 첫 연결시 아래와 같이 명시)
git pull origin main


git pull은 원격 변경을 가져오는 fetch와 그 변경을 현재 브랜치에 통합하는 작업을 함께한다.
https://git-scm.com/docs/git-pull


내 작업중인 변경과 원격 변경이 같은 부분을 수정했다면 충돌(Conflict)이 발생할 수 있음.

이때 git status로 충돌 파일 확인하고, 파일 안의 충돌 표시를 직접 정리 후 스테이징 및 커밋해야함

( 해결 방법)

git status 

#충돌 파일 편집 해결

git add (충돌해결한 파일)

git commit


## 7. 매일 쓰는 기본 작업 흐름

(1) 기존 원격 저장소에서 작업을 시작시 먼저 최신 main 가져옴

git switch main

git pull

git switch -c feature/(작업이름)

(2) 파일 수정한 뒤 커밋하고, Github로 브랜치 올림

git add .

git commit -m "(description)"

git push -u origin feature/(작업이름)

(3) 다음 github에서 PR을 만들고 병합. 병합이 끝나면 로컬 main을 다시 최신화

git switch main

git pull


##
이미 github 저장소가 만들어져있다면 새로 git init 하지않고 다음처럼 복제할수도 있음

git clone https://github.com/USERNAME/REPOSITORY.git

cd REPOSITORY

=> clone은 원격저장소와 이력을 내 컴퓨터로 복사하고, 보통 origin 연결도 설정함



# 별첨

자주 식별되는 오류

(1) remote origin already exists

=> 이미 origin이 등록된 상태. git remote -v로 확인하고 주소 바꾸려면 git remote set-url origin (새주소)를 사용

(2) src refspec main does not match any : 아직 커밋이 없거나 현재 브랜치 이름이 main이 아닐수 있음

git status 와 git branch 확인

(3) non-fast-forward : github쪽에 내 로컬에 없는 커밋이 있음. 먼저 git pull로 원격 변경을 통합하고, 충돌이 있다면 해결한뒤 다시 Push







