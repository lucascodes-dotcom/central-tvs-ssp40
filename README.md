# Central das TVs — SSP40 OTR Display

Uma central local para duas apresentações: TV 01 (overview operacional) e TV 02 (performance das transportadoras). Esta versão começa sem dados de origem. Os indicadores dependem de um CSV compatível importado; não há conexão em tempo real.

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
