<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1a1a2e,100:16213e&height=200&section=header&text=Victor%20Hugo%20Donaire&fontSize=42&fontColor=58a6ff&animation=fadeIn&fontAlignY=38&desc=Desenvolvedor%20Full%20Stack%20%7C%20Java%20%C2%B7%20Spring%20Boot%20%C2%B7%20React&descAlignY=58&descColor=8b949e"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&width=600&lines=Ol%C3%A1%2C+eu+sou+o+Victor+Hugo+%F0%9F%91%8B;Desenvolvedor+Full+Stack;Java+%C2%B7+Spring+Boot+%C2%B7+React+%C2%B7+Next.js;Em+busca+da+primeira+vaga+j%C3%BAnior+%F0%9F%9A%80" alt="Typing SVG" />
</a>

<br/>

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-58A6FF?style=for-the-badge&logo=vercel&logoColor=white)](https://victor-donaire.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/victor-hugo-donaire-de-oliveira-31b778165/)
[![Email](https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoft-outlook&logoColor=white)](mailto:victor.donaire@hotmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/victorh_donaire/)
![Status](https://img.shields.io/badge/Dispon%C3%ADvel%20para-Vaga%20J%C3%BAnior-2ea44f?style=for-the-badge)

</div>

---

## 👨‍💻 Sobre mim

Bacharel em **Ciência da Computação pela Unoeste** (Presidente Prudente, SP), formado em dezembro de 2026. Desenvolvo aplicações web full stack com foco em back-end: **Java e Spring Boot** nas APIs, **Next.js, React e TypeScript** no front-end.

Antes da computação, fui jovem aprendiz em usinagem e programei máquinas CNC. Em 2025, coordenei cronogramas de projetos audiovisuais. Foi lá que aprendi a trabalhar com prazo, precisão e gente.

- 🎯 **Buscando:** minha primeira vaga como desenvolvedor júnior (back-end ou full stack)
- 🌐 **No ar:** meu portfólio, com todos os projetos, em [victor-donaire.vercel.app](https://victor-donaire.vercel.app)
- 🎓 **Concluído:** TCC em visão computacional com redes neurais
- ⚙️ **Próximo passo:** colocar no ar o sistema da Paróquia São Miguel Arcanjo
- 📚 **Estudando:** computação em nuvem, engenharia de IA e cibersegurança

---

## 🚀 Projetos em destaque

### ⛪ Sistema de Gestão – Paróquia São Miguel Arcanjo
> 🟢 *Concluído · Projeto voluntário e estágio supervisionado · Desenvolvido sozinho, do banco ao front-end · Implantação em andamento*

Sistema que atende secretaria, padre, coordenadores de pastorais e acampamentos e participantes de retiros.

```mermaid
flowchart LR
    U["👤 Usuários<br/>6 perfis de acesso"] --> F["🌐 Front-end<br/>Next.js 16 · React 19 · TypeScript"]
    F -->|"REST + JWT"| A["⚙️ API REST<br/>Spring Boot · Spring Security<br/>18 controllers"]
    A --> D[("🐘 PostgreSQL<br/>Spring Data JPA")]
    A <-->|"Checkout e consulta<br/>do pagamento"| M["💳 Mercado Pago SDK"]
    A -->|"Lembretes agendados"| E["📧 E-mail<br/>Gmail SMTP"]
```

<details>
<summary><b>📋 Ver funcionalidades</b></summary>

<br/>

- 🔐 Autenticação com **Spring Security + JWT** e controle de acesso por rota com 6 perfis (Coordenador Geral, Padre, Secretaria, Coordenador de Acampamento, Servo, Campista); menu e telas se adaptam ao perfil
- ✅ Fluxo de aprovação de cadastros (ativo, inativo e pendente)
- 📝 Formulários de inscrição dinâmicos: a coordenação cria as perguntas sem mexer no código, e cada resposta vira uma inscrição para aprovar
- 💳 Pagamento das inscrições pelo **Mercado Pago** (checkout com a conta do próprio acampamento e confirmação consultando a API) ou registro manual em dinheiro/PIX, com tela de financeiro
- 📧 Lembretes de pagamento pendente por **e-mail**, enviados automaticamente todo dia (`@Scheduled`)
- 📦 Controle de estoque com entradas, saídas, transferências entre acampamentos e perdas por validade, com saldo recalculado automaticamente
- ⛪ Cadastro de comunidades (com horários de missa), pastorais, doações e mural de fotos
- 📊 Dashboard do acampamento e relatórios: quadrante de equipes, prestação de contas e pagamentos pendentes
- 📖 API documentada com **Swagger/OpenAPI**

</details>

🔗 **[Ver repositório](https://github.com/Victor200524/ProjectParoquia)**

---

### 💸 Distributed Wagering Processor
> 🟢 *Concluído · Outubro/2026 · Projeto individual*

Serviço financeiro distribuído que processa transações vindas de vários provedores, por HTTP e por fila, e **mantém o saldo correto mesmo com mensagens duplicadas, fora de ordem e várias instâncias rodando ao mesmo tempo**.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS_11-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-316192?style=flat-square&logo=postgresql&logoColor=white)
![SQS](https://img.shields.io/badge/AWS_SQS_(LocalStack)-FF9900?style=flat-square)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

- Idempotência, padrões inbox/outbox e lock por carteira para evitar cobrança em dobro
- Testes de unidade, integração e concorrência com PostgreSQL e LocalStack reais, incluindo queda forçada de processo (`kill -9`)
- Teste de carga local com 3 réplicas e 64 clientes simultâneos: **até 929 req/s, sem erros e sem divergência entre saldo e extrato** (650 req/s com o tráfego concentrado em poucas carteiras)

🔗 **[Ver repositório](https://github.com/Victor200524/DistributedWageringProcessor)**

---

### ⚖️ LegisClara – Leis municipais em texto pesquisável
> 🟢 *Protótipo funcional · Projeto em grupo · Equipe 10 no Hackathon Londrina Inteligente 2026*

Transforma leis municipais, inclusive **fotografadas com o celular**, em texto corrigido, organizado e pesquisável.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-0062B0?style=flat-square)
![BERTimbau](https://img.shields.io/badge/BERTimbau-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

- OCR com correção automática por regras jurídicas, dicionário e contexto (BERTimbau), sempre preservando o texto original
- Busca híbrida (semântica, textual e por palavras-chave) sobre leis da Câmara Municipal de Londrina
- Em uma lei fotografada com celular, a correção levou o acerto de palavras de 89,5% para **93,9%**

**Equipe:** João Manuel Oliveira Pereira, João Paulo Saccomani de Freitas, Leandro Marcos Cassemiro Rodrigues, Lucas Ataide Malagueta, Matheus Antonucci Mendonça e Victor Hugo Donaire de Oliveira.

🔗 **[Ver repositório](https://github.com/Victor200524/LegisClara)**

---

### 🧠 TCC – Estimativa de Volume Corporal a partir de Imagens 2D
> 🟢 *Concluído · Dezembro/2026 · Orientador: Prof. Suemar Everton Contessoto*

Estima o **volume total do corpo, em litros**, usando só **duas fotos de celular (frente e perfil) e a altura**, sem balança, adipômetro ou scanner 3D.

```mermaid
flowchart LR
    A["🧍 1.000 avatares 3D<br/>SMPL"] --> B["📉 Testado em 14 pessoas reais<br/>gap sintético → real"]
    B --> C["👥 Treino com 2.505 pessoas reais<br/>BodyM"]
    C --> D["📸 Nova coleta: 15 pessoas<br/>na pose do treino"]
```

- **Visão computacional:** segmentação da silhueta com **Sapiens (Meta)** e pontos do corpo com **MediaPipe**
- **Modelos:** MLP, Random Forest, CNN de duas vistas e **BMnet adaptada** (transfer learning com MobileNetV3)
- **Validação:** volume de referência por fórmulas de dobras cutâneas, medidas com dois profissionais de Educação Física
- **Achado principal:** redes com R² de 99% nos avatares erraram muito em pessoas reais. O problema estava no domínio dos dados e na pose das fotos, não nas features

| Cenário | Erro médio (MAE) | R² |
|---|---|---|
| Avatares sintéticos (200 de teste) | 0,81 L | 99,4% |
| **Pessoas reais – nova coleta (15)** | **4,66 L (≈ 6%)** | **86,1%** |

🔒 *Código privado. Veja mais no [portfólio](https://victor-donaire.vercel.app).*

---

### 🏭 Autoflex – Controle de Estoque e Planejamento de Produção
> 🟢 *Concluído · Desenvolvido como teste técnico para vaga Full Stack*

Calcula a produção máxima possível com o estoque disponível e **sugere o plano de produção de maior faturamento**, priorizando os produtos de maior valor.

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_(Neon)-316192?style=flat-square&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

- Algoritmo de priorização baseado em valor e disponibilidade de insumos
- Histórico de produção persistente para rastrear estoque e faturamento
- Exportação de relatórios em PDF (jsPDF) e API documentada com Swagger

🔗 **[Ver repositório](https://github.com/Victor200524/AutoflexProject)**

---

➕ **Mais projetos** (IA, Android, jogos, estruturas de dados e outros) no **[portfólio](https://victor-donaire.vercel.app)**.

---

## 🛠️ Stack

<table>
  <tr>
    <td><b>Back-end</b></td>
    <td>
      <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
      <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
      <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"/>
      <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white"/>
      <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white"/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td><b>Front-end</b></td>
    <td>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
      <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
      <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white"/>
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td><b>Banco de dados</b></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white"/>
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td><b>Ferramentas</b></td>
    <td>
      <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
      <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black"/>
      <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
    </td>
  </tr>
  <tr>
    <td><b>IA / Dados</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
      <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
    </td>
  </tr>
</table>

---

## 📚 Formação e cursos

- 🎓 **Bacharelado em Ciência da Computação** – Unoeste · concluído em dezembro/2026
- 🍎 **Algoritmos e POO com Swift** – HackaTruck MakerSpace · 50 h · 2025
- 🐍 **Fundamentos de Python** – SENAI · 30 h · 2024
- ☁️ **Curso preparatório para a AZ-900 (Microsoft Azure Fundamentals)** – SENAI · 40 h · 2023
- 🔧 **Aprendizagem Industrial em Mecânica de Usinagem** – SENAI · 2020 – 2021

---

## 🐍 Contribuições

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/Victor200524/Victor200524/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Victor200524/Victor200524/output/github-contribution-grid-snake.svg"/>
  <img alt="Cobrinha de contribuições" src="https://raw.githubusercontent.com/Victor200524/Victor200524/output/github-contribution-grid-snake-dark.svg"/>
</picture>

</div>

---

<div align="center">

### 💬 Vamos conversar?

Se você está contratando **desenvolvedor júnior**, me chama no [LinkedIn](https://www.linkedin.com/in/victor-hugo-donaire-de-oliveira-31b778165/) ou por [e-mail](mailto:victor.donaire@hotmail.com). 🤝

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:16213e,50:1a1a2e,100:0d1117&height=120&section=footer"/>

</div>
