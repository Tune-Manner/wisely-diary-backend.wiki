## mac, Linux
[Official Github link](https://github.com/pgvector/pgvector?tab=readme-ov-file#installation)

## Windows

### 1. 관리자 권한으로 명령 프롬프트 실행 후 아래 커맨드 입력
```
call "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat"

위 커맨드가 안된다면
call "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvars64.bat

그래도 안된다면 Microsoft Visual Studio 폴더를 찾아 내부를 뒤져봐야 함.
```

### 2. 아래 커맨드 한줄씩 입력
```
set "PGROOT=C:\Program Files\PostgreSQL\16"
cd %TEMP%
git clone --branch v0.7.3 https://github.com/pgvector/pgvector.git
cd pgvector
nmake /F Makefile.win
nmake /F Makefile.win install
```