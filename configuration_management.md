```
Get-ChildItem -Recurse | Sort-Object Length -Descending | Select-Object FullName, Length -First 10
```

위 명령어를 통해 내가 만약 유니티 파일을 깃에 업로드하려는데 용량이 너무 커서

어떤파일을 lfs에 보낼까 고민될때 큰 파일들을 10개 추려서 볼수있다.

윈도우 명령어이다.

결과화면

<img width="1082" alt="image" src="https://github.com/user-attachments/assets/f77a71a1-0c72-4717-b2cd-d9447473aca3" />

> 바이트 크기로 출력되며 133813888 이정도 되면 약 127.62 MB(메가바이트)이다.

<img width="1081" alt="image" src="https://github.com/user-attachments/assets/f0daf623-5e19-42ea-8072-9985d10800b1" />

> 22개로 추리면 이정도 되는데, lfs에 보낼 목록을 추려보았다.

- 133813888 바이트 (약 127.62MB): libburst-llvm-18.dylib

- 78363424 바이트 (약 74.73MB): libburst-llvm-10.dylib

- 71903048 바이트 (약 68.57MB): libburst-llvm-18.so

- 71871860 바이트 (약 68.54MB): hostmac\\dsymutil

- 57246208 바이트 (약 54.6MB): burst-llvm-18.dll

- 53156352 바이트 (약 50.7MB): burst-llvm-18-arm64.dll

> 총합은 약 444.41MB


* * *

<img width="632" alt="2" src="https://github.com/user-attachments/assets/587c7378-23ee-4375-a868-33a9b3f96a49" />

> lsf install 하면 로컬 폴더 안의 .git에 깃훅이 생김. 트래킹 하면 .gitattribute가 생성됨.

<img width="854" alt="image" src="https://github.com/user-attachments/assets/a2a21092-1a89-4a43-9c80-276b9ad941f0" />

> 파일 add 하고 commit한 뒤 git lfs status에 내가 지정한 파일이 들어가있는것을 볼 수 있다.

* * *

# 또 다른 확인법

LFS로 파일이 실제로 업로드되었는지 확인하려면 git push 후 GitHub 또는 다른 원격 저장소에서 확인할 수 있습니다:

GitHub에 접속한 뒤, 저장소의 "Files" 섹션에서 해당 파일의 크기가 Pointer 형태로 보이면 LFS로 관리되고 있다는 의미입니다.

> 예시:

```
text
version https://git-lfs.github.com/spec/v1
oid sha256:<해시 값>
size <파일 크기>
```