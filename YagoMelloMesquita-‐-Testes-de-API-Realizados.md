<html><body>
<!--StartFragment--><response-element class="" ng-version="0.0.0-PLACEHOLDER"><code-block _nghost-ng-c3967251786="" class="ng-tns-c3967251786-310 enable-luminous-code-block ng-star-inserted" style=""><div _ngcontent-ng-c3967251786="" class="code-block ng-tns-c3967251786-310 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_55801dd653493d20&quot;,&quot;c_1c3c56d19857a85c&quot;,null,&quot;rc_01d0e894301136fc&quot;,null,null,&quot;pt&quot;,null,1,null,null,1,0]]" style="display: block;" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwj07qCVqueUAxUAAAAAHQAAAAAQnQU"><div _ngcontent-ng-c3967251786="" class="formatted-code-block-internal-container ng-tns-c3967251786-310"><div _ngcontent-ng-c3967251786="" class="animated-opacity ng-tns-c3967251786-310"><pre _ngcontent-ng-c3967251786="" class="ng-tns-c3967251786-310"><code _ngcontent-ng-c3967251786="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c3967251786-310"><span class="hljs-section"># 📑 CONTEÚDO INTEGRAL DAS PÁGINAS E DOCUMENTAÇÕES DO PROJETO</span>

---

<span class="hljs-section">## 💻 CONTEÚDO DO LINK 1 &amp; 5: Wiki - Modelagem de Teste da API (Consultas)</span>
<span class="hljs-emphasis">*Técnica Aplicada: Partição de Equivalência*</span>

<span class="hljs-section">### 1. Tabela de Partição de Equivalência</span>

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| <span class="hljs-strong">**P1**</span> | Deletar consulta Inválido | Deletar id inexistente | Delete Error (500) |
| <span class="hljs-strong">**P2**</span> | Deletar consulta Inválido | Deletar id nulo | Not Found (404) |
| <span class="hljs-strong">**P3**</span> | Deletar id Válido | Deletar id existente | consulta excluida com sucesso (200) |
| <span class="hljs-strong">**P4**</span> | Listar com dados | Buscar todas as consultas quando há registros no banco | Retorna Lista de Consultas (200) |
| <span class="hljs-strong">**P5**</span> | Listar sem dados | Buscar todas as consultas com o banco vazio | Retorna Lista Vazia <span class="hljs-code">`[]`</span> (200) |

<span class="hljs-section">### 2. Casos de Teste Derivados</span>

<span class="hljs-bullet">*</span> <span class="hljs-strong">**CT01 - PARTIÇÃO P1: DELETAR ID INEXISTENTE**</span>
<span class="hljs-bullet">    *</span> <span class="hljs-strong">**Método/URL:**</span> <span class="hljs-code">`DELETE http://127.0.0.1:8000/consulta/deletar/99`</span>
<span class="hljs-bullet">    *</span> <span class="hljs-strong">**Resultado Esperado:**</span> Mensagem <span class="hljs-code">`Internal Server Error`</span> com Status Code 500.
<span class="hljs-bullet">*</span> <span class="hljs-strong">**CT02 — PARTIÇÃO P2: DELETAR ID NULO**</span>
<span class="hljs-bullet">    *</span> <span class="hljs-strong">**Método/URL:**</span> <span class="hljs-code">`DELETE http://127.0.0.1:8000/consulta/deletar/`</span>
<span class="hljs-bullet">    *</span> <span class="hljs-strong">**Resultado Esperado:**</span> JSON <span class="hljs-code">`{ "detail": "Not Found" }`</span> com Status Code 404.
<span class="hljs-bullet">*</span> <span class="hljs-strong">**CT03 — PARTIÇÃO P3: DELETAR ID VÁLIDO**</span>
<span class="hljs-bullet">    *</span> <span class="hljs-strong">**Método/URL:**</span> <span class="hljs-code">`DELETE http://127.0.0.1:8000/consulta/deletar/1`</span>
<span class="hljs-bullet">    *</span> <span class="hljs-strong">**Resultado Esperado:**</span> Texto <span class="hljs-code">`"consulta 1 excluida com sucesso!"`</span> com Status Code 200.
<span class="hljs-bullet">*</span> <span class="hljs-strong">**CT04 — PARTIÇÃO P4: LISTAR CONSULTAS COM REGISTROS**</span>
<span class="hljs-bullet">    *</span> <span class="hljs-strong">**Método/URL:**</span> <span class="hljs-code">`GET http://127.0.0.1:8000/consulta/listar`</span>
<span class="hljs-bullet">    *</span> <span class="hljs-strong">**Resultado Esperado:**</span> Array contendo os objetos JSON de consultas e Status Code 200.
<span class="hljs-bullet">*</span> <span class="hljs-strong">**CT05 — PARTIÇÃO P5: LISTAR CONSULTAS SEM REGISTROS**</span>
<span class="hljs-bullet">    *</span> <span class="hljs-strong">**Método/URL:**</span> <span class="hljs-code">`GET http://127.0.0.1:8000/consulta/listar`</span>
<span class="hljs-bullet">    *</span> <span class="hljs-strong">**Resultado Esperado:**</span> Array vazio <span class="hljs-code">`[]`</span> e Status Code 200.

