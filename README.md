# govbr-ds-validator

Servidor MCP (Model Context Protocol) para validar interfaces web contra o gov.br Design System (Padrão Digital de Governo), o e-MAG 3.1 e as WCAG 2.2. Ele oferece a um agente de IA as normas como ferramentas de consulta. Também mede a página renderizada em um navegador próprio, com Playwright e axe-core. Antes que o agente relate um achado, o servidor confere a alegação na página. O pacote não faz chamadas a modelos de linguagem: qualquer cliente MCP pode conduzir a validação.

O servidor é o artefato do Trabalho de Conclusão de Curso "Um Framework de Validação de Interfaces Baseado em Agentes de IA e Protocolo MCP", de Nathalia Feltrin Fernandes (Curso de Sistemas para Internet, UFSM, 2026).

## Versão avaliada no TCC

A avaliação experimental usou a versão 3.7.12, congelada na tag [`congelado-3.7.12`](https://github.com/nathlia/govbr-ds-validator/tree/congelado-3.7.12). A base de normas dessa tag é a mesma do `main`.

O `main` está na versão 3.8.2. As versões 3.8.0 a 3.8.2 mudaram apenas o arquivo Markdown que a ferramenta `save_report` grava. Ferramentas, verificações, instruções e dados ficaram iguais. A ferramenta `save_report` só existe no perfil `full`, que não foi oferecido ao agente nas auditorias.

Dois repositórios públicos completam o estudo:

- [govbr-eval](https://github.com/nathlia/govbr-eval) guarda a bancada de avaliação. Nele ficam as listas de defeitos conhecidos das páginas, a configuração das rodadas e as contagens.
- [govbr-resultados](https://github.com/nathlia/govbr-resultados) é o arquivo de evidências. Reúne as execuções, as coletas, as linhas de base e as análises.

Os resultados da avaliação estão nesses repositórios e no texto do TCC. Este repositório contém só o servidor.

## Como funciona

O servidor propõe ao agente um ciclo de trabalho. A redação de cada passo está nas instruções que o servidor envia na inicialização ([src/prompts/instructions.ts](src/prompts/instructions.ts)) e no prompt `validate_page` ([src/prompts/validatePage.ts](src/prompts/validatePage.ts)). Cada perfil recebe só os passos das ferramentas que oferece. Nos perfis `full` e `evaluation`, o ciclo é este:

1. Medir a página com `scan_page`. A varredura devolve o estado medido, a cobertura e os achados. O agente não repete a varredura no mesmo estado.
2. Tratar como pendência tudo o que nenhuma verificação julgou. Ausência de achado não é conformidade. Cada pendência volta nas varreduras seguintes até ser resolvida.
3. Para cada fato medido, procurar a norma com `get_ds_rules`. As regras devolvidas são candidatas a investigar, não um veredito.
4. Ler a norma pelo identificador antes de citá-la. O agente só cita identificadores devolvidos por uma ferramenta.
5. Submeter cada achado a `verify_finding` antes de afirmá-lo. Uma norma só é citada como violada quando obriga ou proíbe.
6. Antes de encerrar, ler a lista de verificação de cada componente encontrado (`get_component_spec` com `view: "checklist"`). Cada cláusula obrigatória recebe um estado: medida, violada ou não se aplica.
7. Gravar o relatório com `save_report`, no perfil `full`. Nos outros perfis, o agente entrega os achados a quem conduz a avaliação.

A verificação de um achado confere em separado a existência da regra, a aplicabilidade, a coerência dos dados com a página e, quando há um predicado implementado, a própria violação. O veredito é `confirmed`, `rejected` ou `unverifiable`. Um achado `confirmed` foi conferido pelo próprio servidor. Ele não substitui uma referência independente.

Toda resposta tem até 8.000 caracteres. Respostas maiores continuam por um cursor.

## Ferramentas

O perfil é escolhido na inicialização pela variável `GOVBR_VALIDATOR_TOOL_PROFILE`. Sem ela, o servidor usa `full`. Um nome desconhecido encerra o processo com código 2. O TCC chama o perfil `evaluation` de "MCP completo" e o perfil `knowledge-free` de "ferramentas de medição". O perfil `full` é a superfície de desenvolvimento.

| Ferramenta | O que faz | `full` | `evaluation` | `knowledge-free` |
|---|---|---|---|---|
| `get_ds_rules` | Busca regras do Design System e do e-MAG por texto, contexto, filtro ou identificador | sim | sim | — |
| `get_design_tokens` | Consulta os tokens de design e o índice de cores para tokens | sim | sim | — |
| `get_emag_rules` | Consulta as recomendações do e-MAG 3.1 por seção ou identificador | sim | sim | — |
| `get_page_rules` | Consulta as normas de página e a lista de obrigações globais | sim | sim | — |
| `get_component_spec` | Mostra a estrutura de um componente, suas regras e a lista de verificação | sim | sim | — |
| `list_components` | Lista os componentes do pacote `@govbr-ds/core` instalado | sim | — | — |
| `scan_page` | Varre a página em um único carregamento e registra achados e pendências | sim | sim | só axe-core |
| `get_finding_details` | Recupera a evidência dos achados e continua respostas longas | sim | sim | sim |
| `verify_finding` | Confere uma alegação na página e guarda o veredito | sim | sim | reduzida |
| `inspect_computed_styles` | Coleta estilos computados, foco e estrutura sem julgar | sim | — | — |
| `check_token_compliance` | Compara cores, tipografia, raios e espaçamento com os tokens | sim | — | — |
| `check_component_structure` | Compara elementos `br-*` com a especificação do componente | sim | — | — |
| `run_axe_scan` | Executa o axe-core e relaciona as regras ao e-MAG | sim | — | — |
| `save_report` | Grava o relatório em JSON e em Markdown para revisão humana | sim | — | — |

No perfil `knowledge-free`, a varredura usa só o axe-core e as pendências observáveis. A verificação reproduz o estado da página e confere os critérios WCAG 2.2 citados, sem consultar a base de normas. O código tem ainda três perfis auxiliares (`normative`, `deterministic` e `evidence`), que separam consulta, varredura e inspeção.

O prompt `validate_page` descreve o procedimento completo para uma URL. Ele é oferecido nos perfis `full` e `evaluation`.

Os recursos MCP expõem o esquema dos achados (`govbr://schema/finding`), os tokens (`govbr://tokens`), as seções do e-MAG (`govbr://emag/{seção}`), as especificações dos componentes (`govbr://components/{nome}`) e os conflitos encontrados na documentação e nos exemplos do pacote oficial (`govbr://knowledge/conflicts`). O perfil `knowledge-free` não oferece recursos nem prompt.

## Base de normas

A pasta `data/` reúne o conhecimento que o servidor consulta. A versão servida da base é `3.7.0-literal-2026-10-15`, indicada em [data/knowledge/manifest.json](data/knowledge/manifest.json). Ela foi extraída do texto publicado no portal do gov.br Design System em 15 de outubro de 2026, referente à versão 3.7.0 do padrão. As fontes e as datas de coleta estão no [manifesto da versão](data/knowledge/versions/3.7.0-literal-2026-10-15/manifest.json) e em [PROVENIENCIA.md](data/knowledge/versions/3.7.0-literal-2026-10-15/corpus/PROVENIENCIA.md).

A base tem 5.490 registros:

- 3.007 regras normativas. Cada regra tem uma força: obrigação, proibição, recomendação, prática desaconselhada, permissão ou força indefinida.
- 2.449 unidades de especificação, tiradas das linhas das tabelas e das frases de especificação dos componentes.
- 34 exemplos canônicos do pacote oficial. Um exemplo é evidência de implementação. Ele nunca fundamenta uma violação.

O texto coletado cobre as abas de 36 componentes, 17 outras páginas do Design System e a página do e-MAG. As abas de acessibilidade do accordion e do scrim não existiam na fonte.

Os outros arquivos de `data/` vêm de fontes oficiais. O e-MAG 3.1 está em `data/emag.json`, com as 45 recomendações em seis seções. Os critérios de sucesso das WCAG 2.2 estão em `data/wcag-2.2.json`, extraídos do arquivo legível por máquina do W3C. Os tokens (`data/tokens.json`) e as especificações de 36 componentes (`data/component-specs.json`) são gerados a partir do pacote `@govbr-ds/core` 3.7.0 por `npm run build:data`.

A versão anterior da base (`3.7.0`, com 186 regras) continua no repositório. Ela pode ser servida com `GOVBR_KB_VERSION=3.7.0`.

## Instalar e usar

O servidor exige Node.js 18 ou superior. O pacote não está publicado no npm. A pasta `dist/` não é versionada, então a compilação é obrigatória antes do primeiro uso.

```bash
git clone https://github.com/nathlia/govbr-ds-validator.git
cd govbr-ds-validator
npm install
npx playwright install chromium
npm run build
```

O servidor se comunica por stdio. Para registrá-lo no Claude Code:

```bash
claude mcp add govbr-ds-validator -- node <caminho>/govbr-ds-validator/dist/index.js
```

Em clientes configurados por JSON, a entrada equivalente é:

```json
{
  "mcpServers": {
    "govbr-ds-validator": {
      "command": "node",
      "args": ["<caminho>/govbr-ds-validator/dist/index.js"],
      "env": { "GOVBR_VALIDATOR_TOOL_PROFILE": "evaluation" }
    }
  }
}
```

Depois de qualquer mudança em `src/`, rode `npm run build` de novo. O cliente executa o código de `dist/`.

| Variável | Efeito | Padrão |
|---|---|---|
| `GOVBR_VALIDATOR_TOOL_PROFILE` | Perfil de ferramentas (ver a tabela acima) | `full` |
| `GOVBR_VALIDATOR_REPORTS_DIR` | Pasta em que `save_report` grava os relatórios | `reports/` na pasta que contém o clone |
| `GOVBR_VALIDATOR_ALLOWED_ORIGINS` | Origens que o navegador do servidor pode abrir, separadas por vírgula | sem restrição |
| `GOVBR_VALIDATOR_PROXY_SERVER` | Proxy por onde passam todas as requisições do navegador do servidor | sem proxy |
| `GOVBR_VALIDATOR_TOOL_TIMEOUT_MS` | Prazo de cada chamada que abre uma página, em milissegundos | 50000 |
| `GOVBR_VALIDATOR_VIEWPORT` | Janela do navegador, no formato `LARGURAxALTURA` | `1280x720` |
| `GOVBR_KB_VERSION` | Versão da base de normas servida | a indicada no manifesto |

O navegador do servidor abre só endereços `http` e `https`. A variável `GOVBR_VALIDATOR_ALLOW_FILE_URLS=1` libera `file:` para testes locais. Com `GOVBR_VALIDATOR_TELEMETRY_FILE`, cada chamada de ferramenta gera uma linha NDJSON nesse arquivo.

## Desenvolvimento

```bash
npm test            # suíte vitest
npm run typecheck   # tsc sem gerar arquivos
npm run build:data  # regenera tokens e especificações a partir de @govbr-ds/core
npm run dev         # executa o servidor direto de src/ com tsx
```

A suíte fica em `test/`. Os testes de `test/unit/` exercitam funções isoladas. Os de `test/integration/` conectam um cliente MCP ao servidor em memória. Os testes que abrem páginas locais no Chromium precisam do navegador do Playwright instalado. Depois da compilação, `node scripts/smoke-stdio.mjs` sobe `dist/index.js` por stdio e chama uma ferramenta e o prompt.

Estrutura do repositório:

- `src/index.ts` inicia o servidor por stdio. `src/server.ts` registra ferramentas, prompt e recursos conforme o perfil.
- `src/scan/`, `src/checkers/` e `src/evidence/` fazem a varredura, as verificações determinísticas e a coleta no navegador.
- `src/verify/` implementa a verificação de achados. `src/data/` carrega a base de normas e faz a busca.
- `src/tools/`, `src/responses/` e `src/report/` montam as respostas e o relatório. `src/prompts/` tem as instruções e o prompt.
- `data/` guarda a base de normas e os dados gerados do pacote oficial.
- `scripts/` tem os scripts de geração de dados, de auditoria da base e de conferência dos perfis.
- `test/` tem a suíte de testes e suas fixtures.
- `docs/` tem notas de trabalho do desenvolvimento.

## Limitações

As limitações abaixo valem para a versão avaliada (3.7.12) e para o `main`.

- A base não inclui a página do Design System sobre as escalas de espaçamento.
- O servidor não julga se um rótulo descreve a ação ou se um título é adequado ao conteúdo. Essas questões ficam como pendências ou como alegações não verificáveis.
- O servidor não examina o envio de formulários. Para medir mensagens que aparecem só depois do envio, o agente precisa incluir a ação de envio na sequência a reproduzir.
- O localizador de um elemento tem até cinco passos estruturais. Dois elementos podem compartilhar o mesmo localizador. Nesse caso a varredura registra um achado só. A verificação desse achado pode indicar alvo ambíguo.
- A base reproduz o texto publicado na data da coleta, não a tag 3.7.0 do pacote. Regras trazidas da versão anterior da base são excertos, não citações literais.

## Histórico

O histórico de versões e as notas técnicas de cada versão estão em [CHANGELOG.md](CHANGELOG.md).
