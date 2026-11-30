# Painéis de Avaliação Responsável da Pesquisa (RRA) — CNPq

Repositório público de visualização e transparência ativa dos dados do **Quadro de Avaliação Responsável da Pesquisa (RRA - Bolsas Produtividade 2027–2029)** do Conselho Nacional de Desenvolvimento Científico e Tecnológico (CNPq).

Desenvolvido para subsidiar a Diretoria de Cooperação Institucional, Internacional e Inovação (DCTI) e a Presidência do CNPq com análises de conformidade com a Declaração de São Francisco (DORA) e o Acordo CoARA.

---

## 🌐 Acesso Online aos Painéis Interativos

Os painéis estão hospedados publicamente no **GitHub Pages**:

1. 📊 **[Painel de Pesos dos Critérios por Programa Básico & Clusters K-Means](https://albertocampossilva.github.io/cnpq_paineis/)**
   - Mapeamento detalhado dos 90 Programas Básicos em 49 Comitês de Assessoramento (CAs).
   - Análise de agrupamento não-supervisionado (K-Means) em 4 correntes metodológicas.
   - Mosaico com 90 mini-gráficos de linha (small multiples) e comparativo com o padrão DCTI.
   - Alternância entre Bolsas PQ, Bolsas DT e Bolsas PQ-Sr.

2. 🏛️ **[Painel Executivo de Apresentação à Presidência (RRA & DORA)](https://albertocampossilva.github.io/cnpq_paineis/painel_apresentacao_presidencia.html)**
   - Painel estruturado em formato de apresentação executiva por slides (1 a 7) e modo documento.
   - Matriz completa de conformidade com a Declaração DORA (indicadores aderentes, violações e transição).
   - Estimativas de custos de bases pagas (WoS, Scopus, SciVal, InCites) vs. alternativas abertas (OpenAlex).

3. 🎓 **[Painel de Tempo de Doutorado e Vínculos Institucionais](https://albertocampossilva.github.io/cnpq_paineis/painel_tempo_doutorado_vinculos.html)**
   - Distribuição das exigências de anos de doutorado para bolsas PQ por comitê.
   - Mapeamento de critérios de vínculo institucional ativo, aposentados e pesquisadores regionais.

---

## 🛠️ Tecnologias Utilizadas
- **Visualização:** HTML5, Tailwind CSS, Chart.js, SVG Sparklines
- **Machine Learning:** Scikit-Learn (K-Means, PCA)
- **Dados:** Python (`openpyxl`, `pandas`), consultas estruturadas ao banco CNPq.
- **Hospedagem:** GitHub Pages
