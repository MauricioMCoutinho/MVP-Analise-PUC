# MVP - Análise de Dados e Boas Práticas
Análise da evolução do catálogo de jogos e das vendas da PlayStation, com foco nos consoles PS3, PS4 e PS5.
## Resumo do trabalho
Este projeto investiga o comportamento comercial e a composição do catálogo da PlayStation. A análise combina dados de vendas regionalizadas e metadados dos jogos para responder duas perguntas:
- Como se distribuem geograficamente as vendas dos cinco jogos mais populares de PS3, PS4 e PS5?
- Existe associação entre a geração do console e a preferência por gêneros de jogos?
O conjunto de dados contém **4.963 registros** e **18 variáveis**. Após o tratamento, a base de vendas foi mantida integralmente com **4.963 linhas**, enquanto a análise de gêneros ficou com **2.541 registros** válidos após a remoção de gêneros não informados.
## Principais resultados
- **Mercado regional:** no PS3 e PS4, América do Norte e regiões PAL concentram a maior parte das vendas dos principais títulos. `Grand Theft Auto V` é o líder em vendas globais entre os jogos dessas gerações.
- **Franquias de alto desempenho:** a série `Call of Duty` aparece entre os jogos mais vendidos da geração PS3.
- **Mercado japonês:** o ranking geral não representa adequadamente as preferências locais. O Japão apresenta maior interesse em franquias como `Monster Hunter`, `Final Fantasy` e `Dragon Quest`, com forte participação de RPG.
- **Evolução dos gêneros:** o PS3 apresenta um catálogo mais distribuído; nas gerações recentes, Adventure e Indie ganham participação, enquanto Arcade perde relevância.
Os resultados confirmam parcialmente a hipótese sobre distribuição regional, pois o PS5 não possui dados regionais suficientes no dataset. A hipótese sobre a relação entre geração e gêneros é confirmada, mas a análise mede o catálogo cadastrado e não o volume de vendas por gênero.
## Base de dados
- **Fonte:** [PlayStation Sales and Metadata (PS3, PS4, PS5)](https://www.kaggle.com/datasets/gvidalguiresse/playstation-sales-and-metadata-ps3ps4ps5)
- **Arquivo local:** `PlayStation Sales and Metadata (PS3PS4PS5) (Oct 2025).csv`
- **Licença:** CC BY-NC-SA 4.0
- **Recorte:** registros associados a PS3, PS4 e PS5
- **Atualização dos dados:** outubro de 2025
Variáveis relevantes incluem nome do jogo, console, publicadora, desenvolvedora, vendas totais e regionais, avaliações, gêneros e plataformas.
### Decisões de tratamento
- **PS5 na análise regional:** a métrica não foi incluída no gráfico regional porque as vendas por região estão quase totalmente ausentes. Usar `Total Shipped` como substituto seria metodologicamente incorreto, pois representa unidades enviadas às lojas, não vendas efetivas.
- **Valores ausentes de gênero:** os registros foram classificados temporariamente como `Não Especificado` e removidos das proporções. O método evita inflar a categoria ausente e distorcer os gêneros válidos.
- **Gêneros compostos:** para cada registro, foi considerado apenas o primeiro gênero informado.
- **Ranking japonês:** foi criada uma visualização separada, pois o volume agregado do ranking mundial mascara as preferências específicas do público local.
## Estrutura do projeto
```text
.
├── MVP_Análise_de_Dados_PUC_.ipynb
├── PlayStation Sales and Metadata (PS3PS4PS5) (Oct 2025).csv
└── README.md
```
## Como executar
Abra o notebook no Google Colab deste repositório. 
O notebook carrega o CSV diretamente do repositório do projeto. Isso permite reproduzir a análise sem uma etapa manual de download.

## Limitações e próximos passos
- Não há perfil demográfico dos compradores.
- A análise regional do PS5 é limitada pela ausência de dados.
- A participação de gênero representa frequência no catálogo, não vendas por gênero.
- Cerca de 40% dos gêneros originais estavam ausentes e foram removidos.
- O mercado japonês não está completo sem dados de outras plataformas populares na região.
Como próximos passos, o estudo pode integrar outras plataformas, buscar dados mais precisos do PS5, e comparar a evolução dos gêneros com o volume efetivo de vendas.
