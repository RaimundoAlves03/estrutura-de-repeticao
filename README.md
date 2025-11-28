# estrutura-de-repeticao

📄  Geração de Números Pares com FOR

Este README fornece uma documentação estruturada sobre o projeto, destacando seu objetivo e a representação algorítmica utilizada, nomeadamente o Pseudocódigo. O código-fonte apresentado é um script simples em Python que demonstra o uso da estrutura de repetição for para iterar e exibir números pares dentro de um intervalo específico.

🌟 1. Objetivo do Projeto

O objetivo principal deste projeto é ilustrar de forma clara e concisa o uso de estruturas de controle de fluxo, especificamente o loop for, em uma linguagem de programação (Python) para realizar uma tarefa repetitiva: a geração e exibição de números pares em um intervalo definido (de 2 até 100, inclusivo).

💻 2. Código-Fonte

O código-fonte do projeto está implementado em Python.

📜 3. Representação Algorítmica (Pseudocódigo)

Para fins de documentação e compreensão do fluxo lógico antes da implementação em código, a lógica do algoritmo é representada a seguir utilizando Pseudocódigo.

Pseudocódigo (Linguagem Português Estruturado)

ALGORITMO Exibir_Pares

// Descrição: Exibe os números pares de 2 até 100.

VARIAVEIS

    numero : INTEIRO

INICIO

    ESCREVER "Numeros pares de 2 ate 100 com FOR"
    
    // Inicia a contagem em 2, vai até 100, pulando de 2 em 2 (somente pares)
    PARA numero DE 2 ATE 100 PASSO 2 FACA
        ESCREVER numero
    FIM_PARA
    
    FIM_ALGORITMO

💡 4. Análise e Explicação

4.1 Estrutura de Repetição (for)
O coração deste algoritmo é a estrutura for (ou PARA no Pseudocódigo), que permite a execução de um bloco de código um número definido de vezes.

No código Python, a função range(2, 101, 2) gera uma sequência de números:

Início: 2 (primeiro número par).

Fim: 101 (a repetição vai até 100, pois o segundo parâmetro é exclusivo).

Passo: 2 (garante que apenas números pares sejam gerados, pois a cada iteração, o valor é incrementado em 2).

4.2 Técnica de Representação
O Pseudocódigo foi escolhido como técnica de representação algorítmica por ser uma linguagem intermediária entre a linguagem natural e a linguagem de programação. Ele foca na lógica e na estrutura de controle, tornando o algoritmo independente da sintaxe específica de Python, facilitando a revisão e o entendimento do fluxo por qualquer pessoa, independentemente da sua familiaridade com Python.
