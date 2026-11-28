# Instalação

## Instalar o app (Android)

1. Pela **Google Play**: o app **Champs Élysées Conecta** está em teste fechado. Entre no grupo de testadores da associação e abra https://play.google.com/apps/testing/br.com.champselysees.moradores no celular.
2. Abra o app ("CE Conecta"), toque em **Primeiro acesso com convite** e use o código recebido da diretoria.

Builds anteriores (APK): https://expo.dev/accounts/h8cp5/projects/champs-elysees-moradores/builds

## Rodar o projeto na própria máquina

### Pré-requisitos

- Node.js 22 e Git
- Celular Android com o app **Expo Go**, ou um emulador
- Para rodar os testes do back-end: Java 21 e Firebase CLI (`npm install -g firebase-tools`)

### App

```bash
git clone https://github.com/caioh8cp5/Bairro_Amizade.git
cd Bairro_Amizade/app
npm install
```

Copie `app/.env.example` para `app/.env` e preencha com a configuração do app Web do projeto Firebase (`EXPO_PUBLIC_FIREBASE_*`). Depois:

```bash
npx expo start
```

Leia o QR code com o Expo Go.

No Expo Go, as notificações push e o Crashlytics ficam desligados, porque precisam de código nativo. Para testá-los, use um build de desenvolvimento ou o APK.

### Back-end

```bash
cd functions
npm install
npm run build
npm test          # testes nos emuladores (não precisa de projeto real)
```

Publicar as regras, os índices, a API e os gatilhos (requer `firebase login` com acesso ao projeto):

```bash
firebase deploy
```

### Gerar o APK

O APK é gerado com o EAS Build, na nuvem, a partir da pasta `app/`:

```bash
npx eas-cli@latest build --platform android --profile preview      # APK para instalar direto
npx eas-cli@latest build --platform android --profile production   # AAB para a Google Play
```

## Estrutura do repositório

```
Bairro_Amizade/
├── app/                 # App React Native (Expo + TypeScript)
│   └── src/
│       ├── app/         # Telas (Expo Router)
│       ├── lib/         # Firebase, API, autenticação, notificações, monitoramento
│       └── ui/          # Componentes visuais acessíveis
├── functions/           # Back-end: Express + gatilhos (Cloud Functions)
│   ├── src/
│   └── test/            # Testes Jest nos emuladores
├── site/                # Páginas públicas (privacidade, exclusão de conta)
├── firestore.rules      # Regras de segurança do banco
├── storage.rules        # Regras de segurança das fotos
├── firestore.indexes.json
└── .github/workflows/   # CI/CD
```
