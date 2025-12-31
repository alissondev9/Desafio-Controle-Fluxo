# Desafio de Controle de Fluxo - Java

Este projeto foi desenvolvido como parte de um desafio para praticar os conceitos de **controle de fluxo**, **exceções customizadas** e **interação via terminal** utilizando a linguagem Java.

## 📝 Descrição do Projeto

O sistema recebe dois números inteiros via terminal. Com esses números, o programa realiza uma contagem baseada na subtração entre o segundo e o primeiro parâmetro.

- Se você passar os números `12` e `30`, o sistema realizará `18` interações (30 - 12), imprimindo: *"Imprimindo o número 1"*, *"Imprimindo o número 2"*, e assim por diante.
- **Regra de Negócio:** Se o primeiro parâmetro for **maior** que o segundo, o sistema lançará uma exceção customizada chamada `ParametrosInvalidosException`.

## 🛠️ Tecnologias Utilizadas

* **Java 11+** (ou versão superior)
* **Scanner API** (para entrada de dados)
* **Tratamento de Exceções** (`try-catch` e `throw`)