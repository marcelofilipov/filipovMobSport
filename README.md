# 🏅 filipovMobSport — MobSport

> Aplicativo mobile para descoberta e cadastro de produtos esportivos, com persistência em nuvem via Firebase Firestore

[![Top Language](https://img.shields.io/github/languages/top/marcelofilipov/filipovMobSport)](https://github.com/marcelofilipov/filipovMobSport)
[![Repo Size](https://img.shields.io/github/repo-size/marcelofilipov/filipovMobSport)](https://github.com/marcelofilipov/filipovMobSport)

---

## 📋 Sumário

- [Sobre o Projeto](#sobre-o-projeto)
- [Tecnologias](#tecnologias)
- [Pré-requisitos](#pré-requisitos)
- [Configuração do Firebase](#configuração-do-firebase)
- [Instalação e Execução](#instalação-e-execução)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Contribuindo](#contribuindo)

---

## Sobre o Projeto

O **MobSport** é uma aplicação mobile desenvolvida em **React Native com Expo**, que permite aos usuários encontrar e cadastrar produtos esportivos. Os dados são persistidos em nuvem utilizando o **Firebase Firestore**, demonstrando na prática a integração de um app React Native com os serviços do Firebase.

> Este projeto foi desenvolvido como parte da formação **Firebase com React Native** da plataforma [Alura](https://www.alura.com.br/).

---

## Tecnologias

- **React Native** — framework para desenvolvimento mobile multiplataforma
- **Expo** — plataforma e toolchain para React Native
- **Firebase Firestore** — banco de dados NoSQL em nuvem (leitura e escrita em tempo real)
- **JavaScript** — linguagem principal do projeto

---

## Pré-requisitos

Antes de iniciar, certifique-se de ter instalado:

- **Node.js** 14 ou superior (recomendado LTS)
- **npm** (incluso com o Node.js)
- **Expo CLI**

```bash
npm install -g expo-cli
```

- Emulador Android/iOS **ou** o aplicativo **Expo Go** no dispositivo físico
- Conta no **Firebase** (gratuita) para configurar o Firestore

---

## Configuração do Firebase

Este projeto depende de um projeto Firebase ativo. Siga os passos abaixo:

**1. Crie um projeto no Firebase Console**

Acesse [https://console.firebase.google.com](https://console.firebase.google.com) e crie um novo projeto.

**2. Ative o Firestore**

No menu lateral, acesse **Firestore Database** e crie um banco de dados. Para desenvolvimento, utilize as regras em **modo de teste**.

**3. Registre o app no Firebase**

Registre um app do tipo **Web** (o SDK do Firebase para React Native/Expo utiliza as credenciais web) e copie o objeto de configuração gerado.

**4. Configure as credenciais no projeto**

Localize o arquivo de configuração do Firebase no projeto (geralmente em `src/services/firebaseConfig.js` ou similar) e preencha com suas credenciais:

```javascript
import { initializeApp } from 'firebase/app';
import { getFirestore } from 'firebase/firestore';

const firebaseConfig = {
  apiKey: "SUA_API_KEY",
  authDomain: "SEU_AUTH_DOMAIN",
  projectId: "SEU_PROJECT_ID",
  storageBucket: "SEU_STORAGE_BUCKET",
  messagingSenderId: "SEU_MESSAGING_SENDER_ID",
  appId: "SEU_APP_ID"
};

const app = initializeApp(firebaseConfig);
export const db = getFirestore(app);
```

> ⚠️ **Nunca versione suas credenciais do Firebase.** Verifique se o arquivo de configuração está listado no `.gitignore`.

---

## Instalação e Execução

**1. Clone o repositório**

```bash
git clone https://github.com/marcelofilipov/filipovMobSport.git
cd filipovMobSport
```

**2. Instale as dependências**

```bash
npm install
```

**3. Configure o Firebase**

Siga a seção [Configuração do Firebase](#configuração-do-firebase) acima.

**4. Inicie o projeto**

```bash
expo start
# ou
npx expo start
```

**5. Execute no dispositivo ou emulador**

- Escaneie o QR Code com o aplicativo **Expo Go** (Android/iOS)
- Pressione `a` para abrir no emulador Android
- Pressione `i` para abrir no simulador iOS (apenas macOS)

---

## Estrutura do Projeto

```
filipovMobSport/
├── assets/            # Imagens e recursos estáticos
├── src/               # Código-fonte principal
│   └── ...            # Componentes, telas, configuração Firebase
├── App.js             # Componente raiz da aplicação
├── app.json           # Configuração do Expo
├── babel.config.js    # Configuração do Babel
├── package.json       # Dependências e scripts
└── package-lock.json
```

---

## Contribuindo

Contribuições são bem-vindas. Para mudanças significativas, abra uma *issue* primeiro para discutir o que deseja alterar.

1. Faça um **fork** do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/minha-feature`)
3. Faça commit das alterações (`git commit -m 'feat: adiciona minha feature'`)
4. Faça push para a branch (`git push origin feature/minha-feature`)
5. Abra um **Pull Request**

---

<p align="center">Desenvolvido por <a href="https://github.com/marcelofilipov">marcelofilipov</a></p>
