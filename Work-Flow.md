WorkFlow
===

## 1. 최초 작업시

![](https://i.imgur.com/Lq3OWvz.png)

Clone or download 버튼 클릭 & 주소복사

원하는 디렉토리를 선택 후
![](https://i.imgur.com/q2IElE5.png)

```bash
git clone https://github.com/ParkEunwoo/seoul-smart-api.git
```
입력 시 해당 디렉토리에 `seoul-smart-api` 라는 폴더가 생성된다.  
해당 폴더 안으로 들어가서 작업을 시작한다.

![](https://i.imgur.com/RrU6pw8.png)
```bash
git branch -a
```
원격 저장소에 있는 브랜치도 확인 가능합니다.
![](https://i.imgur.com/cRQXvQu.png)
```bash
git checkout -t origin/develop
```
브랜치 목록을 확인하고 develop 브랜치로 이동한다. 그 후 추가할 기능에 대한 브랜치를 생성한다.

ex) 추가할 기능이 회원가입 일 경우
```bash
git checkout -b feature/signup
```

그 후 작업을 진행하며 add 와 commit을 촘촘한 단위로 계속 작업을 한 뒤 적당한 작업이 끝날 때마다 push를 해준다.
```bash
git push origin feature/signup
```

그 후 모든 작업이 끝날 경우 마지막으로 push를 한 뒤 github에서 compare&pull request를 누르고 feature/signup 브랜치에서 develop 브랜치로 pull request를 누른다.

다른 사람들의 검사를 맡은 뒤 브랜치 병합을 하고 issue를 닫는다.