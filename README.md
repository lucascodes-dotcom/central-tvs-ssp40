# Central das TVs — SSP40 OTR Display

Uma central local para duas apresentações: TV 01 (overview operacional) e TV 02 (performance das transportadoras). Esta versão começa sem dados de origem. Os indicadores dependem de um CSV compatível importado; não há conexão em tempo real.

## Teste com dados fictícios

Baixe os arquivos do repositório. Abra a central e use **Carregar CSV real** para selecionar **demonstracao.csv**. O nome do botão é o mesmo para qualquer arquivo. Os dados de exemplo foram gerados artificialmente para este portfólio e não representam a operação de nenhuma empresa.

- A base contém 84 rotas, quatro transportadoras fictícias e sete dias de janeiro de 2026.
- O último dia mostra 1.443 entregues em 1.548 despachados, ou 93,22%.
- Selecione de 01/01/2026 até 07/01/2026 para conferir o período completo com 10.131 entregues em 10.894 despachados.
- Abra a TV 01 para ver a taxa de sucesso e a TV 02 para comparar transportadoras. Também é possível salvar e testar cada tela offline.

A taxa de sucesso é a soma dos entregues dividida pela soma dos despachados. O CSV usa ponto e vírgula como separador e não contém nomes de pessoas, endereços ou identificadores reais. Este é um projeto pessoal de demonstração.

## O que é necessário
- Um navegador moderno no computador de controle.
- Um CSV compatível com a exportação usada pela central. Para testes, use dados fictícios; use dados reais somente em ambiente autorizado.
- Para TVs em dispositivos separados, acesso aos arquivos HTML offline gerados pela central.

## Como usar
1. Abra `SSP40_OTR_Central_Modelo_Vazio.html` no navegador. Não é necessário instalar um servidor para abrir a central localmente.
2. Clique em **Carregar CSV real** e selecione o CSV compatível. Confira o período, os filtros e os números exibidos.
3. Ajuste metas, slides ativos, ordem e tempo de cada tela. Clique em **Publicar atualização** para aplicar as configurações.
4. Use **Abrir TV 01** e **Abrir TV 02** para visualizar as apresentações no navegador de controle.
5. Para dispositivos separados, clique em **Salvar TV 01 offline** e **Salvar TV 02 offline**. Leve cada HTML a um local aprovado e abra-o na TV correspondente.

## Atualização e cuidados
Os arquivos offline são retratos dos slides: não recebem novas informações automaticamente. Para atualizar, importe o CSV mais recente, confira os filtros, publique a atualização e salve novamente os dois arquivos.

Os arquivos gerados podem conter dados operacionais e IDs de rotas. Não os envie para destinos não aprovados nem adicione CSVs reais a este repositório. A sincronização entre abas depende do navegador e da origem.
