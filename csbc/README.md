# Complemento CSBC ao acervo

Normas que não constam do acervo principal (`ctresb/leis`) e que o escritório CSBC Advogados usa com frequência.
Cada arquivo foi convertido da fonte indicada no cabeçalho, sem alteração de redação, e traz `fonte`, data de consolidação (`versao_texto`) e data de download (`baixado_em`). A conversão foi conferida palavra por palavra com o texto extraído da fonte.

Os textos têm caráter informativo e não substituem a publicação oficial. Confira sempre a fonte antes de citar, sobretudo quanto a alterações posteriores à data de consolidação.

| Norma | Arquivo | Fonte | Consolidação |
|---|---|---|---|
| Decreto nº 70.235/1972 – Processo Administrativo Fiscal federal | `federal/decretos/1972/dec-70235-1972-03-06.md` | Planalto (texto compilado) | inclui alterações da LC 227/2026 |
| Decreto BA nº 7.629/1999 – RPAF-BA | `estaduais/BA/decretos/1999/decreto-no-7629-de-09-de-julho-de-1999.md` | SEFAZ-BA (PDF consolidado) | até o Decreto nº 24.540/2026 |
| Salvador – Lei nº 7.186/2006 – Código Tributário e de Rendas | `municipais/BA/salvador/leis-ordinarias/2006/lei-7186-2006-12-27.md` | SEFAZ Salvador (PDF consolidado) | até a Lei nº 9.767/2023 |
| Salvador – Lei nº 5.503/1999 – Código de Polícia Administrativa | `municipais/BA/salvador/leis-ordinarias/1999/lei-5503-1999.md` | SEDUR Salvador (texto original do DOM) | **não consolidado**; 43 artigos marcados com ⚠️ por divergirem de versão consolidada |
| Lauro de Freitas – Lei nº 1.572/2015 – Código Tributário e de Rendas | `municipais/BA/lauro-de-freitas/leis-ordinarias/2015/lei-1572-2015-08-26.md` | SEFAZ Lauro de Freitas (compilação LeisMunicipais publicada pela SEFAZ) | inclui a LC nº 1/2025 (PDF de 17/09/2026) |
| Camaçari – Lei nº 1.039/2009 – Código Tributário e de Rendas | `municipais/BA/camacari/leis-ordinarias/2009/lei-1039-2009-12-16.md` | SEFAZ Camaçari (PDF consolidado) | até a Lei nº 1.704/2021 |
| Camaçari – Lei nº 1.878/2023 – altera o Código Tributário (arts. 90, 91, 125 e 278) | `municipais/BA/camacari/leis-ordinarias/2023/lei-1878-2023-12-18.md` | DOM de Camaçari nº 2291, publicado pela SEFAZ | texto original; Anexo Único (logradouros) não transcrito |
| Camaçari – Lei nº 2.014/2025 – altera o Código Tributário | `municipais/BA/camacari/leis-ordinarias/2025/lei-2014-2025-12-29.md` | DOM de Camaçari, publicado pela SEFAZ | texto original |
| Camaçari – LC nº 1.873/2023 – Plano Diretor (PDDU-S) | `municipais/BA/camacari/leis-complementares/2023/lc-1873-2023-12-15.md` | DOM nº 2290, 2º Caderno (link da SEDUR) | texto original; mapas em PDF à parte |
| Camaçari – LC nº 1.874/2023 – Código Urbanístico | `municipais/BA/camacari/leis-complementares/2023/lc-1874-2023-12-15.md` | DOM nº 2290, 3º Caderno (link da SEDUR) | texto original; tabelas giradas sinalizadas com ⚠️ |
| Camaçari – LC nº 1.875/2023 – Código de Obras e Edificações | `municipais/BA/camacari/leis-complementares/2023/lc-1875-2023-12-15.md` | DOM nº 2290, 4º Caderno (link da SEDUR) | texto original |
| Camaçari – LC nº 1.876/2023 – Código de Meio Ambiente | `municipais/BA/camacari/leis-complementares/2023/lc-1876-2023-12-15.md` | DOM nº 2324, 2º Caderno (republicação por incorreção) | texto original; tabelas giradas sinalizadas com ⚠️ |

## Coleções municipais (textos originais, não consolidados)

