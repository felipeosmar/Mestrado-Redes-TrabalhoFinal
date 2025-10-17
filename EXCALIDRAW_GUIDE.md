# GUIA COMPLETO: EXCALIDRAW

**Memória de referência para criação de diagramas com Excalidraw**

Data de criação: 2025-10-16
Projeto: Infraestrutura SDN em Hardware Barato

---

## 1. INTRODUÇÃO

Excalidraw é uma ferramenta de whiteboard virtual open-source que permite criar diagramas com estilo "hand-drawn" (desenhado à mão). Os diagramas são salvos em formato JSON (`.excalidraw`), permitindo criação e manipulação programática.

### Características principais:
- ✅ Open-source e gratuito
- ✅ Formato aberto JSON
- ✅ Estilo hand-drawn personalizável
- ✅ Exportação para PNG, SVG e clipboard
- ✅ Integração via npm (`@excalidraw/excalidraw`)
- ✅ Suporta criação programática de elementos

---

## 2. ESTRUTURA DO ARQUIVO .EXCALIDRAW

Um arquivo `.excalidraw` é um JSON com a seguinte estrutura:

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [ /* array de elementos */ ],
  "appState": {
    "gridSize": 20,
    "gridStep": 5,
    "gridModeEnabled": false,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```

### Campos principais:
- **type**: Sempre "excalidraw"
- **version**: Versão do formato (atualmente 2)
- **source**: URL de origem (pode ser customizada)
- **elements**: Array contendo todos os elementos do diagrama
- **appState**: Configurações de visualização
- **files**: Arquivos anexados (imagens, etc)

---

## 3. TIPOS DE ELEMENTOS SUPORTADOS

Excalidraw suporta os seguintes tipos de elementos:

| Tipo | Descrição | Uso comum |
|------|-----------|-----------|
| `rectangle` | Retângulo/Quadrado | Caixas, containers, blocos |
| `ellipse` | Elipse/Círculo | Nós, estados, entidades |
| `diamond` | Losango | Decisões, gateways |
| `arrow` | Seta com direção | Conexões, fluxos, relações |
| `line` | Linha simples | Conexões simples |
| `text` | Texto livre | Labels, anotações, títulos |
| `freedraw` | Desenho livre | Anotações manuais |
| `image` | Imagem anexada | Logos, ícones |

---

## 4. PROPRIEDADES COMUNS DE ELEMENTOS

Todos os elementos compartilham estas propriedades base:

### Propriedades de identificação:
```json
{
  "id": "unique-element-id",        // ID único do elemento
  "type": "rectangle",               // Tipo do elemento
  "version": 1,                      // Versão do elemento
  "versionNonce": 123456,            // Nonce de versão
  "index": "a0",                     // Índice de ordenação z-index
  "seed": 123456,                    // Seed para randomização
  "isDeleted": false                 // Flag de deleção
}
```

### Propriedades de posicionamento:
```json
{
  "x": 100,                          // Posição X (pixels)
  "y": 200,                          // Posição Y (pixels)
  "width": 300,                      // Largura (pixels)
  "height": 150,                     // Altura (pixels)
  "angle": 0                         // Rotação (radianos)
}
```

### Propriedades visuais:
```json
{
  "strokeColor": "#1971c2",          // Cor da borda (hex)
  "backgroundColor": "#a5d8ff",      // Cor de fundo (hex)
  "fillStyle": "solid",              // Estilo de preenchimento
  "strokeWidth": 2,                  // Espessura da borda (pixels)
  "strokeStyle": "solid",            // Estilo da borda
  "roughness": 0,                    // Nível de "hand-drawn" (0-2)
  "opacity": 100                     // Opacidade (0-100)
}
```

### Propriedades de agrupamento:
```json
{
  "groupIds": [],                    // IDs de grupos aos quais pertence
  "frameId": null,                   // ID do frame (se aplicável)
  "boundElements": []                // Elementos vinculados
}
```

### Propriedades de interação:
```json
{
  "link": null,                      // URL de link externo
  "locked": false,                   // Se o elemento está travado
  "updated": 1760550940208          // Timestamp de última atualização
}
```

---

## 5. PROPRIEDADES ESPECÍFICAS POR TIPO

### 5.1 RECTANGLE (Retângulo)

```json
{
  "type": "rectangle",
  "x": 100,
  "y": 200,
  "width": 250,
  "height": 80,
  "roundness": {
    "type": 3                        // Tipo de arredondamento de cantos
  }
}
```

**Valores de roundness.type:**
- `1`: Sem arredondamento
- `2`: Arredondamento adaptativo
- `3`: Arredondamento fixo

### 5.2 ELLIPSE (Elipse/Círculo)

```json
{
  "type": "ellipse",
  "x": 300,
  "y": 400,
  "width": 150,
  "height": 150                      // width = height para círculo perfeito
}
```

### 5.3 DIAMOND (Losango)

```json
{
  "type": "diamond",
  "x": 500,
  "y": 300,
  "width": 120,
  "height": 120
}
```

### 5.4 ARROW (Seta)

```json
{
  "type": "arrow",
  "x": 100,
  "y": 100,
  "width": 200,
  "height": 0,
  "points": [
    [0, 0],                          // Ponto inicial
    [200, 0]                         // Ponto final
  ],
  "startArrowhead": null,            // Ponta inicial (null ou "arrow")
  "endArrowhead": "arrow",           // Ponta final (null ou "arrow")
  "startBinding": null,              // Vínculo ao elemento inicial
  "endBinding": null,                // Vínculo ao elemento final
  "lastCommittedPoint": null,
  "roundness": {
    "type": 2                        // Curvatura da seta
  }
}
```

**Tipos de arrowhead:**
- `null`: Sem ponta
- `"arrow"`: Seta padrão
- `"bar"`: Barra
- `"dot"`: Ponto

### 5.5 LINE (Linha)

```json
{
  "type": "line",
  "x": 50,
  "y": 50,
  "width": 300,
  "height": 0,
  "points": [
    [0, 0],
    [150, 50],
    [300, 0]
  ],
  "lastCommittedPoint": [300, 0],
  "startBinding": null,
  "endBinding": null
}
```

### 5.6 TEXT (Texto)

```json
{
  "type": "text",
  "x": 320,
  "y": 65,
  "width": 422.27734375,
  "height": 48.6,
  "text": "Meu Texto\nCom Múltiplas Linhas",
  "fontSize": 18,                    // Tamanho da fonte (pixels)
  "fontFamily": 6,                   // Família da fonte
  "textAlign": "center",             // Alinhamento horizontal
  "verticalAlign": "middle",         // Alinhamento vertical
  "baseline": 43,                    // Baseline do texto
  "lineHeight": 1.35,                // Altura da linha
  "containerId": null,               // ID do container (se texto em forma)
  "originalText": "Meu Texto\nCom Múltiplas Linhas",
  "autoResize": true                 // Auto-redimensionamento
}
```

**Valores de fontFamily:**
- `1`: Virgil (padrão hand-drawn)
- `2`: Helvetica
- `3`: Cascadia (monospace)
- `4`: Assistant
- `5`: Comfortaa
- `6`: Handlee (script)

**Valores de textAlign:**
- `"left"`: Esquerda
- `"center"`: Centro
- `"right"`: Direita

**Valores de verticalAlign:**
- `"top"`: Topo
- `"middle"`: Meio
- `"bottom"`: Rodapé

---

## 6. SISTEMA DE CORES

Excalidraw usa cores em formato hexadecimal. Paleta recomendada:

### Cores de fundo (background):
```
#a5d8ff - Azul claro
#b2f2bb - Verde claro
#ffc9c9 - Vermelho claro
#ffe8cc - Laranja claro
#ffd8a8 - Laranja pêssego
#fff3bf - Amarelo claro
#e7f5ff - Azul muito claro
#d0ebff - Azul suave
```

### Cores de borda (stroke):
```
#1971c2 - Azul escuro
#2f9e44 - Verde escuro
#c92a2a - Vermelho escuro
#e67700 - Laranja escuro
#fab005 - Amarelo ouro
#495057 - Cinza escuro
#1e1e1e - Preto suave
```

---

## 7. ESTILOS VISUAIS

### 7.1 fillStyle (Preenchimento)

```json
"fillStyle": "solid"      // Sólido
"fillStyle": "hachure"    // Hachuras
"fillStyle": "cross-hatch" // Hachuras cruzadas
```

### 7.2 strokeStyle (Borda)

```json
"strokeStyle": "solid"    // Linha sólida
"strokeStyle": "dashed"   // Linha tracejada
"strokeStyle": "dotted"   // Linha pontilhada
```

### 7.3 roughness (Rugosidade)

Controla o nível de "hand-drawn":
```json
"roughness": 0    // Linhas perfeitas (sem efeito)
"roughness": 1    // Efeito médio
"roughness": 2    // Efeito forte
```

---

## 8. AGRUPAMENTO E ORGANIZAÇÃO

### 8.1 Grupos

Elementos podem ser agrupados usando `groupIds`:

```json
{
  "groupIds": ["group-1", "group-2"]
}
```

### 8.2 Z-Index (Ordenação)

Use o campo `index` para controlar a ordem de sobreposição:

```json
"index": "a0"     // Mais atrás
"index": "a1"
"index": "a2"
"index": "z9"     // Mais na frente
```

---

## 9. BOAS PRÁTICAS PARA CRIAÇÃO PROGRAMÁTICA

### 9.1 Estrutura Recomendada

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [
    // 1. Primeiro: Elementos de fundo (retângulos grandes)
    // 2. Segundo: Conectores (setas, linhas)
    // 3. Terceiro: Elementos pequenos
    // 4. Por último: Textos
  ],
  "appState": {
    "gridSize": 20,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```

### 9.2 Dicas de Posicionamento

- **Margem padrão**: 50px das bordas
- **Espaçamento entre elementos**: 20-30px
- **Grid size**: Use múltiplos de 10 ou 20 para alinhamento
- **Largura típica de caixas**: 150-300px
- **Altura típica de caixas**: 50-150px

### 9.3 Hierarquia Visual

Use estas técnicas para criar hierarquia:

```json
// Título/Header
{
  "strokeWidth": 3,
  "fontSize": 24,
  "fontWeight": "bold"
}

// Elemento principal
{
  "strokeWidth": 2,
  "fontSize": 18
}

// Elemento secundário
{
  "strokeWidth": 1,
  "fontSize": 14
}
```

### 9.4 Convenções de Nomenclatura de IDs

```
title-main
section1-box
section1-title
section2-module-l2
arrow-app-control
```

---

## 10. EXEMPLO COMPLETO: DIAGRAMA DE 3 CAMADAS

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [
    {
      "id": "layer-app",
      "type": "rectangle",
      "x": 50,
      "y": 50,
      "width": 700,
      "height": 120,
      "backgroundColor": "#ffc9c9",
      "strokeColor": "#c92a2a",
      "strokeWidth": 3,
      "fillStyle": "solid",
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "angle": 0,
      "groupIds": [],
      "roundness": {"type": 3},
      "seed": 1,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1,
      "link": null,
      "locked": false
    },
    {
      "id": "layer-app-text",
      "type": "text",
      "x": 70,
      "y": 90,
      "width": 660,
      "height": 40,
      "text": "CAMADA DE APLICAÇÃO",
      "fontSize": 20,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "angle": 0,
      "groupIds": [],
      "roundness": {"type": 2},
      "seed": 1,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1,
      "link": null,
      "locked": false,
      "baseline": 33,
      "containerId": null,
      "originalText": "CAMADA DE APLICAÇÃO",
      "lineHeight": 1.35,
      "autoResize": true
    },
    {
      "id": "arrow-connection",
      "type": "arrow",
      "x": 400,
      "y": 170,
      "width": 0,
      "height": 50,
      "strokeColor": "#495057",
      "backgroundColor": "transparent",
      "strokeWidth": 2,
      "fillStyle": "solid",
      "strokeStyle": "solid",
      "roughness": 0,
      "opacity": 100,
      "angle": 0,
      "groupIds": [],
      "roundness": {"type": 2},
      "seed": 1,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": [],
      "updated": 1,
      "link": null,
      "locked": false,
      "points": [[0, 0], [0, 50]],
      "lastCommittedPoint": null,
      "startBinding": null,
      "endBinding": null,
      "startArrowhead": null,
      "endArrowhead": "arrow"
    }
  ],
  "appState": {
    "gridSize": 20,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```

---

## 11. INTEGRAÇÃO E FERRAMENTAS

### 11.1 VS Code

**Extensão recomendada:**
- Nome: Excalidraw
- ID: `pomdtr.excalidraw-editor`
- Instalação: VS Code Marketplace

**Uso:**
1. Instale a extensão
2. Abra arquivos `.excalidraw` diretamente no editor
3. Edite visualmente
4. Salva automaticamente em JSON

### 11.2 Web

**Acesso direto:**
- URL: https://excalidraw.com
- Carregue arquivos `.excalidraw` via "Open"
- Exporte para PNG/SVG

### 11.3 Programático (npm)

```bash
npm install @excalidraw/excalidraw
```

```javascript
import { Excalidraw } from "@excalidraw/excalidraw";

// Integração em React
<Excalidraw
  initialData={excalidrawData}
  onChange={(elements, appState) => {
    // Salvar mudanças
  }}
/>
```

---

## 12. ATALHOS E DICAS

### Atalhos úteis (no editor visual):

| Ação | Atalho |
|------|--------|
| Selecionar | V ou 1 |
| Retângulo | R ou 2 |
| Elipse | O ou 3 |
| Seta | A ou 4 |
| Linha | L ou 5 |
| Texto | T ou 6 |
| Desenho livre | P ou 7 |
| Apagar | E ou 8 |
| Duplicar | Ctrl+D |
| Agrupar | Ctrl+G |
| Desagrupar | Ctrl+Shift+G |

---

## 13. TROUBLESHOOTING COMUM

### Problema: Elementos não aparecem
- ✅ Verifique se `isDeleted: false`
- ✅ Confirme que `opacity` não está em 0
- ✅ Cheque se há sobreposição (z-index via `index`)

### Problema: Cores não aplicam
- ✅ Use formato hexadecimal: `"#1971c2"` (com #)
- ✅ `backgroundColor` para preenchimento
- ✅ `strokeColor` para borda

### Problema: Texto cortado
- ✅ Use `autoResize: true`
- ✅ Ajuste `width` e `height` manualmente
- ✅ Verifique `lineHeight` (recomendado: 1.35)

### Problema: Setas não conectam
- ✅ Use `startBinding` e `endBinding` com IDs dos elementos
- ✅ Configure `points` corretamente

---

## 14. CUSTOM DATA

Você pode armazenar dados customizados em cada elemento:

```json
{
  "type": "rectangle",
  "id": "element-123",
  "customData": {
    "moduleType": "l2-learning",
    "status": "active",
    "priority": 1
  }
}
```

---

## 15. REFERÊNCIAS E RECURSOS

### Documentação oficial:
- **Website**: https://excalidraw.com
- **Docs**: https://docs.excalidraw.com
- **GitHub**: https://github.com/excalidraw/excalidraw
- **Discord**: Comunidade ativa

### Este projeto:
- **Exemplos**: Ver arquivos `.excalidraw` no diretório do projeto
- **Arquitetura SDN**: `arquitetura-sdn.excalidraw`
- **Mapa Mental**: `mapa-mental-completo.excalidraw`
- **Camadas**: `camadas-arquitetura-sdn.excalidraw`

---

## 16. CHECKLIST PARA NOVOS DIAGRAMAS

Ao criar um novo diagrama:

- [ ] Definir propósito e público-alvo
- [ ] Escolher paleta de cores consistente
- [ ] Estruturar hierarquia visual (títulos → containers → elementos)
- [ ] Usar grid para alinhamento (múltiplos de 20px)
- [ ] Adicionar textos explicativos
- [ ] Testar legibilidade em diferentes tamanhos
- [ ] Exportar para PNG/SVG para documentação
- [ ] Salvar fonte `.excalidraw` para edição futura
- [ ] Documentar convenções usadas (se customizado)

---

**Fim do Guia**

*Última atualização: 2025-10-16*
*Autor: Claude Code AI Assistant*
*Projeto: Infraestrutura SDN em Hardware Barato - Trabalho Final*
