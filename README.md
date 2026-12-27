# Diagnóstico Tributário 2027

Sistema de diagnóstico rápido, com base na planilha "Planejamento Tributário 2027": compara Lucro Presumido, Lucro Real, Simples Nacional e Simples Híbrido e gera o relatório em PDF com a identidade da Sabores Estratégicos.

**Para usar:** abra `Diagnostico-Tributario-2027.html` com dois cliques, no Chrome ou no Edge. Não precisa instalar nada nem ter internet.

1. Preencha as etapas 1 a 3. A etapa 4 traz as alíquotas para conferência.
2. Veja o resultado em **Diagnóstico**.
3. Clique em **Gerar relatório**, depois em **Salvar em PDF**, e escolha "Salvar como PDF" na janela de impressão.

A ferramenta é usada pela própria empresa. O preenchimento fica guardado só no navegador em uso e reaparece na próxima visita; nada é enviado para fora.

Cada relatório gerado com dados diferentes vira uma nova versão da empresa em **Meus relatórios**. Dali é possível abrir de novo, salvar em PDF ou usar os dados daquela versão para outro teste. O sistema guarda os dados, não o arquivo PDF, e monta o relatório outra vez ao abrir.

## Manutenção

| O quê | Onde |
|---|---|
| Cálculo e tabelas do Simples | `src/calculo.ts`, `src/tabelas.ts` |
| Conclusão, alertas, plano de ação e cenários | `src/parecer.ts` |
| Leitura da planilha (sem botão na tela desde dez/2026) | `src/importar.ts`, `app/leitor-xlsx.ts` |
| Tela, gráficos e relatório | `app/` |

- Requer Node 20 ou mais novo. Rode `npm install` na primeira vez.
- `npm run gerar` gera de novo o arquivo HTML. Rode depois de qualquer mudança.
- `npm test` roda os testes. `test/diagnostico.test.ts` compara o cálculo com a planilha em 64 cenários fictícios. Se as fórmulas da planilha mudarem, gere os cenários com `python3 scripts/cenarios.py PLANILHA.xlsx`.
- O ponto de virada entre Real e Presumido, o teste de cenários e os alertas são acréscimos do sistema; não existem na planilha.
- No Netlify, `netlify.toml` publica só o arquivo HTML, como página inicial. Rode `npm run gerar` antes de enviar mudanças.
- A marca fica em `marca/`; contatos e CNPJ do relatório, em `app/marca.ts`.
- Dados de clientes não entram neste repositório: planilhas, cópias de segurança e PDFs são ignorados pelo Git.
