# Ranking de Armas 2026

Página estática pronta para Vercel. Ao abrir, mostra o anual em destaque:
tabela colorida com bordas arredondadas (1º a 3º verde, 4º e 5º amarelo,
6º para baixo vermelho, CIPMOTO com marcação), depois barras e pizza, depois
meta/projeção, pendências documentais e conferência. O seletor de ano, mês,
acumulado, trimestre e semestre muda tabela, gráficos, meta e projeção juntos.

## Fonte dos dados

A página lê ao vivo a aba **Mensal e Metas** da planilha Google Sheets
`1l5GlJZI2JKAlcfDLvN1fQDqIXgLB3f_8tNjhmKdrDbI`, compartilhada como leitura
para quem tem o link, pelo endpoint público gviz JSON. Estrutura conferida:
coluna A = OME, B–M = JAN–DEZ, N = ANUAL, O = META ANUAL, P = META MENSAL.
O mapeamento é pelo nome da unidade.

Se a leitura falhar, a página usa os dados DIRESP conferidos em 13/12/2026
embutidos no `index.html` e mostra aviso discreto de fonte de reserva.

Para atualizar os números: edite a aba **Mensal e Metas** da planilha,
mantendo os nomes das unidades e as colunas. Não precisa republicar a página.
Mantenha o compartilhamento da planilha como leitura por link, senão a página
cai para os dados de reserva.

## Publicar na Vercel

Opção pelo GitHub, recomendada:

1. Crie um repositório no GitHub e suba estes arquivos (`index.html`,
   `vercel.json`, `README.md`).
2. Na Vercel, **Add New → Project**, importe o repositório.
3. Framework Preset: **Other**. Sem build command e sem output directory.
4. Deploy. A Vercel gera o link público, por exemplo
   `ranking-armas-2026.vercel.app`.
5. Cada push no repositório republica automaticamente.

Opção pela CLI:

```sh
npm i -g vercel
cd ranking-armas-vercel
vercel --prod
```

O login é feito na tela da Vercel; não compartilhe senha nem token por chat.

## Testar local

```sh
python3 -m http.server 8000
```

Abra `http://localhost:8000`. Conferência esperada no anual: CIPMOTO 336,
meta 276, total geral 1.708, meta total 1.649.