Além dos códigos acima, a pasta traz as normas que cada portal oficial disponibiliza, uma por arquivo, com o texto **como publicado** (sem alterações posteriores). Antes de citar, verifique se a norma foi alterada ou revogada.

| Município | Pasta | Fonte oficial | Quantidade | Observações |
|---|---|---|---|---|
| Salvador | `municipais/BA/salvador/leis-ordinarias/` e `leis-complementares/` | Lista de leis da SEDUR (sedur.salvador.ba.gov.br/leis) | 145 leis (1979–2026) | Leis urbanísticas, de licenciamento e de posturas. Quando o PDF é página do DOM, foi recortado só o trecho da lei. |
| Bahia (estadual) | `estaduais/BA/leis/2013/` | Mesma lista da SEDUR | Lei 12.929/2013 (segurança contra incêndio e pânico) | — |
| Camaçari | `municipais/BA/camacari/leis-ordinarias/` | SEFAZ Camaçari (tipo-legistacao/leis) | 26 leis tributárias e fiscais (2010–2025) | Inclui REFIS, alterações do CTRM e logradouros. Tabelas de logradouros foram lidas por OCR. |
| Lauro de Freitas | `municipais/BA/lauro-de-freitas/` | Câmara Municipal, página Legislações e Atos (cmlf.ba.gov.br) | 287 normas (2019–2026) | Leis municipais, LCs, LDO, LOA, PPA e leis de estrutura. Inclui a Lei Orgânica (compilação LeisMunicipais publicada pela Câmara) e as Emendas nº 20/2020 e 21/2021. |
| Entre Rios | `municipais/BA/entre-rios/` | DOM de Entre Rios (doem.org.br) | 17 leis (ago/2025–ago/2026) | Os diários anteriores não estão mais on-line. |

Campos extras no cabeçalho dessas coleções:
- `extracao`: indica `OCR` quando o PDF é imagem ou tem fonte corrompida. O texto pode ter erros de leitura (ex.: `§` lido como `8`), por isso confira no PDF antes de citar.
- `identificacao`: diz como a norma foi localizada no PDF. Quando o número não aparece no texto, o arquivo foi escolhido pela ementa ou pelo título do portal.
- `divergencia_listagem` / `divergencia_titulo`: o portal indica um número e o PDF traz outro. O arquivo leva o número impresso no PDF.
- `observacao`: o PDF é edição do Diário Oficial com outras matérias, das quais foi recortado o trecho da norma.

## Marcações
- `~~tachado~~`: trecho riscado na fonte (revogado ou com redação substituída). Aparece no Decreto 70.235 e no Código de Lauro de Freitas.
- `> ⚠️ CSBC:`: aviso inserido pelo escritório (não faz parte da norma), indicando ponto a conferir.
- No RPAF-BA e no Código de Salvador, as redações anteriores aparecem como notas ("Nota:", "Redação original"), como nas fontes.
- Tabelas dos anexos foram convertidas em texto corrido: conferir valores e alíquotas no PDF oficial.

- Textos do Diário Oficial de Camaçari (2 colunas) foram lidos coluna por coluna; a numeração de artigos foi conferida e está contínua em todos os códigos.

## Não incluídos (fonte oficial com problema)
- Salvador, lista da SEDUR:
  - Lei 9.774/2023: o link aponta para o PDF da Lei 9.958/2026.
  - Leis 6.650/2005, 6.103/2002, 6.102/2002 e 3.073/1979: digitalização ilegível.
  - Lei 8.647/2014: o PDF contém um quadro de crédito suplementar, não a lei.
  - As leis federais da lista não foram incluídas, porque já constam do acervo principal.
- Lauro de Freitas, Câmara: Lei 1.983/2021 está sem PDF.
- Lauro de Freitas: Leis 1.945/2021 e 2.040/2022. Os PDFs da Câmara para elas contêm, na verdade, as Leis 1.941/2021 e 2.039/2022.

## Pendentes (sem fonte oficial on-line localizada)
- Lauro de Freitas: PDDU (em vigor desde 2008, em revisão), Código de Obras e Código de Posturas.
- Camaçari: Código de Polícia Administrativa (posturas).
- Jurisprudência do TJBA.
