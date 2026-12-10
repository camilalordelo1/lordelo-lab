# Knowledge Base — Estruturas de Dados II

## 1. Contexto e objetivo
- Disciplina: Algoritmos e Estruturas de Dados II, ADS, UNICAMP (Limeira).
- Objetivo: preparar a estudante para o exame final, que abrange o semestre inteiro.
- As aulas foram em **Python**. Todos os exemplos, exercícios de programação e implementações didáticas devem usar Python 3, mesmo quando a bibliografia utiliza C/C++.
- O arquivo `index.html` é a versão inicial da plataforma. Inspecione seu conteúdo antes de alterar. Preserve funcionalidades úteis e melhore a implementação existente.
- Não há confirmação do programa detalhado completo nem dos enunciados integrais das provas. O conteúdo abaixo é uma consolidação do histórico de estudo, não uma transcrição oficial. Não invente questões originais do professor.

## 2. Ementa fornecida
Temas complementares em Estrutura de Dados. Atividades práticas de desenvolvimento e implementação de programas e projetos utilizando Estruturas de Dados sob orientação docente.

## 3. Bibliografia fornecida
### Básica
- Langsam, Y.; Augenstein, M. J.; Tenenbaum, A. M. Data Structures using C and C++. 2ª ed. Prentice Hall of India, 2007.
- Wilson, R. J. Introduction to Graph Theory. 4ª ed. Addison Wesley, 1996.
- Gamma, E.; Helm, R.; Johnson, R.; Vlissides, J. Design Patterns: elements of reusable object-oriented software. Addison-Wesley, 1997.
### Complementar
- Deitel, H. M. C++ How to Program. 6ª ed., 2007.
- Josuttis, N. M. The C++ Standard Library: A Tutorial and Reference. 1ª ed., 1999.
- Ford, W. H.; Topp, W. R. Data Structures with C++ Using STL. 2ª ed., 2001.
- Nyhoff, L. R. ADTs, data structures, and problem solving with C++. 2ª ed., 2005.
- Edelweiss, N.; Galante, R. Estruturas de dados. Bookman/Artmed, 2009.
Use as referências para fundamentação conceitual; não atribua capítulos, páginas ou citações textuais sem verificação. STL e Design Patterns não são conteúdos confirmados do exame.

