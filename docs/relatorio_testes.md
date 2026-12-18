# Relatório técnico de testes — EV FieldLab Brasil v7

**Data:** 16/12/2026  
**Arquivo principal:** `EV_FieldLab_Brasil_Maxwell_v7_graficos_separados.html`  
**Testes:** `EV_FieldLab_v7_testes_exposicao.js`  
**SHA-256 do HTML:** `627379547c429214ae42237c1c94c2fbe460b52a9adb8fa5110506f952631d55`

## 1. Objetivo

Separar a representação temporal de campos magnéticos de baixa frequência e campos elétricos de radiofrequência, impedir a soma de grandezas incompatíveis e remover fatores arbitrários de perfil demográfico.

## 2. Modificações realizadas

1. Substituído o gráfico único misto por dois gráficos independentes:
   - **Campo magnético:** seis séries magnéticas, unidade de exposição matemática `µT·h`.
   - **Campo elétrico RF:** Wi‑Fi e Bluetooth, unidade `V/m·h`.
2. Cada gráfico calcula sua própria escala vertical; não existe soma nem escala comum entre µT e V/m.
3. Mantidos os períodos Dia (1), Semana (7), Mês (30,4375) e Ano (365,25).
4. Removidos os fatores automáticos 0,95/0,98/1,00 para criança/adolescente/adulto. O perfil permanece como identificação do cenário, sem alterar artificialmente o campo.
5. Horas de exposição limitadas ao intervalo operacional de 0 a 24 h/dia.
6. Avisos explicam que campo × horas é apenas um indicador matemático, não dose biológica, diagnóstico ou risco individual.
7. Mantidos os controles, catálogo, comparador, mapa, painel de fontes e layout responsivo; a seção de exposição agora contém dois gráficos verticais.

## 3. Testes automatizados

**Resultado:** APROVADO: sintaxe; 19 testes funcionais/estruturais; 41 veículos disponíveis; unidades magnética e RF separadas; períodos dia/semana/mês/ano; perfil sem fator arbitrário; IDs únicos.

| Grupo | Verificação | Resultado |
|---|---|---|
| Sintaxe | Compilação do script JavaScript integral | Aprovado |
| Separação de grandezas | Seis fontes magnéticas e duas fontes RF | Aprovado |
| Unidades | µT·h separado de V/m·h | Aprovado |
| Períodos | Dia, semana, mês e ano | Aprovado |
| Cálculo | Campo × horas × dias por fonte | Aprovado |
| Limite inferior | Zero hora resulta em zero acumulado | Aprovado |
| Renderização | Função gráfica magnética recebe apenas séries magnéticas | Aprovado |
| Renderização | Função gráfica RF recebe apenas séries RF | Aprovado |
| Perfil | Nenhum fator arbitrário por idade/gestação | Aprovado |
| Catálogo | 41 veículos disponíveis no arquivo | Aprovado |
| Integridade | IDs HTML sem duplicidade | Aprovado |
| Integridade | Duas telas/canvases presentes e rótulos de unidade | Aprovado |

## 4. Interpretação técnica e limites

A unidade µT·h ou V/m·h representa a multiplicação do valor de campo modelado pelo tempo. Não constitui dose biológica padronizada nem critério de conformidade ou risco à saúde. A avaliação normativa de exposição exige grandezas, ponderações em frequência, métodos e limites apropriados à faixa de frequência e ao cenário, além de dados ou medições adequados.

Os valores continuam sendo estimativas do modelo simplificado do aplicativo. A separação dos gráficos corrige a mistura de unidades na visualização; não transforma os valores calculados em medições reais. Os perfis demográficos não aplicam fatores de susceptibilidade.

## 5. Integridade e preservação

- Nenhuma biblioteca externa foi adicionada.
- Nenhum módulo funcional foi removido.
- Os IDs existentes foram preservados; foram substituídos o canvas antigo por dois canvases com IDs próprios.
- O CSS responsivo foi estendido para os dois novos gráficos.
- O HTML passou pela validação sintática JavaScript e pelos testes automatizados descritos.

## 6. Limitações da garantia

Os testes executados são automatizados, matemáticos e estruturais em Node.js com contexto simulado de canvas. Não foi executado teste visual em navegador Android real, teste de acessibilidade com leitor de tela nem validação eletromagnética por instrumentos. Portanto, o resultado comprova os critérios de software testados, não garante ausência absoluta de defeitos nem a exatidão física do modelo.

## 7. Roteiro de validação manual recomendado

1. Abrir o HTML em Chrome/Android.
2. Selecionar veículos diferentes e confirmar atualização dos dois gráficos.
3. Alterar horas entre 0, 8 e 24; confirmar proporcionalidade linear.
4. Confirmar que o gráfico magnético apresenta apenas seis séries e unidade µT·h.
5. Confirmar que o gráfico RF apresenta apenas Wi‑Fi/Bluetooth e unidade V/m·h.
6. Alterar o perfil; confirmar que a identificação muda, mas as curvas não recebem multiplicadores arbitrários.
7. Girar a tela e redimensionar; confirmar que os dois gráficos permanecem legíveis.

**Conclusão:** os testes automatizados e as verificações estruturais foram aprovados. A validação visual em dispositivo real e a validação física permanecem etapas distintas e pendentes.
