# 概要

## 環境構築

```
mkdir db cd db npm init -y

npm install prisma --save-dev npm install @prisma/client npm install typescript ts-node @types/node --save-dev

npx prisma init --datasource-provider postgresql

schema.prismaファイルにUserテーブルの定義を記述

npx prisma migrate dev --name init ⇒マイグレーションファイルが作成される。 ⇒テーブルが作成される。

npx prisma generate

npx prisma db seed

※prismaには2種類のアプローチがある １．schema.prisma起点 ２．DDL起点
```