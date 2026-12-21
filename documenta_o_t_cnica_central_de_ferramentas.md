# Documentação Técnica — Central de Ferramentas

Este conjunto de aplicações web foi desenvolvido para rodar **100% localmente no navegador**, sem necessidade de servidor backend ou envio de dados para a internet. Todos os arquivos compartilham o mesmo tema escuro (`#060b14` com destaques em azul `#257cff` e ciano `#38bdf8`), largura máxima de `1040px`, tipografia baseada em `Segoe UI / Inter / Arial` e layout responsivo.

---

## 1. Estrutura de Arquivos e Navegação

Para que todos os atalhos e botões de retorno funcionem corretamente, os três arquivos precisam estar salvos na mesma pasta com os nomes exatos:

| Arquivo | Função | Principais Links |
| :--- | :--- | :--- |
| **`INDEX.html`** | Página inicial (hub de acesso) com os cartões das ferramentas. | `./CONFERIR%20ENCOMENDAS.HTML` e `./PDF%20REMOVE%20CUT.html` |
| **`CONFERIR ENCOMENDAS.HTML`** | Comparador de protocolos entre planilhas Sentinel e Admin. | Voltar: `./INDEX.html` · Trocar: `./PDF%20REMOVE%20CUT.html` |
| **`PDF REMOVE CUT.html`** | Divisor e removedor de páginas de arquivos PDF. | Voltar: `./INDEX.html` · Trocar: `./CONFERIR%20ENCOMENDAS.HTML` |

---

## 2. Central de Ferramentas (`INDEX.html`)

Funciona como o painel de entrada do sistema.

* **Layout:** Grade responsiva de duas colunas (`tools-grid`) que se transforma em coluna única em telas menores que `700px`.
* **Cartões de acesso:** Cada cartão possui ícone SVG inline, etiqueta de formato (`Excel / CSV` ou `PDF Local`), descrição curta e indicação visual de ação (`Abrir ferramenta →`).
* **Acessibilidade:** Inclui `aria-labelledby`, `aria-hidden` nos ícones decorativos e contorno visível de foco (`:focus-visible`) para navegação por teclado.

---

## 3. Comparador de Protocolos (`CONFERIR ENCOMENDAS.HTML`)

Ferramenta voltada à conferência de divergências entre duas planilhas (**Sentinel** e **Admin**), utilizando a biblioteca **SheetJS (`xlsx@0.18.5`)** carregada via CDN.

* **Formatos aceitos:** `.xlsx`, `.xls` e `.csv`.
* **Leitura de CSV:** Detecta automaticamente o delimitador (`;` ou `,`) e trata codificação UTF-8 com *fallback* para `windows-1252` caso encontre caracteres inválidos (`\ufffd`).
* **Detecção automática de coluna:** Normaliza cabeçalhos (remove acentos, corrige `"Destinata?rio"` para `"Destinatário"` e converte para minúsculas) para localizar a coluna `Protocolo`. Também permite troca manual via `<select>`.
* **Opções de comparação:**
  * *Ignorar zeros à esquerda* (ex.: `01186930` = `1186930`) — ativada por padrão.
  * *Ignorar maiúsculas/minúsculas e espaços extras* — ativada por padrão.
  * *Ignorar pontos, traços e barras* — desativada por padrão.
* **Exibição dos resultados:** Mostra 3 indicadores (só na Sentinel, só na Admin e presentes nas duas) e duas listas com prévia de colunas relevantes (`Destinatário`, `Unidade`, `Rastreio`, `Situação`, `Entrada em`).
* **Filtro em tempo real:** Cada lista possui um campo de busca (`filterSentinel` e `filterAdmin`) para filtrar por protocolo ou detalhe sem refazer a comparação.
* **Exportação para Excel (`.xlsx`):**
  * *Divergências Sentinel:* gera `divergencias-planilha-sentinel.xlsx` (aba `Divergencias_Sentinel`).
  * *Divergências Admin:* gera `divergencias-planilha-admin.xlsx` (aba `Divergencias_Admin`).
  * *Relatório completo:* gera `comparacao-sentinel-vs-admin.xlsx` com as abas `Divergencias_Sentinel`, `Divergencias_Admin` e `Em_Ambas`.
  * Remove colunas completamente vazias, ajusta a largura automática das colunas (entre `12` e `45` caracteres) e ativa o filtro automático (`!autofilter`) no cabeçalho.

---

## 4. Divisor e Editor de PDF (`PDF REMOVE CUT.html`)

Ferramenta para manipulação de páginas de arquivos PDF usando a biblioteca **`pdf-lib@1.17.1`** carregada via CDN.

* **Carregamento do arquivo:** Lê o PDF em memória (`arrayBuffer`), exibe o nome, a quantidade total de páginas e o tamanho formatado (`B`, `KB` ou `MB`). Caso o arquivo esteja corrompido ou protegido por senha, bloqueia os botões e exibe mensagem de erro.
* **Modo 1 — Remover páginas:**
  * Aceita páginas avulsas e intervalos separados por vírgula (ex.: `9` ou `2, 4, 7-9`).
  * Valida limites (`1` até o total de páginas) e impede a remoção de todas as páginas do documento.
  * Permite definir o nome do arquivo de saída (padrão: `nome-original-sem-paginas.pdf`).
* **Modo 2 — Dividir por intervalo:**
  * Permite adicionar ou remover múltiplos cortes dinamicamente (`+ Adicionar outro corte`), colocando o foco automaticamente no campo de página inicial do novo bloco.
  * Valida se os números são inteiros, se o intervalo é válido (`início <= fim <= total`) e se não existem nomes de arquivos repetidos.
  * Gera e baixa cada PDF sequencialmente com um intervalo de `250 ms` entre downloads.
* **Segurança de nomes:** A função `safeName()` remove caracteres inválidos para sistema de arquivos (`\/:*?"<>|`) e evita duplicação da extensão `.pdf`.

---

## 5. Requisitos e Observações de Uso

* **Navegador:** Qualquer navegador moderno com suporte a ES6+, `Blob`, `TextDecoder` e `File.arrayBuffer()`.
* **Conexão com a internet:** Embora os arquivos enviados nunca saiam do computador do usuário, é necessária conexão apenas para carregar os scripts CDN (`xlsx` e `pdf-lib`).
* **Privacidade:** Nenhum dado de planilha ou PDF é transmitido para servidores externos.