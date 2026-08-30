# Árvore-B (B-Tree) em C
Uma implementação de alta performance da estrutura de dados **Árvore-B (B-Tree)** em C, seguindo rigorosamente os algoritmos especificados em *Introduction to Algorithms* (CLRS).
Inclui suporte nativo para exportação dos grafos da árvore para renderização vetorial via **Graphviz**.

---

## Funcionalidades
- **Divisão Preventiva:** Divisão automática de nós durante o percurso descendente da árvore, garantindo inserções eficientes em $O(\log n)$.
- **Suporte Completo à Remoção:** Gerenciamento completo de underflow com empréstimo de chaves e fusão de nós.
- **Ordem Configurável:** Grau mínimo da árvore ($t$) ajustável através da constante de compilação `ORDEM`.
- **Visualizador Graphviz:** Gera arquivos `.dot` estruturados para renderizar visualmente páginas e chaves como registros encadeados.

---

## Visualização
O projeto gera uma representação visual dos nós e chaves da árvore:

<img width="1077" height="157" alt="arvore_btree" src="https://github.com/user-attachments/assets/7d57a67c-91bd-418a-81c7-6719f79bdc32" />



---

## Compilação e Execução
### Pré-requisitos
Certifique-se de ter o `gcc` e o `graphviz` instalados no seu sistema (Linux):
```bash
sudo apt update
sudo apt install build-essential graphviz
```
