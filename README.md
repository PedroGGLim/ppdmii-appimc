# Calculadora de IMC (Android)

## 📱 Descrição do Projeto

Aplicativo Android desenvolvido em Java que realiza o cálculo do Índice de Massa Corporal (IMC).
O aplicativo permite que o usuário informe seu nome, peso e altura para calcular o IMC e visualizar o resultado em uma nova tela com a classificação correspondente.

## ⚙️ Funcionamento

O funcionamento do aplicativo ocorre da seguinte forma:

1. O usuário informa:

   * Nome
   * Peso (em kg)
   * Altura (em metros)

2. Ao clicar no botão **Calcular**, o aplicativo:

   * Calcula o IMC utilizando a fórmula:

   IMC = peso / (altura × altura)

3. Após o cálculo, o sistema abre uma nova tela exibindo:

   * Nome do usuário
   * Peso
   * Altura
   * Valor do IMC
   * Classificação do IMC
   * Uma mensagem motivacional

4. A classificação é feita com base nos valores padrão de IMC:

| IMC            | Classificação  |
| -------------- | -------------- |
| Menor que 18.5 | Abaixo do peso |
| 18.5 – 24.9    | Peso normal    |
| 25 – 29.9      | Sobrepeso      |
| 30 ou mais     | Obesidade      |

5. O botão **Voltar** retorna para a tela inicial.

## 🛠️ Tecnologias Utilizadas

* Java
* Android SDK
* Material Design
* Android Studio

## 📂 Estrutura do Aplicativo

O aplicativo é composto por duas telas principais:

* **MainActivity**

  * Tela inicial para entrada dos dados do usuário

* **ResultadoActivity**

  * Tela responsável por exibir o resultado do cálculo do IMC

## 🎯 Objetivo

Este projeto foi desenvolvido como atividade prática da disciplina **Programação para Dispositivos Móveis**, com o objetivo de aplicar conceitos de:

* Desenvolvimento Android
* Navegação entre Activities
* Manipulação de dados entre telas
* Cálculo e exibição de resultados em aplicativos móveis.
