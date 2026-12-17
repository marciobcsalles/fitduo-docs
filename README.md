# FitDuo

Plataforma que conecta personal trainers e alunos.

## O problema
Personal trainers tocam treinos, vínculos com alunos e acompanhamento em
planilhas e apps genéricos — sem uma ferramenta que una prescrição, histórico e
a relação treinador–aluno num só lugar.

## O que faz
- Identidade e vínculos entre treinador e aluno
- Prescrição de treino e biblioteca de modelos de exercício
- App mobile para o aluno + painel web para o treinador

## Stack
Monorepo TypeScript (pnpm + Turborepo):
- **API** — NestJS (fonte de verdade: permissões, vigência, histórico)
- **Web** — Next.js (painel do treinador; login Google via Supabase)
- **Mobile** — Expo / React Native (app do aluno)
- **Dados** — Supabase (Postgres, auth, storage)

## Status
Em desenvolvimento — fase E1 (fundação: identidade e vínculos).
Versão web em testes internos: [fitduo.com.br](https://fitduo.com.br).

## Tela

[![FitDuo — versão web](assets/fitduo-web.png)](https://fitduo.com.br)

> _Código-fonte privado. Este repositório é a documentação pública do produto._