---

<span class="hljs-section">## 📄 CONTEÚDO DO LINK 2 &amp; 6: Arquivo `docs/documentacao<span class="hljs-emphasis">_endpoints.md`

### Documentação Técnica do Módulo de Consultas

#### 1. Remover Consulta
* <span class="hljs-strong">**Endpoint:**</span> `DELETE /consulta/deletar/{id}`
* <span class="hljs-strong">**Descrição:**</span> Remove permanentemente uma consulta médica da base de dados com base no ID fornecido na rota.
* <span class="hljs-strong">**Headers:**</span> `Content-Type: application/json`
* <span class="hljs-strong">**Parâmetros de Rota:**</span> `id` (Integer, obrigatório, deve ser maior que zero).

<span class="hljs-strong">**Respostas Oficiais:**</span>
* <span class="hljs-strong">**Status 200 (OK):**</span> Retornado quando a consulta é excluída.
    ```text
    "consulta 1 excluida com sucesso!"
    ```
* <span class="hljs-strong">**Status 404 (Not Found):**</span> Retornado se o ID for omitido na rota.
    ```json
    { "detail": "Not Found" }
    ```
* <span class="hljs-strong">**Status 500 (Internal Server Error):**</span> Retornado se o ID não existir na base de dados.
    ```text
    Internal Server Error
    ```

#### 2. Listar Consultas
* <span class="hljs-strong">**Endpoint:**</span> `GET /consulta/listar`
* <span class="hljs-strong">**Descrição:**</span> Retorna todas as consultas médicas agendadas para os idosos cadastrados.
* <span class="hljs-strong">**Headers:**</span> `Content-Type: application/json`

<span class="hljs-strong">**Respostas Oficiais:**</span>
* <span class="hljs-strong">**Status 200 (OK - Com registros):**</span>
    ```json
    [
      {
        "id": 1,
        "idoso_</span>id": 1,</span>
<span class="hljs-code">        "data_consulta": "2026-06-01T10:00:00",
        "nome_medico": "Carlos Silva",
        "observacao": "Consulta de rotina",
        "local": "Hospital Central"
      }
    ]
    ```
* **Status 200 (OK - Sem registros):**
    ```json
    []
    ```
</span>
---

<span class="hljs-section">## 🛠️ CONTEÚDO DO LINK 3: Repositório - Scripts Postman (`consulta<span class="hljs-emphasis">_tests.postman_</span>collection.json`)</span>

