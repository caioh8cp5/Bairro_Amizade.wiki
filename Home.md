# Champs Élysées Conecta — Associação de Moradores

Aplicativo móvel **privado** da Associação de Moradores do Champs Élysées (Bairro Amizade, Jaraguá do Sul/SC). Ele substitui os grupos de WhatsApp na comunicação oficial da associação: só entra quem recebeu um **código de convite** da diretoria.

Trabalho de Conclusão de Curso — Engenharia de Software, Católica SC (2026).

Na Google Play: **Champs Élysées Conecta** (no celular aparece como "CE Conecta"), versão 1.3.0, em teste fechado.

## Módulos

| Módulo | O que faz |
|---|---|
| **Controle de acesso (whitelist)** | Cadastro só com código de convite de uso único; a diretoria pode bloquear moradores. Hierarquia com **presidência**. |
| **Mural de Comunicados** | Avisos oficiais publicados só pela diretoria, com marcação de urgente e notificação push. |
| **Agenda de Reuniões** | Próximas reuniões e as já realizadas, confirmação de presença e ata. |
| **Achados e Perdidos** | Itens com foto, categoria, tipo (perdido/encontrado), busca por texto e status "devolvido". |
| **Sugestões e Ideias** | Propostas com voto único (gostei / não gostei) e **enquetes** com voto anônimo (uma ou várias respostas). |
| **Pendências** | A diretoria marca moradores inadimplentes; o morador recebe um aviso particular. |

## Navegação da Wiki

1. [[Requisitos]] — requisitos funcionais e não funcionais
2. [[Histórias de Usuário|Historias-de-Usuario]] — histórias, critérios de aceite e casos de uso
3. [[Navegação e Fluxos|Navegacao-e-Fluxos]] — mapa de telas e os fluxos principais
4. [[Arquitetura]] — diagramas C4, decisões técnicas e segurança
5. [[Modelo de Dados|Modelo-de-Dados]] — coleções do Firestore e Storage
6. [[API e Gatilhos|API-e-Gatilhos]] — rotas da API Express e Cloud Functions
7. [[Testes e Qualidade|Testes-e-Qualidade]] — testes automatizados, CI/CD, SonarCloud e monitoramento
8. [[Instalação|Instalacao]] — como instalar o app e rodar o projeto na própria máquina

## Links

- Repositório: https://github.com/caioh8cp5/Bairro_Amizade
- Política de privacidade: https://champs-elysees-64bb8.web.app/privacidade.html
- Exclusão de conta: https://champs-elysees-64bb8.web.app/excluir-conta.html
- SonarCloud: https://sonarcloud.io/project/overview?id=caioh8cp5_Bairro_Amizade

## Tecnologias

React Native (Expo SDK 58) + TypeScript · Node.js 22 + Express 5 em Cloud Functions · Firebase Authentication, Cloud Firestore, Cloud Storage, Cloud Messaging, Crashlytics, Analytics e Hosting · Jest + emuladores do Firebase · GitHub Actions · SonarCloud · EAS Build.
