# 🧮 Calculadora de IMC com JavaScript

Este é um projeto de uma **Calculadora de Índice de Massa Corporal (IMC)** desenvolvida para a Web utilizando tecnologias
fundamentais do Front-end: **HTML5, CSS3 e JavaScript Puro**. 

O projeto foi desenvolvido seguindo o passo a passo e a didática das aulas do professor **Renato Gava** no YouTube.

## 📱 Funcionalidades do Projeto
- **Captura de Dados:** Coleta do nome, peso e altura informados pelo usuário por meio de elementos de formulário (`input`).
- **Manipulação do DOM:** Atualização dinâmica da interface para exibir o resultado em uma área (`div`) sem a necessidade
-  de recarregar a página.
- **Estrutura de Decisão:** Uso de condicionais no JavaScript para calcular o índice preciso e retornar a mensagem com a
-  classificação de peso correta baseada nas faixas da OMS.

## 🛠️ Tecnologias Utilizadas
- **HTML5:** Estruturação semântica da página e das caixas de entrada.
- **CSS3:** Estilização visual dos componentes, botões e container.
- **JavaScript (ES6):** Lógica de cálculo, escuta de eventos de clique (`addEventListener`) e manipulação de texto dinâmico.

## 📐 Lógica Aplicada
A fórmula matemática executada no script realiza a divisão do peso pela altura elevada ao quadrado:
```javascript
imc = peso / (altura * altura)
```

## 🧑‍🏫 Créditos e Referências
Projeto de estudos realizado com base no tutorial do canal do [Renato Gava no YouTube](https://www.youtube.com/@renatogava).
