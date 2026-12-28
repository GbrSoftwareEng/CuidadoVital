# CuidadoVital

<p align="center">
  <img src="assets/icon.png" width="120" alt="Logo CuidadoVital" />
</p>

<p align="center">
  <strong>Aplicação mobile para gerenciamento e acompanhamento de rotinas de medicação por profissionais da saúde.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo" alt="Expo SDK 57" />
  <img src="https://img.shields.io/badge/React%20Native-0.86-61DAFB?logo=react" alt="React Native 0.86" />
  <img src="https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript" alt="TypeScript 6.0" />
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite" alt="SQLite" />
</p>

---

## Sobre o projeto

O **CuidadoVital** é uma aplicação mobile desenvolvida para auxiliar profissionais da saúde na organização e no gerenciamento de informações relacionadas à sua rotina profissional.

O projeto busca oferecer uma experiência intuitiva para o gerenciamento de pacientes e o acompanhamento de rotinas de medicação, reunindo informações importantes em uma única aplicação.

Desenvolvido com React Native e Expo, o aplicativo utiliza SQLite para armazenamento local, além de implementar mecanismos próprios de validação, autenticação e proteção de senhas.

## Demonstração

Confira algumas telas da aplicação:

### Perfil profissional

Tela inicial com informações do profissional, indicadores e acesso às funcionalidades do aplicativo.

![Perfil profissional](assets/screenshots/perfil.png)

### Agenda de pacientes

Interface de acompanhamento de pacientes, doses e agendamentos.

![Agenda de pacientes](assets/screenshots/agenda.png)

### Agendamento de medicação

Interface para configuração de medicamentos, dosagens, vias de administração, duração e horários.

![Agendamento de medicação](assets/screenshots/agendamento.png)

## Funcionalidades

- Cadastro e autenticação de usuários.
- Login utilizando CPF ou e-mail.
- Validação de informações cadastrais.
- Persistência de sessão.
- Gerenciamento de informações profissionais.
- Visualização de indicadores no perfil.
- Organização e acompanhamento de pacientes.
- Cadastro e gerenciamento de agendamentos de medicação.
- Configuração de dosagens, vias de administração e horários.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| React Native | Desenvolvimento mobile |
| Expo SDK 57 | Ambiente e ferramentas de desenvolvimento |
| TypeScript | Tipagem e organização do código |
| SQLite | Armazenamento local |
| expo-sqlite | Integração com o banco de dados |
| expo-crypto | Recursos criptográficos |
| React Native SVG | Elementos gráficos e ícones |
| Material Design Icons | Biblioteca de ícones |

## Instalação e execução

### Pré-requisitos

- Node.js e npm.
- Git.
- Emulador Android, dispositivo compatível ou ambiente Expo.

### Clonando o repositório

```bash
git clone https://github.com/GbrSoftwareEng/CuidadoVital.git
```

Entre no diretório:

```bash
cd CuidadoVital
```

Instale as dependências:

```bash
npm install
```

Inicie o ambiente de desenvolvimento:

```bash
npm start
```

### Executando em plataformas específicas

```bash
npm run android
npm run ios
npm run web
```

## Verificação e testes

O projeto possui verificações automatizadas para avaliar a integridade do código e componentes importantes da aplicação.

```bash
npm run typecheck
```

Verifica a tipagem TypeScript do aplicativo.

```bash
npm run verificar
```

Executa verificações relacionadas à lógica de senhas e ao banco de dados.

Para entender detalhadamente o que cada verificação cobre, consulte [`scripts/README.md`](scripts/README.md).

## Banco de dados

O aplicativo utiliza **SQLite local** por meio do pacote `expo-sqlite`.

O banco de dados é armazenado no próprio dispositivo, no arquivo `cuidadovital.db`.

### Estrutura principal

| Tabela | Finalidade |
|---|---|
| `usuarios` | Dados cadastrais, CPF, e-mail e hash da senha |
| `sessoes` | Persistência da sessão de autenticação |

### Migrações

O schema do banco é versionado por meio de `PRAGMA user_version`, com as migrações centralizadas em:

```text
src/database/migrations.ts
```

Para modificar a estrutura do banco, deve ser acrescentada uma nova migração ao final da lista.

