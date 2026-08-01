<div align="center">
  <h1>🌌 Mecânica Clássica Computacional (PGF5005)</h1>
  <p><i>Projetos e simulações de sistemas dinâmicos desenvolvidos na pós-graduação.</i></p>

  ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
  ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
  ![NumPy](https://img.shields.io/badge/Numpy-777BB4?style=for-the-badge&logo=numpy&logoColor=white)
  ![Numba](https://img.shields.io/badge/Numba-00A3E0?style=for-the-badge&logo=numba&logoColor=white)
</div>

<br>

## 📖 Sobre o Repositório
Este repositório compila os projetos computacionais (Estudos Dirigidos) construídos para a disciplina **PGF5005 - Mecânica Clássica**. O foco metodológico abrange a resolução numérica de equações de movimento, a análise da conservação do Hamiltoniano e o mapeamento de transições para o regime caótico em sistemas não-lineares.

## 🚀 Tecnologias Utilizadas
A lógica de simulação e a análise de dados foram desenvolvidas através da linguagem Python em **Jupyter Notebooks**. Para lidar com a carga computacional das integrações, utilizou-se o compilador **Numba** (Just-In-Time) garantindo alta performance na execução dos laços e operações matemáticas.
- **Cálculo Numérico e Otimização:** `numpy`, `numba`
- **Análise Gráfica e Visualização:** `matplotlib.pyplot`

## 📂 Projetos e Implementações

### 1️⃣ Estudo Dirigido 1: Pêndulo Simples e Evolução Temporal
Análise aprofundada da mecânica do Pêndulo Simples através de integrações de passo de tempo reduzido.
- **Dinâmica:** Investigação dos regimes de Libração e Rotação e seus respectivos desvios ao longo da evolução do sistema.
- **Métodos Numéricos:** Implementação e comparação direta entre o Método de Euler Convencional e o Método de Euler Simplético.
- **Visualização:** Gráficos da evolução temporal das coordenadas da posição ($q$) e do momento ($p$), avaliação de conservação de energia e plotagem das trajetórias no Espaço de Fase.

### 2️⃣ Estudo Dirigido 2: Dinâmica Não-Linear e Mapas de Poincaré
Estudo focado em sistemas hamiltonianos de 2 graus de liberdade, explorando ressonâncias e o comportamento caótico.
- **Algoritmos Avançados:** Implementação do Método de Newton, Decomposição LU de matrizes Jacobianas e Algoritmo de Hénon para localização exata da interseção com planos de seção.
- **Hamiltoniana de Walker-Ford:** Simulação do sistema com aplicação do Método de Euler Simplético. Análise da influência dos termos perturbativos $\alpha$ e $\beta$, caracterizando o surgimento de ilhas de estabilidade (elípticas) e fronteiras instáveis (hiperbólicas) em ressonâncias do tipo 2:2 e 2:3.
- **Hamiltoniana de Hénon-Heiles:** Modelagem computacional mapeando desde órbitas estáveis e trajetórias quase-periódicas até a emergência e o domínio do caos para altas energias ($E=0.125$ e $E=0.16667$).

## ✒️ Autores
Desenvolvido colaborativamente por:
- **Igor da Silva Oliveira**
- **Gabriel Brito Granado**
