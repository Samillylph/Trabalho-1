# Organizador Pessoal

## Descrição

Este projeto foi desenvolvido para a disciplina de Estrutura de Dados I utilizando a linguagem C.

O programa é um organizador pessoal que permite gerenciar três listas diferentes:

* Lista de tarefas;
* Lista de supermercado;
* Lista de contatos.

A implementação foi feita utilizando listas lineares simples estáticas (vetores), conforme os conteúdos estudados na disciplina.

---

## Funcionalidades

O sistema permite realizar as seguintes operações em qualquer uma das listas:

* Inserir um elemento em qualquer posição;
* Remover um elemento;
* Buscar um elemento pelo primeiro campo;
* Listar todos os elementos cadastrados.

As mesmas funções são reutilizadas para as três listas, evitando repetição de código.

---

## Estrutura do Projeto

O projeto é composto pelos seguintes arquivos:

* **lista.h**: contém as estruturas de dados e os protótipos das funções.
* **lista.c**: implementa as operações da lista (inserção, remoção, busca e listagem).
* **main.c**: contém o menu principal e a interação com o usuário.

---

## Compilação

Para compilar o programa utilizando o GCC, execute o comando:

```bash
gcc main.c lista.c -o organizador
```

---

## Execução

Após a compilação, execute o programa.

### Linux

```bash
./organizador
```

### Windows

```bash
organizador.exe
```

---

## Estrutura de Dados Utilizada

Foi utilizada uma lista linear simples estática implementada por meio de vetores.

Cada lista possui um vetor para armazenar os registros e uma variável que controla a quantidade de elementos cadastrados.

---

## Autora

Nome: Samilly de Sousa Oliveira
Disciplina: Estrutura de Dados I
Professora: Cornelia Janayna Pereira Passarinho 