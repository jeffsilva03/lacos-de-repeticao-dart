# lacos-de-repeticao-dart — Laços de Repetição em Dart

<div align="center">

![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Terminal](https://img.shields.io/badge/Terminal-000000?style=for-the-badge&logo=gnubash&logoColor=white)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)

**Projeto em Dart que demonstra o uso do laço `for` tradicional para iterar sobre uma lista, explorando fundamentos da linguagem como declaração de listas tipadas, acesso por índice e interpolação de strings.**

</div>

---

## Sobre o projeto

Este projeto foi desenvolvido como exercício prático dos fundamentos da linguagem Dart. A proposta foi construir um programa funcional no terminal que demonstrasse, de forma aplicada, a criação de uma lista tipada com `List<String>`, a iteração com `for` tradicional usando índice e a exibição de cada elemento com interpolação de string via `${}`.

O programa define uma lista de frutas e percorre cada elemento exibindo o índice e o valor correspondente no terminal.

## Objetivos da entrega

- Declarar uma **lista tipada** com `List<String>` e valores iniciais.
- Utilizar o **`for` tradicional com índice** para iterar sobre a lista.
- Acessar elementos da lista via **índice com `[]`**.
- Exibir cada item com **interpolação de string** usando `${}`.
- Manter o código em **um único arquivo**, legível e direto.

## Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| **Declaração de lista** | Define uma `List<String>` com cinco frutas já inicializadas |
| **Iteração com índice** | Percorre a lista do índice 0 até o último elemento |
| **Exibição formatada** | Imprime cada item no formato `[índice] valor` |

## Conceitos aplicados

```
1. List<String>       — declaração de lista tipada com valores iniciais
2. frutas.length      — propriedade para obter o tamanho da lista
3. for tradicional    — laço com variável de controle int e condição de parada
4. frutas[i]          — acesso a elemento da lista por índice
5. Interpolação ${}   — inserção de expressões dentro de strings
6. print()            — exibição de cada linha no terminal
```

## Tecnologias

- **Dart** — linguagem principal do projeto

Nenhuma biblioteca externa. Roda em qualquer ambiente com o SDK do Dart instalado.

## Estrutura do projeto

```
lacos-de-repeticao-dart/
└── main.dart    # Código-fonte completo com lista, laço for e exibição formatada
```

## Como usar

### Pré-requisitos

- Dart SDK instalado (`dart --version` para verificar)
- Terminal (Linux, macOS ou Windows com PowerShell/CMD)

### Execução

```bash
# Clone o repositório
git clone https://github.com/jeffsilva03/lacos-de-repeticao-dart.git

# Acesse a pasta
cd lacos-de-repeticao-dart

# Execute
dart main.dart
```

### Uso no terminal

```
For tradicional
[0] Maçã
[1] Banana
[2] Laranja
[3] Uva
[4] Manga
```

O programa exibe o rótulo do laço utilizado e lista cada fruta com seu respectivo índice.

## Lógica de funcionamento

O programa declara uma lista com cinco frutas e inicia um `for` tradicional que vai de `0` até `frutas.length - 1`. A cada iteração, acessa o elemento pelo índice `i` e imprime a linha formatada com interpolação de string.

```
Lista: ['Maçã', 'Banana', 'Laranja', 'Uva', 'Manga']
   ↓
for i = 0; i < frutas.length; i++
   ↓
print('[i] frutas[i]')
   ↓
Saída: 5 linhas com índice e nome da fruta
```

## Limitações conhecidas

| Limitação | Comportamento |
|---|---|
| Lista fixa no código | Os elementos são definidos diretamente no fonte, sem entrada do usuário |
| Apenas `for` tradicional | Outros laços como `for-in` e `forEach` não estão implementados neste arquivo |

> Essas limitações são intencionais para o escopo do exercício. A implementação de `for-in`, `forEach` e leitura dinâmica de dados pode ser explorada como próximo passo.

## Licença

Este projeto é de uso livre para fins educacionais. Sinta-se à vontade para adaptar, expandir e usar como base de estudo.

---

<div align="center">

Desenvolvido como exercício prático dos fundamentos da linguagem Dart.

</div>