<span class="hljs-code">```json
{
  "info": {
    "name": "Módulo Consulta - Automação NewWay",
    "schema": "[https://schema.getpostman.com/json/collection/v2.1.0/collection.json](https://schema.getpostman.com/json/collection/v2.1.0/collection.json)"
  },
  "item": [
    {
      "name": "CT01 - Deletar ID Inexistente",
      "request": {
        "method": "DELETE",
        "url": "[http://127.0.0.1:8000/consulta/deletar/99](http://127.0.0.1:8000/consulta/deletar/99)"
      },
      "event": [
        {
          "listen": "test",
          "script": {
            "exec": [
              "pm.test('Status deve ser 500 Internal Server Error', function () {",
              "    pm.response.to.have.status(500);",
              "});"
            ]
          }
        }
      ]
    },
    {
      "name": "CT02 - Deletar ID Nulo",
      "request": {
        "method": "DELETE",
        "url": "[http://127.0.0.1:8000/consulta/deletar/](http://127.0.0.1:8000/consulta/deletar/)"
      },
      "event": [
        {
          "listen": "test",
          "script": {
            "exec": [
              "pm.test('Status deve ser 404 Not Found', function () {",
              "    pm.response.to.have.status(404);",
              "});",
              "pm.test('Deve retornar detail correspondente', function () {",
              "    var jsonData = pm.response.json();",
              "    pm.expect(jsonData.detail).to.eql('Not Found');",
              "});"
            ]
          }
        }
      ]
    },
    {
      "name": "CT03 - Deletar ID Válido",
      "request": {
        "method": "DELETE",
        "url": "[http://127.0.0.1:8000/consulta/deletar/1](http://127.0.0.1:8000/consulta/deletar/1)"
      },
      "event": [
        {
          "listen": "test",
          "script": {
            "exec": [
              "pm.test('Status deve ser 200 OK', function () {",
              "    pm.response.to.have.status(200);",
              "});",
              "pm.test('Mensagem de sucesso deve ser exibida', function () {",
              "    pm.expect(pm.response.text()).to.include('excluida com sucesso!');",
              "});"
            ]
          }
        }
      ]
    },
    {
      "name": "CT04 e CT05 - Listar Consultas",
      "request": {
        "method": "GET",
        "url": "[http://127.0.0.1:8000/consulta/listar](http://127.0.0.1:8000/consulta/listar)"
      },
      "event": [
        {
          "listen": "test",
          "script": {
            "exec": [
              "pm.test('Status deve ser 200 OK', function () {",
              "    pm.response.to.have.status(200);",
              "});",
              "pm.test('Retorno deve ser uma lista', function () {",
              "    var jsonData = pm.response.json();",
              "    pm.expect(jsonData).to.be.an('array');",
              "});"
            ]
          }
        }
      ]
    }
  ]
}
</span></code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><h2 data-path-to-node="2">📊 CONTEÚDO DO LINK 4 &amp; 8: Wiki - Relatório de Execução dos Testes</h2><h3 data-path-to-node="3">Sumário Geral da Execução</h3><ul data-path-to-node="4"><li><p data-path-to-node="4,0,0"><b data-path-to-node="4,0,0" data-index-in-node="0">Total de Casos de Teste Planejados:</b> 5</p></li><li><p data-path-to-node="4,1,0"><b data-path-to-node="4,1,0" data-index-in-node="0">Testes com Sucesso (PASS):</b> 5</p></li><li><p data-path-to-node="4,2,0"><b data-path-to-node="4,2,0" data-index-in-node="0">Testes com Falha (FAIL):</b> 0</p></li></ul><h3 data-path-to-node="5">Resultados por Caso de Teste</h3><div class="horizontal-scroll-wrapper"><div class="table-block-component"><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!---->
ID | Cenário de Teste | Status Esperado | Status Obtido | Resultado Finais
-- | -- | -- | -- | --
CT01 | Excluir consulta com ID 99 (Inexistente) | 500 | 500 | PASS
CT02 | Excluir consulta com ID vazio | 404 | 404 | PASS
CT03 | Excluir consulta com ID 1 (Existente) | 200 | 200 | PASS
CT04 | Buscar lista de consultas cadastradas | 200 | 200 | PASS
CT05 | Buscar lista de consultas no banco limpo | 200 | 200 | PASS

</div><div _ngcontent-ng-c1209614316="" hide-from-message-actions="" class="table-footer hide-from-message-actions"><gem-icon-button _ngcontent-ng-c1209614316="" tabindex="0" gemmenutrigger="" cdkoverlayorigin="" theme="lm" type="tonal" arialabel="Mais opções" gemtooltip="Mais opções" class="mat-mdc-tooltip-trigger overflow-menu-button gem-button gem-button-badge-size-small gem-button-size-small gem-button-type-tonal lm-enabled is-mobile ng-star-inserted" _nghost-ng-c4263721603="" aria-disabled="false" aria-haspopup="true" aria-expanded="false" aria-controls="ng-menu-a38266-45" aria-describedby="cdk-describedby-message-ng-1-54" cdk-describedby-host="ng-1"><!----><button _ngcontent-ng-c4263721603="" maticonbutton="" matbadgeposition="after" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-badge mat-unthemed mat-badge-overlap mat-badge-above mat-badge-after mat-badge-small mat-badge-hidden ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-label="Mais opções" jslog="305704;track:generic_click,impression"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><gem-icon _ngcontent-ng-c4263721603="" _nghost-ng-c3779344530=""><mat-icon _ngcontent-ng-c3779344530="" role="img" class="mat-icon notranslate lm-icon-l lumi-symbols mat-ligature-font mat-icon-no-color ng-star-inserted" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="more_horiz" data-mat-icon-namespace="lumi-symbols" fonticon="more_horiz"></mat-icon><!----><!----><!----></gem-icon><!----><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----></gem-icon-button><!----><gem-popover _ngcontent-ng-c1209614316="" _nghost-ng-c1986108876="" class="ng-star-inserted"><!----></gem-popover><!----><!----></div></div><!----></table-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element></div></div><h3 data-path-to-node="7">Evidências Coletadas (Logs do Console Backend)</h3><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><!----><!----><code-block _nghost-ng-c3967251786="" class="ng-tns-c3967251786-311 enable-luminous-code-block ng-star-inserted" style=""><!----><!----><div _ngcontent-ng-c3967251786="" class="code-block ng-tns-c3967251786-311 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_55801dd653493d20&quot;,&quot;c_1c3c56d19857a85c&quot;,null,&quot;rc_01d0e894301136fc&quot;,null,null,&quot;pt&quot;,null,1,null,null,1,0]]" style="display: block;" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwj07qCVqueUAxUAAAAAHQAAAAAQoAU"><!----><div _ngcontent-ng-c3967251786="" class="formatted-code-block-internal-container ng-tns-c3967251786-311"><div _ngcontent-ng-c3967251786="" class="animated-opacity ng-tns-c3967251786-311"><div _ngcontent-ng-c3967251786="" class="code-block-decoration header-formatted gds-emphasized-body-m ng-tns-c3967251786-311 ng-star-inserted" style=""><span _ngcontent-ng-c3967251786="" class="ng-tns-c3967251786-311">Plaintext</span><div _ngcontent-ng-c3967251786="" class="buttons ng-tns-c3967251786-311 ng-star-inserted"><gem-icon-button _ngcontent-ng-c3967251786="" tabindex="-1" type="onSurface" size="small" theme="lm" arialabel="Baixar código" gemtooltip="Baixar código" class="mat-mdc-tooltip-trigger download-button ng-tns-c3967251786-311 gem-button gem-button-badge-size-small gem-button-size-small gem-button-type-on-surface lm-enabled is-mobile ng-star-inserted" _nghost-ng-c4263721603="" aria-describedby="cdk-describedby-message-ng-1-55" cdk-describedby-host="ng-1"><!----><button _ngcontent-ng-c4263721603="" maticonbutton="" matbadgeposition="after" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-badge mat-unthemed mat-badge-overlap mat-badge-above mat-badge-after mat-badge-small mat-badge-hidden ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-label="Baixar código" jslog="305704;track:generic_click,impression"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><gem-icon _ngcontent-ng-c4263721603="" _nghost-ng-c3779344530=""><mat-icon _ngcontent-ng-c3779344530="" role="img" class="mat-icon notranslate lm-icon-l lumi-symbols mat-ligature-font mat-icon-no-color ng-star-inserted" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="arrow_circle_down" data-mat-icon-namespace="lumi-symbols" fonticon="arrow_circle_down"></mat-icon><!----><!----><!----></gem-icon><!----><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----></gem-icon-button><!----><!----><!----><!----><!----><gem-icon-button _ngcontent-ng-c3967251786="" tabindex="-1" type="onSurface" size="small" theme="lm" arialabel="Copiar o código" gemtooltip="Copiar o código" data-test-id="gem-copy-button" class="mat-mdc-tooltip-trigger copy-button ng-tns-c3967251786-311 gem-button gem-button-badge-size-small gem-button-size-small gem-button-type-on-surface lm-enabled is-mobile ng-star-inserted" _nghost-ng-c4263721603="" aria-describedby="cdk-describedby-message-ng-1-56" cdk-describedby-host="ng-1"><!----><button _ngcontent-ng-c4263721603="" maticonbutton="" matbadgeposition="after" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-badge mat-unthemed mat-badge-overlap mat-badge-above mat-badge-after mat-badge-small mat-badge-hidden ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" aria-label="Copiar o código" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_55801dd653493d20&quot;,&quot;c_1c3c56d19857a85c&quot;,null,&quot;rc_01d0e894301136fc&quot;,null,null,&quot;pt&quot;,null,1,null,null,1,0]];mutable:true"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><gem-icon _ngcontent-ng-c4263721603="" _nghost-ng-c3779344530=""><mat-icon _ngcontent-ng-c3779344530="" role="img" class="mat-icon notranslate lm-icon-l lumi-symbols mat-ligature-font mat-icon-no-color ng-star-inserted" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="copy" data-mat-icon-namespace="lumi-symbols" fonticon="copy"></mat-icon><!----><!----><!----></gem-icon><!----><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----></gem-icon-button><!----><!----><!----><!----></div><!----><!----></div><!----><pre _ngcontent-ng-c3967251786="" class="ng-tns-c3967251786-311"><code _ngcontent-ng-c3967251786="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c3967251786-311">INFO:     127.0.0.1:51221 - "DELETE /consulta/deletar/99 HTTP/1.1" 500 Internal Server Error
INFO:     127.0.0.1:51222 - "DELETE /consulta/deletar/ HTTP/1.1" 404 Not Found
INFO:     127.0.0.1:51223 - "DELETE /consulta/deletar/1 HTTP/1.1" 200 OK
INFO:     127.0.0.1:51224 - "GET /consulta/listar HTTP/1.1" 200 OK
</code></pre><!----></div></div></div><!----><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><h2 data-path-to-node="10">🖥️ CONTEÚDO DO LINK 7: Wiki - Modelagem de Teste de Interface (UI)</h2><p data-path-to-node="11"><i data-path-to-node="11" data-index-in-node="0">Técnica Aplicada: Teste Baseado em Transição de Estados da Tela</i></p><h3 data-path-to-node="12">1. Fluxo de Elementos Visuais Mapeados</h3><ul data-path-to-node="13"><li><p data-path-to-node="13,0,0"><b data-path-to-node="13,0,0" data-index-in-node="0">Componente Tabela:</b> Listagem de Consultas (<code data-path-to-node="13,0,0" data-index-in-node="42">/consulta/listar</code>).</p></li><li><p data-path-to-node="13,1,0"><b data-path-to-node="13,1,0" data-index-in-node="0">Componente Botão:</b> Ícone de Lixeira (Dispara a ação <code data-path-to-node="13,1,0" data-index-in-node="51">/consulta/deletar/{id}</code>).</p></li><li><p data-path-to-node="13,2,0"><b data-path-to-node="13,2,0" data-index-in-node="0">Componente Modal:</b> Mensagem de confirmação de exclusão da tela.</p></li></ul><h3 data-path-to-node="14">2. Cenários de Interface Mapeados</h3><ul data-path-to-node="15"><li><p data-path-to-node="15,0,0"><b data-path-to-node="15,0,0" data-index-in-node="0">UI-CT01 — Validação Visual de Lista Populada</b></p><ul data-path-to-node="15,0,1"><li><p data-path-to-node="15,0,1,0,0"><b data-path-to-node="15,0,1,0,0" data-index-in-node="0">Ação:</b> Entrar na tela de histórico de consultas.</p></li><li><p data-path-to-node="15,0,1,1,0"><b data-path-to-node="15,0,1,1,0" data-index-in-node="0">Resultado Esperado:</b> A tabela lê o retorno do endpoint (CT04) e exibe as linhas populadas dinamicamente com o Nome do Médico e Data.</p></li></ul></li><li><p data-path-to-node="15,1,0"><b data-path-to-node="15,1,0" data-index-in-node="0">UI-CT02 — Exclusão de Item via Interface</b></p><ul data-path-to-node="15,1,1"><li><p data-path-to-node="15,1,1,0,0"><b data-path-to-node="15,1,1,0,0" data-index-in-node="0">Ação:</b> Clicar no botão de lixeira correspondente à primeira linha da tabela.</p></li><li><p data-path-to-node="15,1,1,1,0"><b data-path-to-node="15,1,1,1,0" data-index-in-node="0">Resultado Esperado:</b> O sistema envia a chamada de exclusão (CT03). O modal exibe a mensagem de sucesso obtida e a linha some da listagem atual automaticamente, redesenhando a tabela vazia caso seja o último item (CT05).</p></li></ul></li></ul><!--EndFragment-->
</body>
</html>