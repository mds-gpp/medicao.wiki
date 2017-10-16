| Métricas | Escala Da Medição | Objetivo da medição | Análise | 
|----------|-------------------|---------------------|------|
| Tamanho da Classe | Ordinal |Garantir que a coesão do código esteja boa | O número máximo de linhas de uma classe recomendado pelo Rubocop é 100. Logo, uma dada classe será considerada boa em relação a essa métrica caso seu tamanho não ultrapasse 100 |
| Complexidade Ciclomática | Nominal | Garantir que a testabilidade e a coesão do software estejam boas | Excelente - [0, 3) Bom - [3, 5) Regular - [5, 7) Ruim - [7, INF) | 
| Cobertura de teste | Racional | Garantir que software mantenha um nível de desempenho baseado nas condições estabelecida pela documentação| valor esperado de cobertura > 80% | 
| ABC Metric | Racional | Garantir que o número de atribuições, condicionais e branches de métodos não sejam elevados, garantindo, então, um menor acoplamento de código (fonte). A ferramenta Rubocop adaptou tal métrica para códigos Ruby. | Analisar os dados com base no indicador e se preciso, propor alguma medida |
| Nível de conhecimento | Racional | Verificar o nível de conhecimento individual | Analisar os dados com base no indicador e se preciso, propor alguma medida |
| Número de commits | Absoluta | Verificar a produtividade individual | Analisar os dados com base no indicador e se preciso, propor alguma medida |
| Gráficos Burndown e Velocity | Absoluta | Verificar a precisão de estimativas da equipe e a produtividade da mesma no decorrer das sprints | Analisar os dados com base no indicador e se preciso, propor alguma medida |