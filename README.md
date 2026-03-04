# Maze Solver (Clube de Algoritmos)

Este projeto foi desenvolvido durante minha participação como aluno no **Clube de Algoritmos**. O objetivo era praticar estruturas de dados e algoritmos de busca aplicados a um problema clássico: **resolver um labirinto**.

O programa lê um arquivo contendo um labirinto, encontra um caminho da posição inicial até o objetivo e mostra o caminho sendo percorrido no terminal.

O foco do projeto era praticar conceitos fundamentais de algoritmos, especialmente:

- **BFS (Breadth-First Search)** — busca em largura  
- **DFS (Depth-First Search)** — busca em profundidade  

Atualmente o código utiliza **BFS por padrão**, mas também existe uma implementação de **DFS** comentada no `main`.

Como o projeto foi feito em contexto educacional, ele **não segue necessariamente todas as melhores práticas modernas de C++**. O objetivo principal foi explorar conceitos de algoritmos e estruturas de dados.

---

# Representação do Labirinto

O labirinto é definido em um **arquivo texto**, onde cada caractere possui um significado:

| Símbolo | Significado |
|--------|-------------|
| `.` | Caminho livre |
| `#` | Parede |
| `F` | Posição final (objetivo) |
| `X` | Caminho percorrido pelo algoritmo |

A posição inicial do algoritmo é sempre:

```
(0,0)
```

ou seja, o **canto superior esquerdo do labirinto**.

---

# Compilação

O projeto pode ser compilado usando **g++**.

```bash
g++ main.cpp -o maze
```

Se quiser ativar mensagens de debug que existem no código:

```bash
g++ main.cpp -o maze -DDEBUG
```

---

# Execução

O programa recebe **dois argumentos** na linha de comando:

```
./maze <tempo_em_ms> <arquivo_labirinto>
```

### Exemplo

```bash
./maze 100 labirinto.txt
```

Parâmetros:

- **tempo_em_ms**

  Tempo em milissegundos entre cada atualização visual do labirinto.

- **arquivo_labirinto**

  Caminho para o arquivo `.txt` contendo a definição do labirinto.

---

# Exemplo de Labirinto

Arquivo `labirinto.txt`:

```
.....
.###.
...#.
.#...
....F
```

---

# Funcionamento do Programa

O fluxo do programa é:

1. Ler o arquivo contendo o labirinto
2. Converter o conteúdo para uma **matriz de caracteres**
3. Executar o algoritmo **BFS** para encontrar o caminho até `F`
4. Reconstruir o caminho encontrado
5. Atualizar o labirinto gradualmente
6. Mostrar o progresso no terminal

Durante a execução o programa utiliza:

```cpp
system("clear")
```

para limpar o terminal e gerar uma **animação do caminho sendo percorrido**.

---

# Estrutura do Código

## `Nodo`

Representa um nó do algoritmo de busca.

Contém:

- posição `(linha,coluna)`
- ponteiro para o **pai**
- ponteiro para o **filho**

Isso permite reconstruir o caminho final percorrendo os nós até chegar ao nó inicial.

---

## `Labirinto`

Responsável por:

- armazenar o labirinto em uma matriz
- imprimir o labirinto no terminal
- atualizar o tabuleiro com o caminho encontrado
- animar a execução passo a passo

Também controla a visualização usando `sleep` para criar o efeito de animação.

---

## `speedRunnerdeLabirinto`

Classe responsável pela **busca do caminho** dentro do labirinto.

Implementa dois algoritmos:

### BFS (Breadth-First Search)

Explora o labirinto nível por nível até encontrar o objetivo.

Vantagem:
- garante encontrar o **menor caminho**.

### DFS (Depth-First Search)

Explora um caminho até o fim antes de tentar alternativas.

Essa implementação está presente no código, mas **não é usada por padrão**.

---

# Observações

- O código foi desenvolvido com foco em **aprendizado de algoritmos**, não em arquitetura de software.
- A implementação utiliza algumas abordagens simplificadas.
- O uso de `system("clear")` depende de sistemas Unix/Linux.

# Objetivo do Projeto

Este projeto foi criado principalmente para **entender na prática como algoritmos de busca funcionam**, explorando:

- grafos implícitos
- reconstrução de caminhos
- BFS vs DFS
- manipulação de matrizes
- leitura de arquivos em C++

Ele representa um exercício de aprendizado e experimentação dentro do estudo de algoritmos.