Migrações já publicadas não devem ser modificadas, pois dispositivos que já executaram versões anteriores não voltariam a executá-las.

### Segurança das senhas

As senhas nunca são armazenadas em texto simples.

A implementação utiliza **PBKDF2-HMAC-SHA256**, com salt individual por conta e 40.000 iterações.

O resultado é armazenado no seguinte formato:

```text
pbkdf2-sha256$40000$<salt>$<hash>
```

Como o número de iterações é armazenado junto ao registro, é possível aumentar o custo computacional futuramente sem invalidar as contas existentes.

No próximo login, o hash pode ser recalculado automaticamente.

O `expo-crypto` não oferece diretamente uma função de derivação de chaves. Por isso, o PBKDF2 e o SHA-256 são implementados em `src/security/`.

A implementação possui verificação automatizada de compatibilidade com o módulo `crypto` do Node.js.

## Estrutura do projeto

O código está organizado de maneira modular, separando responsabilidades de interface, autenticação, persistência, segurança e regras de negócio.

```text
CuidadoVital/
│
├── assets/
│   └── screenshots/
│       ├── perfil.png
│       ├── agenda.png
│       └── agendamento.png
│
├── scripts/
│   └── Verificações automatizadas
│
├── src/
│   ├── components/
│   │   └── Input/
│   │
│   ├── contexts/
│   │   └── AuthContext.tsx
│   │
│   ├── database/
│   │   └── Conexão, migrações e consultas
│   │
│   ├── global/
│   │   └── themes.tsx
│   │
│   ├── pages/
│   │   ├── login/
│   │   ├── cadastro/
│   │   └── inicio/
│   │
│   ├── security/
│   │   └── SHA-256, HMAC, PBKDF2 e hash de senha
│   │
│   ├── services/
│   │   └── Regras de cadastro e login
│   │
│   └── utils/
│       └── validacao.ts
│
├── App.tsx
├── app.json
├── package.json
└── README.md
```

## Download e distribuição

Uma versão Android de demonstração foi disponibilizada por meio do Firebase App Distribution.

**[Acessar CuidadoVital no Firebase App Distribution](https://appdistribution.firebase.google.com/testerapps/1:671530056476:android:b331ff6f929c51586498d9/releases/381c253il5tug?utm_source=firebase-console)**

O acesso pode exigir convite ou autorização como testador.

## Limitações e considerações de segurança

Atualmente, o CuidadoVital utiliza armazenamento local, sem integração com um servidor remoto.

Algumas limitações importantes:

- Uma conta criada em um dispositivo não é compartilhada com outros dispositivos.
- Não existe sincronização de dados.
- A desinstalação do aplicativo remove o banco de dados local.
- Não existe recuperação de senha por meio de um servidor.
- O arquivo SQLite não possui criptografia de banco habilitada.

Informações relacionadas à saúde são consideradas dados pessoais sensíveis pela LGPD. Portanto, antes de uma utilização em ambientes clínicos reais, são necessárias medidas adicionais de segurança, proteção de dados e adequação regulatória.

Embora as senhas sejam protegidas por hash, os demais dados armazenados no banco local não possuem a mesma proteção criptográfica.

A camada de dados está isolada em `src/database/` e `src/services/`, facilitando uma futura integração com uma API remota sem exigir alterações generalizadas nas interfaces.

## Aplicação Web

O `expo-sqlite` também oferece suporte à execução na Web por meio de WebAssembly.

O arquivo `metro.config.js` configura o tratamento dos arquivos `.wasm`, enquanto os cabeçalhos COOP/COEP são necessários para o funcionamento adequado no navegador.

Em produção, esses mesmos cabeçalhos precisam ser configurados no servidor responsável pela hospedagem.

## Autoria

**CuidadoVital** é um projeto acadêmico desenvolvido em equipe, com foco na aplicação de conceitos de desenvolvimento mobile, organização de dados, autenticação e segurança.

**Repositório:** [GbrSoftwareEng/CuidadoVital](https://github.com/GbrSoftwareEng/CuidadoVital)

---

<p align="center">
  Desenvolvido com dedicação para contribuir com a organização e o gerenciamento de rotinas na área da saúde.
</p>
