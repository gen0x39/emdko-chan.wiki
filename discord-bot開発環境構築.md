# 今回の内容
この記事ではローカル環境でDiscord Botの開発環境構築を扱います．\
具体的には，Node.js用にDockerイメージを作成して，Dockerコンテナ内でdiscord.jsの動作確認するところまで説明します．

## この記事に含まれる情報
- Dockerの簡単な説明
- npmの簡単な説明
- Dockerを使ったNode.js環境構築

## この記事に含まれていない情報
- WSLのインストール方法
- Gitのインストール方法
- Dockerのインストール方法

# Dockerって何？
Docker公式によると，次のような記述がされています．
> Docker Desktop is an easy-to-install application that enables you to build and share containerized applications and microservices. It comes bundled with container tools like Kubernetes, Docker Compose, BuildKit, and vulnerability scanning. 
> Developers can use the Docker Dashboard to visually manage all of their container resources — and rest easy knowing that Desktop has set sane-and-secure defaults for resource consumption. Not only that, but Docker Desktop now includes Docker Extensions, allowing developers to unleash their productivity by integrating additional developer tools built by Docker partners, the community, or their teammates!
