[Unit]
Description=PNU Basketball Platform Server
After=network.target

[Service]
Type=simple
User=ubuntu
# [중요] 루트가 아니라 backend 폴더를 작업 공간으로 지정
WorkingDirectory=/home/ubuntu/PNUBasketballPlatform/backend

# [중요] JAR 파일 경로도 backend 안쪽을 가리켜야 함
# 주의: 아래 [파일명]은 실제 build/libs 안에 있는 이름으로 꼭 확인 후 수정하세요!
ExecStart=/usr/bin/java -Xmx512m -Xms256m -jar /home/ubuntu/PNUBasketballPlatform/backend/build/libs/PNUBasketballPlatform-0.0.1-SNAPSHOT.jar

Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target