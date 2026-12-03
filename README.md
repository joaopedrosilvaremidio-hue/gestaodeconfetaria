# Doce Gestão

Primeira versão de um painel web para gestão de confeitaria.

## Como executar
- Abra `index.html` no navegador ou publique o repositório como site estático na Vercel.
- Não há dependências ou etapa de build.
- Os dados desta versão são salvos no armazenamento local do navegador (`localStorage`). Use o mesmo navegador e dispositivo para continuar vendo os registros.

## Módulos incluídos
- Dashboard com entradas, saídas, resultado mensal e pedidos em aberto.
- Financeiro: lançamentos de entradas e saídas.
- Precificação: ingredientes, embalagem, mão de obra, outros custos, margem e rendimento.
- Cadastro de insumos e embalagens.
- Cadastro de receitas.
- Pedidos e agenda com atalho para WhatsApp.
- Cadastro de clientes.
- Lei dos Potes com percentuais configuráveis e simulação sobre as entradas do mês.

## Limitações importantes desta primeira versão
- Os dados ficam apenas no navegador/dispositivo atual. Ainda não existe banco de dados, login, sincronização ou backup em nuvem.
- O cadastro de receitas salva o custo e o preço final; a composição detalhada por ingrediente e baixa automática de estoque ainda precisam ser implementadas.
- O WhatsApp abre uma conversa via link; não envia mensagens automaticamente.
- A Lei dos Potes faz uma simulação e não movimenta valores em contas bancárias.
- Valores financeiros são registros informativos, não integração bancária.

## Próximas evoluções
1. Banco de dados e autenticação com isolamento dos dados de cada confeitaria.
2. Composição das receitas por insumo/embalagem e cálculo automático do custo.
3. Estoque com entradas, consumo e alertas.
4. Relatórios por período e exportação/backup.
5. Melhorias na agenda, lembretes e status de pagamento.
