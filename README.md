# Controle de Assinaturas

Aplicativo web **100% local e offline (PWA)** para controle pessoal de assinaturas mensais e anuais.

## Funcionalidades

- **Resumo financeiro (BRL)**: total mensal, total anual, renovações nos próximos 7 dias e economia potencial.
- **Gráfico unificado por categoria**: alternância entre visão **Mensal** e **Anual**, com clique na categoria para filtrar a lista.
- **Próximas cobranças (30 dias)**: linha do tempo com datas e total previsto no período.
- **Categorias personalizáveis**: crie, renomeie, altere cores e exclua categorias com atualização automática das assinaturas.
- **Simulador de cancelamento**: marque assinaturas para simular quanto economizaria por mês e por ano.
- **Multi-moeda (BRL, USD, EUR)**: edição manual offline e atualização opcional da cotação online.
- **Lembretes e Backup**: exportação de lembretes `.ics` para calendário, backup completo em `.json` e planilha `.csv`.
- **Tema claro/escuro** e suporte a instalação como **PWA** com cache offline via Service Worker.

## Como executar localmente

Como o projeto é puramente estático (HTML, CSS e JavaScript sem dependências), basta servir a pasta com qualquer servidor HTTP local:

```bash
python -m http.server 8765
```

Depois acesse `http://localhost:8765/index.html`.