## 4. Conteúdo curricular consolidado
### Módulo 1 — Complexidade
Big O, melhor/médio/pior caso, tempo e espaço, custo amortizado, laços consecutivos/aninhados, somatórios, recursão, busca linear e binária. Exemplos Python com range, while, divisão inteira e duplicação. Custos: acesso por índice e len O(1); append/pop final O(1) amortizado; pop(0), insert(0,x), remove e busca em list O(n); dict/set O(1) médio e O(n) pior caso; deque nas extremidades O(1); fatia O(k). Explicar diferença entre Big O e limite justo Theta.
### Módulo 2 — Listas encadeadas
Nós com class, self, referências e None; simples, dupla e circular; inserção ordenada, busca e remoção; casos vazios e extremos. Acesso O(n); inserção/remoção O(1) quando as referências necessárias já são conhecidas. Distinguir list nativa (vetor dinâmico) de lista encadeada.
### Módulo 3 — Pilhas e filas
LIFO/FIFO, push/pop/peek, enqueue/dequeue; fila circular com índices módulo capacidade e fila encadeada circular com único ponteiro para o último nó (último.next é o primeiro). Implementar manualmente e comparar list/deque. Tratar underflow e overflow quando aplicável.
### Módulo 4 — Hash
Função h'(k), colisões, encadeamento separado, endereçamento aberto, sondagem linear (h'+i)%m, quadrática (h'+c1*i+c2*i²)%m, hash duplo (h1+i*h2)%m, hash universal, fator de carga, clustering, tombstones. Mostrar cada tentativa e detectar falha/ciclos; não supor que toda sondagem quadrática visita todas as posições. Hash duplo requer passo coprimo com m para cobertura completa. Custo médio O(1) sob hipóteses adequadas, pior O(n).
### Módulo 5 — ABB
Propriedade de ordenação, busca, inserção, remoção com zero/um/dois filhos, sucessor e predecessor, altura, percursos pré/em/pós-ordem e largura. Custo O(h), pior O(n). Declarar convenção para duplicatas e altura.
### Módulo 6 — AVL
Fator de balanceamento altura(esq)-altura(dir), LL/RR/LR/RL, rotações simples e duplas, inserção e remoção, atualização de alturas, reequilíbrio dos ancestrais. O(log n) para busca/inserção/remoção. Mostrar antes/depois de cada rotação e nó desbalanceado.
### Módulo 7 — Árvores B
Busca, inserção, split, promoção, remoção, empréstimo/redistribuição e fusão. Folhas no mesmo nível. Distinguir ordem m (máximo de filhos) de grau mínimo t. Para ordem m: máximo m-1 chaves, mínimo ceil(m/2)-1 em nós não raiz; exceções da raiz. Para grau mínimo t: máximo 2t-1 e mínimo t-1 chaves. Implementar corretamente a convenção escolhida; não misturar algoritmos de split para ordens ímpares e grau mínimo.
### Módulo 8 — Grafos
Vértices, arestas, graus, caminhos, ciclos, conectividade, direcionados/não direcionados, ponderados, lista/matriz de adjacência. BFS com deque, DFS com pilha/recursão, visitados, ordem de vizinhos explícita, componentes desconexas. BFS encontra menor número de arestas em grafo não ponderado. Tempo O(V+E) com listas, O(V²) com matriz para travessia completa. Dijkstra, Prim, Kruskal e ordenação topológica são complementares não confirmados.
### Módulo 9 — Ordenação e Heap
Quicksort: pivô, particionamento, recursão, médio O(n log n), pior O(n²). Mergesort: divisão e intercalação, O(n log n), estável na implementação adequada, memória auxiliar usual O(n). Heapsort: Max-Heap, construção bottom-up O(n), extração e heapify, pior O(n log n), normalmente instável. Índices zero-based: esquerda 2i+1, direita 2i+2, pai (i-1)//2 para i>0. Comparar estabilidade, memória, melhor/médio/pior caso. Bubble/Insertion/Selection como revisão complementar. Não usar sorted() para substituir os algoritmos didáticos.
### Módulo 10 — Matrizes esparsas
Densa, lista simples de não nulos, listas por linha, lista ortogonal, COO, CSR, CSC. Busca, inserção, atualização, remoção, soma, multiplicação, transposição. Esparsidade = zeros/total. Espaço: densa O(mn), COO O(k), CSR O(k+m), CSC O(k+n), ortogonal com cabeçalhos O(k+m+n). k é número de não nulos. Mostrar arrays de valores, índices e ponteiros; validar dimensões e zeros. Trabalho anterior em Python/Colab, medição perf_counter, assert, média/desvio-padrão; parâmetros históricos mencionados: dimensões 100–5000, esparsidade 50–99,9%, até 10 repetições. Confirmar no notebook original antes de tratar como metodologia definitiva.

## 5. Histórico e prioridades pedagógicas
- P1: complexidade, estruturas fundamentais, Hash, ABB/AVL.
- P2: Árvores B, grafos (BFS/DFS), Quicksort, Mergesort, Heapsort.
- A estudante já relatou familiaridade com Árvores B e dificuldade com Heapsort; Hash, AVL e complexidade merecem prática intensiva. Reavaliar com diagnóstico.
- Sequências recuperadas no histórico, para exercícios de treino (não enunciados oficiais completos): AVL 2,3,5,6,8,1; AVL 23,33,44,9,0,20,70,2,21 e remoções 0,70,33; AVL 3,12,44,9,10,50,0,2,4; Hash 10,20,5,7,1.
- Materiais mencionados anteriormente, não anexados a este pacote: ExerciciosDeP1s.pdf, Relatorio_Tecnico_Matrizes_Esparsas_Revisado.pdf, Notebook_Matrizes_Esparsas_Colab.ipynb, Relatório Técnico - Estruturas para Matrizes Esparsas.pdf. Solicitar arquivos se necessário; não fingir acesso.

## 6. Requisitos da plataforma
- Interface em português brasileiro, responsiva, moderna, clara e acadêmica. Versão inicial usa azul escuro, lavanda e verde; manter ou aprimorar com consistência visual.
- Dashboard, menu lateral por módulo, busca, progresso, retomada de estudos, modo claro/escuro opcional.
- Cada aula: objetivo, pré-requisitos, teoria, exemplo resolvido, código Python comentado, visualização, complexidades, pegadinhas, exercícios graduais e resumo.
- Laboratórios: entrada personalizada, execução passo a passo, avançar/voltar/reiniciar, velocidade quando houver animação, destaque de nós/índices, histórico de operações, explicação do passo atual. Simuladores devem refletir o algoritmo Python mostrado.
- Exercícios: múltipla escolha, interpretação de código, construção manual, rastreamento de algoritmos e implementação; gabarito oculto até tentativa, feedback explicativo, revisão de erros. Questões novas devem ser identificadas como autorais, não provas reais.
- Simulado geral com questões distribuídas entre P1/P2, cronômetro opcional, nota, desempenho por assunto e revisão dos erros.
- Flashcards e tabela de complexidades; progresso localStorage com opção de reset; evitar dependência de conta/backend sem necessidade.
- Editor Python executável como melhoria: avaliar Pyodide em Web Worker, com timeout/cancelamento e tratamento de erros. Não fingir execução Python com JavaScript. Se depender de CDN, indicar que requer internet; manter teoria e simuladores offline. O HTML inicial não possui execução livre de Python confirmada.
- Acessibilidade: navegação por teclado, foco visível, contraste, rótulos, não depender só de cor, layout mobile.

## 7. Critérios de aceite e testes
1. Inspecionar HTML existente e identificar funcionalidades reais, bugs e lacunas antes de implementar.
2. Todos os dez módulos acessíveis e com conteúdo em Python 3; sem exemplos C/C++ como linguagem principal.
3. Testar Hash com colisões e tabela cheia; AVL com quatro rotações e remoções; Árvores B com splits e remoções conforme convenção; BFS/DFS com ciclos e desconexão; ordenações com vazios, duplicatas e negativos; matrizes com linhas/colunas vazias e dimensões incompatíveis.
4. Verificar que resultados dos simuladores correspondem aos algoritmos, que os quizzes corrigem corretamente e que progresso persiste após recarregar.
5. Testar desktop/mobile e console do navegador; informar testes realmente executados e limitações. Não afirmar cobertura integral do exame sem materiais oficiais.
6. Preservar funcionamento local/offline quando possível. Se dividir em arquivos, entregar estrutura clara e instruções para execução. Preferir HTML único se viável.

## 8. Instrução inicial ao Codex
Leia este KB e o arquivo estruturas.html integralmente. Faça uma auditoria do projeto atual, identifique lacunas e erros, e implemente uma versão mais completa, didática e interativa para o exame final. Não apenas redesenhe a interface: aprofunde o conteúdo e assegure correção algorítmica. Priorize Python, exercícios práticos e visualizações passo a passo. Use o KB como requisitos e contexto, distinguindo conteúdos confirmados no histórico de tópicos complementares. Preserve funcionalidades existentes que estejam corretas. Execute testes possíveis, documente decisões, limitações e como abrir a versão final. Não invente acesso a provas ou bibliografia não fornecida.
