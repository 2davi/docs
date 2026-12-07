
SFTP 연결은 보통 아래와 같이 한다.

`sftp -P 22 root@10.10.0.10`

-P 옵션은 뭐인가? 궁금하다.

SFTP 기본적인 문법.

`sftp>  cd ...`
기본적인 shell 명령과 똑같다. (파일을 전송할 목적지 디렉토리로 이동)

`sftp>  put ...`
접속해있는 원격 디렉토리 말고, sftp 연결을 시도한 현재 세션의 파일을 지정한다. (그러면 원격에서 cd로 이동한 디렉토리로 파일이 복사됨.)

`sftp>  bye`
SFTP 연결을 끝낸다. 본래 세션으로 돌아옴. ssh 접속의 exit 같은 녀석.

**한 번에 여러 파일을 보내고 싶을 때는 이렇게 한다:**

```shell
sftp -P 22 root@10.10.0.10 << 'EOF'
cd /this/is/where/i/wanna/put/directory
put /here/is/my/session/a.tar.gz
put /here/is/my/session/b.tar.gz
put /here/is/my/session/v.tar.gz
bye
EOF
```
