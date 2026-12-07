# Meu Financeiro

Aplicativo web responsivo para controle de entradas e despesas.

## Como executar
- Extraia os arquivos.
- Para testar rapidamente, abra `index.html` em um navegador moderno.
- Para instalar como aplicativo e habilitar o modo offline/PWA, sirva a pasta por HTTPS ou localhost (por exemplo, com VS Code Live Server).

## Recursos
- Entradas e despesas fixas/variáveis.
- Detalhamento de compras e estabelecimento.
- Recorrências mensais para despesas.
- Dashboard com saldo, gráficos e despesas por categoria.
- Filtros, edição e exclusão de lançamentos.
- Banco local IndexedDB.
- Backup/restauração JSON.
- Exportação CSV compatível com Excel.

## Atenção
Os dados ficam no perfil do navegador e dispositivo. Faça backups regulares. O arquivo CSV abre no Excel; a aplicação não cria diretamente um arquivo `.xlsx`.
