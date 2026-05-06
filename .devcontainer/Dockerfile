FROM mcr.microsoft.com/devcontainers/javascript-node:24

# Gemini CLIのインストール
RUN npm install -g @google/gemini-cli

# 追加のツール（必要に応じて）
RUN apt-get update && apt-get install -y \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*
