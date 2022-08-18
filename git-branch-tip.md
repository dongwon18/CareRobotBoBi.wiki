## 상황 1

HW에서 OpenCV 데이터 학습을 시키는 개발을 하려고 한다

```
$ (master) git switch HW                        // master -> HW branch로 변경 
$ (HW) git pull origin HW                         // HW 원격 변경 사항 반영
$ (HW) git switch -c feature/OpenCV_data_training  // HW branch에서 개발할 branch 만듦
$ (feature/OpenCV_data_training) 개발 진행...    
$ (feature/OpenCV_data_training) git add ./[바꾼 파일 or 바꾼 폴더]
$ (feature/OpenCV_data_training) git commit
$ (feature/OpenCV_data_training) git switch HW   // 개발 branch -> HW branch로 변경
$ (HW) git merge feature/OpenCV_data_training      // HW branch에 개발 branch merge
$ (HW) git push origin HW                          // HW 변경 사항 원격에 push
$ (HW) git branch -d feature/OpenCV_data_trainging // 로컬 개발 branch 삭제
$ (HW) git push origin --delete feature/OpenCV_data_training // 원격 개발 branch 삭제
```

## 상황2

공통 기획 사항을 올리려고 한다.

```
$ (master) git pull origin master  // master 원격 변경 사항 반영
$ (master) git add ./새로운 파일   // 새로운 파일 올리기
$ (master) git commit
$ (master) git push origin master  // master branch에 해당 파일 올림
```

last modified on 18 Aug, 2022