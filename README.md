# Simulated Annealing para 3-SAT

Implementação em **C** da meta-heurística **Simulated Annealing (Recozimento Simulado)** aplicada ao problema de satisfatibilidade booleana **3-SAT** em instâncias no formato DIMACS (`.cnf`), acompanhada de script em **Python** (`pandas` + `matplotlib`) para análise de convergência e distribuição estatística das execuções.

## O problema resolvido

O **3-SAT** é um problema clássico NP-completo: dada uma fórmula booleana na Forma Normal Conjuntiva (CNF) com 3 literais por cláusula, busca-se uma atribuição binária para as variáveis que torne todas as cláusulas verdadeiras.

Neste projeto, o problema é formulado como minimização da proporção de cláusulas insatisfeitas:

$$f(x) = \frac{\text{cláusulas falsas}(x)}{\text{total de cláusulas}}$$

Uma atribuição ótima (solução satisfatível) ocorre quando $f(x) = 0$, condição na qual o algoritmo encerra antecipadamente a execução.

## Como o algoritmo funciona

Ambas as implementações compartilham o mesmo núcleo heurístico em C:

- **Solução inicial:** vetor binário aleatório embaralhado via Fisher-Yates (`inicia_valores`).
- **Vizinhança:** perturbação *1-bit flip* (`gerar_vizinho`), invertendo uma variável aleatória por iteração.
- **Critério de aceitação (Metropolis):** aceita sempre soluções melhores ($\Delta < 0$) e aceita pioras com probabilidade $e^{-\Delta / T}$ para escapar de ótimos locais.
- **Equilíbrio térmico:** a temperatura é atualizada a cada `SAMAX = 5` iterações ao longo de `ITERACOES = 5000` passos, repetidos por `RODAGENS = 10` execuções independentes (calculando média, desvio padrão e número de soluções ótimas).

### Esquemas de resfriamento comparados

| Arquivo | Calibração de $T_0$ | Fórmula de resfriamento |
|---|---|---|
| `annealing_com_T0.c` | Amostra `50` vizinhos da solução inicial e define $T_0$ como o pior custo encontrado | Hiperbólico (*Cooling Schedule 7*): $T = \frac{T_0 - T_N}{\cosh(10 \cdot \text{iter} / N)} + T_N$, com $T_N = 10^{-4}$ |
| `annealing_sem_T0.c` | Sem calibração prévia ($T$ parte de `1.0`) | Polinomial: $T = \left(1 - \frac{\text{iter}}{\text{it\_max}}\right)^{t}$, com fator $t = 5{,}0$ |

## Instâncias de teste (`instances/`)

As instâncias seguem a região de transição de fase do 3-SAT (razão cláusulas/variáveis $\approx 4{,}26\text{–}4{,}55$):

| Arquivo | Variáveis (`ESCALA`) | Cláusulas (`LINHAS`) |
|---|---|---|
| `instances/20.cnf` | 20 | 91 |
| `instances/100.cnf` | 100 | 430 |
| `instances/250.cnf` | 250 | 1065 |

## Estrutura do repositório

```text
.
├── annealing_com_T0.c       # Simulated Annealing com calibração de T0 e resfriamento cosh
├── annealing_sem_T0.c       # Simulated Annealing com resfriamento polinomial sem T0
├── instances/
│   ├── 20.cnf               # 20 variáveis, 91 cláusulas
│   ├── 100.cnf              # 100 variáveis, 430 cláusulas
│   └── 250.cnf              # 250 variáveis, 1065 cláusulas
├── plot.py                  # Gera curva de convergência e boxplot (matplotlib + pandas)
├── convergencia*.csv        # Histórico de convergência exportado pelas execuções
└── resultados_finais.csv    # Qualidade final de cada rodagem (entrada do boxplot)
```

## Como compilar e executar

### 1. Compilar e rodar o algoritmo em C

```bash
# Versão com calibração de T0 (Cooling Schedule 7)
gcc annealing_com_T0.c -O2 -lm -o sa_com_t0
./sa_com_t0

# Versão sem calibração de T0 (resfriamento polinomial)
gcc annealing_sem_T0.c -O2 -lm -o sa_sem_t0
./sa_sem_t0
```

> **Para trocar a instância:** ajuste `ESCALA`, `LINHAS` e o caminho em `pega_clausulas("instances/...", dados)` conforme a tabela de instâncias acima e recompile.

Cada execução gera automaticamente `convergencia.csv` e `resultados_finais.csv` na raiz do repositório.

### 2. Gerar os gráficos (convergência e boxplot)

Requisitos: Python 3 com `pandas` e `matplotlib`.

```bash
pip install pandas matplotlib
python plot.py
```

O script abre dois gráficos:
1. **Curva de convergência** da última rodagem (estado atual vs. melhor solução global).
2. **Boxplot** da qualidade final nas 10 rodagens (com média, mediana e dispersão individual).

## Limitações conhecidas e trade-offs

- **Parâmetros em tempo de compilação:** `ESCALA`, `LINHAS`, `ITERACOES` e o arquivo `.cnf` estão definidos via `#define` no código-fonte em vez de argumentos de linha de comando (`argc`/`argv`).
- **Avaliação completa por iteração:** `calcula_qualidade` reavalia todas as cláusulas em $O(M)$ a cada vizinho; em instâncias maiores, avaliação incremental (atualizando apenas as cláusulas ligadas à variável invertida) reduziria drasticamente o custo por iteração.
- **Reprodutibilidade:** utiliza `srand(time(NULL))`, sem parâmetro opcional de *seed* fixa para reproduzir exatamente uma mesma rodada.
