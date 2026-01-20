# Desafio 1 — Algorithms & Clean Code

## Objetivo

Implementar soluções eficientes para desafios algorítmicos clássicos, com foco em legibilidade, testes e análise de complexidade, simulando o padrão esperado em entrevistas técnicas.

## Stack Sugerida
- Java ou Kotlin
- JUnit / Kotest
- Gradle ou Maven

## Desafios Obrigatórios

### 1. Longest Palindromic Substring

Dado uma string, retorne a maior substring que seja um palíndromo.

__Exemplo:__

```text
Input: "babad"
Output: "bab" ou "aba"
```

#### Requisitos
- Solução com complexidade O(n²) ou melhor
- Explicação da estratégia usada
- Testes de unidade cobrindo edge cases

### 2. Minimum Coin Change

Dado um valor e um conjunto de moedas, retorne o menor número de moedas necessárias para formar o valor.

__Exemplo:__

```text
Coins: [1, 2, 5]
Amount: 11
Output: 3 (5 + 5 + 1)
```

#### Requisitos
- Implementação usando programação dinâmica
- Retornar -1 se não for possível
- Testes de unidade

### 3. LRU Cache

Implementar um cache LRU (Least Recently Used).

#### Requisitos
- Operações get e put em O(1)
- Uso de estruturas adequadas (HashMap + Double Linked List)
- Testes validando comportamento do cache

#### Nice to Have
- Benchmark simples de performance
- Comparação entre duas abordagens
- README explicando decisões técnicas

#### O que será avaliado
- Clareza de código
- Organização de pacotes
- Testes bem escritos
- Análise de complexidade
- Capacidade de explicar decisões











