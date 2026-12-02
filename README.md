<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0d1117,55:35156b,100:813dd1&text=Processo%20Seletivo%20-%20Java&fontColor=ffffff&fontSize=42&fontAlignY=40&desc=Desenvolvimento%20Backend%20%7C%20Java%20%7C%20DIO&descAlignY=62&descSize=16" width="100%" alt="Processo Seletivo - Java"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-Backend-813dd1?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/DIO-Forma%C3%A7%C3%A3o_Java-813dd1?style=for-the-badge&logo=visualstudiocode&logoColor=white"/>
  <img src="https://img.shields.io/badge/L%C3%B3gica-Controle_de_Fluxo-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
</p>

<p align="center">
  <b>Sistema desenvolvido em Java para triagem de candidatos, análise de pretensão salarial e simulação de contato em um processo seletivo.</b>
</p>

---

## 📌 Sobre o projeto

O **Processo Seletivo - Java** é uma aplicação desenvolvida em Java seguindo as orientações práticas do curso de Java da **Digital Innovation One (DIO)**, com o objetivo de gerenciar etapas de recrutamento e seleção.

O sistema automatiza a avaliação de candidatos com base em critérios salariais, seleciona os perfis aptos para a vaga, exibe a lista de aprovados e simula tentativas de contato telefônico com cada candidato selecionado.

---

## 🎯 Objetivos

- Aplicar fundamentos da linguagem Java e estruturas de controle de fluxo.
- Implementar regras de negócio para análise e triagem salarial de candidatos.
- Trabalhar com arrays, laços de repetição e geração de valores aleatórios para simular cenários reais.
- Estruturar métodos modulares responsáveis por cada etapa do processo de recrutamento e contato.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| **Java** | Linguagem principal para implementação da lógica de seleção, controle de fluxo e simulação de contato |
| **Java Standard Library (`java.util`)** | Geração de valores aleatórios (`Random` / `ThreadLocalRandom`) para simular pretensões salariais e atendimento |

---

## 🏗️ Arquitetura e estrutura

A aplicação é organizada em métodos sequenciais que representam cada fase do fluxo de recrutamento:

- **Análise de Candidatos:** Comparação entre o salário base oferecido pela empresa e o salário pretendido por cada candidato para definir se será feita uma proposta, contraproposta ou se aguardará outros candidatos.
- **Seleção de Candidatos:** Percorre a lista de inscritos, avalia as pretensões salariais geradas e seleciona até o limite de vagas disponíveis.
- **Impressão dos Selecionados:** Exibe no console a relação nominal e o índice dos candidatos aprovados na triagem.
- **Simulação de Contato:** Realiza até três tentativas de ligação para cada candidato selecionado, registrando no console se o contato foi atendido ou se atingiu o limite de tentativas.

<pre>
processo-seletivo-java/
├── src/
│   └── candidatura/
│       └── ProcessoSeletivo.java   # Classe principal com toda a lógica de triagem e contato
└── README.md                       # Documentação do repositório
</pre>

---

## ⚙️ Pré-requisitos

Para executar o projeto localmente, é necessário ter:

- **Java JDK** (versão 11 ou superior) instalado e configurado nas variáveis de ambiente.
- IDE de desenvolvimento, como **IntelliJ IDEA**, **Eclipse** ou **Visual Studio Code** (com *Extension Pack for Java*).
- Git instalado para clonar o repositório.

---

## 🚀 Como executar o projeto

### 1. Clone o repositório

<pre>
git clone https://github.com/GuxtaPires/processo-seletivo-java.git
</pre>

### 2. Acesse a pasta do projeto

<pre>
cd processo-seletivo-java
</pre>

### 3. Compile e execute a aplicação

Compile o arquivo principal e execute pelo terminal a partir da pasta `src`:

<pre>
cd src
javac candidatura/ProcessoSeletivo.java
java candidatura.ProcessoSeletivo
</pre>

*(Alternativamente, abra o projeto na sua IDE e execute o método `main` da classe `ProcessoSeletivo`).*

---

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto envolve conceitos fundamentais da programação em Java:

- Estruturas condicionais (`if`, `else if`, `else`) para regras de avaliação salarial.
- Estruturas de repetição (`for`, `while`, `do-while`) para iteração de candidatos e tentativas de contato.
- Manipulação de arrays (`String[]`) e controle de índices.
- Modularização de código por meio de métodos estáticos com parâmetros e retornos tipados.
- Simulação de cenários dinâmicos utilizando `ThreadLocalRandom` e `Random`.

---

## 🔮 Possíveis evoluções

- Orientação a Objetos completa com criação de classes de domínio (`Candidato`, `Vaga`, `Recrutador`).
- Entrada dinâmica de candidatos e salários via `Scanner` ou leitura de arquivos CSV/JSON.
- Persistência do histórico de seleções e tentativas de contato em banco de dados relacional.
- Evolução para uma API REST com **Spring Boot** para gerenciamento completo de processos seletivos.

---

## 👨‍💻 Desenvolvedor

**Gustavo Pires**

Estudante e profissional da área de tecnologia, com interesse em desenvolvimento de software, análise de dados, Business Intelligence e automação de processos.

<p align="left">
  <a href="https://github.com/GuxtaPires">
    <img src="https://img.shields.io/badge/GitHub-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/gustavodasilvapires">
    <img src="https://img.shields.io/badge/LinkedIn-813dd1?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <i>Projeto desenvolvido para praticar lógica de programação e controle de fluxo durante o curso de Java da DIO.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:813dd1,55:35156b,100:0d1117&section=footer" width="100%" alt="Footer"/>
</p>
