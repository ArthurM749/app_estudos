# QuestNoter

Aplicativo de estudos e anotações com gamificação. Registre o que você estuda, acompanhe seu progresso e mantenha a constância com pontos, ofensiva diária e conquistas.

**Demo:** https://questnoter-peach.vercel.app

Projeto da disciplina de Programação Mobile (Ciência da Computação, Univértix), apresentado na Semana da Informática.

## Funcionalidades

- **Anotações:** estudos, ideias, artigos e projetos organizados em um só lugar
- **Tarefas:** crie e conclua tarefas ligadas aos seus estudos
- **Gamificação:** pontos ao criar anotações e concluir tarefas, ofensiva diária e conquistas
- **Gráficos de progresso:** acompanhe sua evolução ao longo do tempo
- **Parte social:** publicar anotações, conquistas e ideias, seguir outros usuários, curtir e comentar
- **Temas claro e escuro** (Material 3)

## Tecnologias

- Flutter e Dart
- Provider (gerenciamento de estado)
- SQLite (sqflite) para dados locais
- fl_chart (gráficos)
- Supabase (autenticação e banco de dados na nuvem)
- Deploy web na Vercel

## Como rodar

Pré-requisito: [Flutter SDK](https://docs.flutter.dev/get-started/install) instalado.

```bash
git clone https://github.com/ArthurM749/app_estudos.git
cd app_estudos
flutter pub get
flutter run
```

Para rodar no navegador: `flutter run -d chrome`.

## Capturas de tela

<!-- ![Tela inicial](assets/imagens/tela_inicial.png) -->

## Equipe

Projeto em grupo de 4 pessoas.

- **Arthur Moura Freitas:** liderança do projeto, telas, widgets e gráficos
- **Tiago Mendes:** banco de dados e autenticação
- **Hugo Medeiros:** Banner e apresentação
- **Henry:** Apresentação
