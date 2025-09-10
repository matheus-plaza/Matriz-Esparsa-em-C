# Matriz-Esparsa-em-C
Projeto: Matriz com Ponteiros em C
O que o projeto faz?
Este é um programa em C que cria uma matriz (uma tabela de números) do tamanho que o usuário desejar. Ele possui um menu simples no terminal para interagir com a matriz.

Como ele funciona?
Em vez de usar um array normal, a matriz é construída com "nós" ligados por ponteiros. Cada nó guarda um número e se conecta com seus quatro vizinhos (cima, baixo, esquerda e direita), como uma teia.

A ideia inicial era fazer uma Matriz Esparsa (que economiza memória), mas a versão atual cria a estrutura completa, funcionando como uma matriz densa.

Funcionalidades
Criar uma matriz com qualquer tamanho.

Adicionar números em qualquer posição.

Imprimir a matriz completa.

Buscar um número e ver sua posição.

Ver os 4 vizinhos de qualquer número.

Calcular a transposta da matriz.

Encerrar o programa e liberar a memória.

Como usar
Para compilar:

Bash

gcc main.c matriz.c -o programa
Para executar:

Bash

./programa
