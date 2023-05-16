# ⛏️ Trouble Shooting 

<details>
<summary><h1>Staging Setting</h1></summary>

### 1. EC2 인스턴스 만들기 & 초기 세팅

**💸 EC2 인스턴스 생성**

Ubuntu 최신 버전 + free tier로 구성했습니다.

**⚙ EC2 인스턴스 연결 및 초기 세팅**

다음 명령어를 통해 설치 가능한 패키지 리스트를 최신화 합니다.

```bash
sudo apt update
```

다양한 node 버전을 지원하기 위해 nvm을 이용하여 node LTS 버전을 설치합니다.
nvm을 설치하기 위해 다음 명령어를 입력합니다.

```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
```

설치 이후 터미널을 종료했다가 다시 접속합니다.

다시 접속한 이후, nvm이 정상적으로 실행되는지 확인합니다.

```bash
nvm -v 
```

정상적으로 버전이 나오면, 다음 명령어를 통해 node LTS 버전을 다운로드 받습니다.
```bash
nvm install --lts
```

정상적으로 설치되었는지 확인합니다.
```bash
node -v // 18.x
```


### 2. 환경 변수를 다르게 입력하는 방법
이 프로젝트에서는 Prisma를 사용합니다.
Prisma에서 바라보는 데이터베이스는 `backend/prisma/schema.prisma` 에 정의되어 있습니다.

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

환경에 따라 다른 env 파일을 load할 수 있도록 dotenv-cli 패키지를 이용합니다.

```bash
npm i dotenv-cli -g
```

직접 커맨드를 실행할 수도 있고, package.json에 커맨드를 등록하여 환경에 따른 변수를 불러올 수도 있습니다. (후자 추천)

직접 실행하는 경우는 다음과 같이 입력합니다.

```bash
// dotenv -e [envfile path] [command]
dotenv -e .env.local npx prisma db push
```






### 3. 외부에서 접속하는 경우


</details>

