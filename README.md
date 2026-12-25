# sportTracker

Aplicativo Android acadêmico para registrar atividades físicas, acompanhar o percurso por GPS/mapa e consultar o histórico de exercícios.

## Status

**Projeto acadêmico concluído**, desenvolvido em equipe durante a graduação em Análise e Desenvolvimento de Sistemas (UNIFACS).

## Stack

- Java (Android nativo)
- Gradle
- Firebase Authentication
- Google Play Services (localização/GPS)
- Google Maps

## Funcionalidades implementadas

- Cadastro, login e recuperação de conta com Firebase Authentication.
- Monitoramento de atividade com GPS e exibição no mapa.
- Histórico de atividades e coordenadas.
- Persistência das configurações do usuário.
- Tela de perfil.

## Minha atuação

Projeto em equipe com Italo Pinheiro e Marcos Pinheiro. Fui o autor principal do código (21 commits), responsável pela estrutura inicial do projeto, integração com o Firebase e telas de login/cadastro/recuperação de conta, mapa e monitoramento de atividade por GPS, persistência de configurações, histórico/coordenadas e pelo README.

## Como executar

Pré-requisitos: Android Studio e JDK compatível com o projeto.

```powershell
.\gradlew.bat assembleDebug
```

Ou abra o projeto no Android Studio e execute em um dispositivo ou emulador. O uso de autenticação e mapa exige a configuração do Firebase/Google Maps do projeto.

## Testes

Há as classes de teste padrão do template Android; não há suíte própria nem workflow de CI.

## Repositório e contato

- Repositório original da equipe: https://github.com/ips97/sportTracker
- Minha cópia: https://github.com/leofraga93/sportTracker
- LinkedIn: https://linkedin.com/in/leofraga93
