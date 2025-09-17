# Spark 3.4.4 공식 이미지를 기반으로 시작
FROM apache/spark:3.4.4

# root 권한으로 변경하여 패키지 설치
USER root

# Java 11 및 Python 3.9 설치로 변경 (Debian/Ubuntu 기반 예시)
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    openjdk-11-jre-headless \
    python3.9 \
    python3.9-venv \
    python3-pip && \
    rm -rf /var/lib/apt/lists/*

# Python 3.9를 기본 python3으로 설정
RUN update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.9 1

# 다시 spark 사용자로 전환
USER spark
