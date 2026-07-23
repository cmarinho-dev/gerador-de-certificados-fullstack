<div align="center">

<img src="./logo.svg" alt="angular-certificate-generator Logo" width="300" />

# Angular Certificate Generator

[Demo Online](#demo-online) • [Instalação](#instalação) • [Scripts](#scripts) • [Tecnologias](#tecnologias)

![Angular](https://img.shields.io/badge/Angular-20-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![Deploy](https://img.shields.io/badge/deploy-Netlify-00C7B7?logo=netlify&logoColor=white)

</div>

---

### Sumário
- [Introdução](#introdução)
- [Demo Online](#demo-online)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Scripts](#scripts)
- [Tecnologias](#tecnologias)

# Introdução

**Angular Certificate Generator** é uma aplicação Angular que permite gerar certificados facilmente, com layout estilizado em **Bootstrap 5** e exportação da imagem final via **html2canvas**.

# Demo Online

A aplicação está publicada no Netlify:

👉 [cmarinho-certificate-generator.netlify.app](https://cmarinho-certificate-generator.netlify.app/)

# Pré-requisitos

- **Node.js**;
- **Angular CLI** (`npm install -g @angular/cli`), para usar os comandos `ng` localmente.

# Instalação

```sh
git clone https://github.com/cmarinho-dev/angular-certificate-generator.git
cd angular-certificate-generator
npm install
```

Inicie o servidor de desenvolvimento:

```sh
npm start
# equivalente a: ng serve
```

Acesse `http://localhost:4200` no navegador.

# Scripts

| Comando | Descrição |
| --- | --- |
| `npm start` | Inicia o servidor de desenvolvimento (`ng serve`) |
| `npm run build` | Gera o build de produção |
| `npm run watch` | Build em modo desenvolvimento, com watch |
| `npm test` | Executa os testes com Karma/Jasmine |

# Tecnologias

- **Angular 20** (common, core, forms, router, compiler);
- **TypeScript**;
- **Bootstrap 5** — estilização da interface e do layout do certificado;
- **html2canvas** — exportação do certificado gerado como imagem;
- **uuid** — geração de identificadores únicos;
- **RxJS**;
- **Karma + Jasmine** — testes unitários.

---

<div align="center">

Feito com Angular + Bootstrap, para gerar certificados sem complicação.

</div>
