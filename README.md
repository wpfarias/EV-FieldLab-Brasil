# EV FieldLab Brasil — v7

Aplicação educacional para simulação e visualização de campos eletromagnéticos associados a veículos elétricos.

[▶️ ABRIR APLICATIVO](https://wpfarias.github.io/EV-FieldLab-Brasil/app/index.html)

Esta distribuição contém a versão v7 com os gráficos de exposição temporal separados por grandeza física:
- Campos magnéticos de baixa frequência: fontes HV, motor, carregador e eletrônica auxiliar.
- Campos elétricos de radiofrequência: Wi‑Fi e Bluetooth.

[📖 Guia de utilização](docs/GUIA_RAPIDO_EV_FIELDLAB.png)

## Estrutura

```text
EV_FieldLab_Brasil_v7_GitHub/
├── app/
│   └── index.html
├── tests/
│   └── testes_exposicao.js
├── docs/
│   ├── relatorio_testes.pdf
│   └── relatorio_testes.md
├── .gitignore
├── LICENSE-NOTICE.md
├── package.json
└── README.md
```

## Executar localmente

A aplicação é um HTML independente. Não requer instalação de dependências para abrir:

1. Baixe ou clone este repositório.
2. Abra `app/index.html` em um navegador moderno.
3. Para uma execução por servidor local, entre na pasta do repositório e execute:

```bash
python -m http.server 8000
```

Depois acesse `http://localhost:8000/app/`.

## Executar os testes automatizados

Requisito: Node.js 18 ou superior.

```bash
npm test
```

Ou diretamente:

```bash
node tests/testes_exposicao.js
```

Os testes cobrem sintaxe JavaScript, separação das séries e unidades, períodos de exposição, cálculo campo × horas × dias, caso de zero horas, renderização isolada dos gráficos, comportamento do perfil, catálogo e integridade estrutural do HTML.

## O que foi corrigido nesta versão

- Dois gráficos separados, sem somar µT com V/m.
- Unidade matemática `µT·h` para o indicador de campo magnético × tempo.
- Unidade matemática `V/m·h` para o indicador de campo elétrico RF × tempo.
- Escalas independentes para cada família de grandeza.
- Períodos: dia, semana, mês (30,4375 dias) e ano (365,25 dias).
- Perfil demográfico sem multiplicadores arbitrários da intensidade calculada.
- Horas de exposição limitadas ao intervalo de 0 a 24 por dia.

## Limitações científicas importantes

Os resultados são estimativas do modelo simplificado, não medições reais do veículo. Os produtos `µT·h` e `V/m·h` são indicadores matemáticos de campo × tempo; não são doses biológicas padronizadas nem, isoladamente, critérios de risco ou conformidade normativa. A avaliação física exige dados específicos do veículo, métodos adequados à faixa de frequência e medições instrumentais quando aplicável.

Os testes automatizados foram executados em Node.js com contexto simulado de canvas. Eles verificam critérios de software e consistência matemática, mas não substituem teste visual em navegador Android nem validação eletromagnética experimental.

## Publicação no GitHub

1. Crie um repositório no GitHub, por exemplo `EV-FieldLab-Brasil`.
2. Extraia o pacote ZIP.
3. Envie o conteúdo da pasta para o repositório, mantendo a estrutura de diretórios.
4. Na página do repositório, confira se `README.md` aparece na página inicial.
5. Na aba **Actions** ou em seu ambiente local, execute `npm test`.

## Licença de software livre

Este projeto é distribuído sob a **GNU General Public License v3.0 (GPL-3.0-only)**. Consulte o arquivo [`LICENSE`](LICENSE) para obter o texto integral.

A GPLv3 permite usar, estudar, modificar e redistribuir o software, inclusive comercialmente. Ao distribuir o programa ou uma versão modificada, devem ser cumpridas as condições da GPL, incluindo disponibilizar o código-fonte correspondente e manter a mesma licença para a obra derivada coberta pela GPL.

- Identificador SPDX: `GPL-3.0-only`
- Texto integral: [`LICENSE`](LICENSE) (também disponível em [`COPYING`](COPYING))
- Referência oficial: https://www.gnu.org/licenses/gpl-3.0.html

**Atenção sobre titularidade:** a aplicação desta licença pressupõe que quem publica possui os direitos autorais ou autorização de todos os titulares do código incluído. Antes de publicar, confirme a titularidade de contribuições de terceiros, imagens, marcas, bibliotecas e materiais incorporados. A GPL do projeto não relicencia automaticamente componentes de terceiros.
