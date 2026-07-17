# QrCodeMatrix

Uma implementação leve, robusta e independente (zero dependências) para geração de matrizes de códigos QR (QR Code) diretamente em JavaScript/React. 

Esta função calcula a distribuição geométrica exata e os blocos de correção de erro Reed-Solomon, retornando uma matriz bidimensional (`Array<Array<number | null>>`) representando os módulos pretos, brancos e áreas funcionais do QR Code.

---

## Características

*  **Zero Dependências:** Funciona de forma standalone sem inflar seu `package.json`.
*  **Pronto para React / Next.js:** Perfeito para renderizar componentes visuais com `<svg>`, `<canvas>` ou divs flexíveis.
*  **Suporte a UTF-8:** Codificação inteligente capaz de lidar com caracteres especiais, emojis e acentuação.
*  **Correção de Erros Avançada (Reed-Solomon):** Implementação nativa compatível com os 4 níveis padrão (L, M, Q, H).
*  **Otimização Automática:** Seleciona automaticamente a menor dimensão (versão de 1 a 40) necessária para acomodar seus dados.

---

##  Instalação

Como o código é fornecido como uma única função auto-contida, você pode simplesmente copiá-lo para a sua base de código, por exemplo em: `src/components/QrCodeMatrix.jsx`.

---

##  Como Usar

### 1. Integração com React (`<svg>`)
Use a matriz retornada por `QrCodeMatrix` para desenhar dinamicamente um QR Code vetorial de alta definição com SVG:

```javascript
import React from 'react';
import { QrCodeMatrix } from './QrCodeMatrix';

export const QrCodeComponent = ({ text = "https://github.com", size = 250 }) => {
  // Gera a matriz (ex: 2 = Nível Q de Correção de Erro)
  const matrix = QrCodeMatrix({ data: text, correctLevel: 2 });
  const numModules = matrix.length;
  const cellSize = size / numModules;

  const rects = [];

  for (let r = 0; r < numModules; r++) {
    for (let c = 0; c < numModules; c++) {
      const cellValue = matrix[r][c];
      
      // Qualquer valor maior que 0 ou ímpar representa uma célula ativa
      const isDark = cellValue !== null && cellValue > 0 && cellValue !== 3; // Adapte de acordo com a sua regra de pintura

      if (isDark) {
        rects.push(
          <rect
            key={`${r}-${c}`}
            x={c * cellSize}
            y={r * cellSize}
            width={cellSize + 0.1} // +0.1 evita frestas de renderização subpixel
            height={cellSize + 0.1}
            fill="#1A1A1A"
          />
        );
      }
    }
  }

  return (
    <svg width={size} height={size} viewBox={`0 0 ${size} ${size}`} style={{ background: '#FFF', padding: '10px', borderRadius: '8px' }}>
      {rects}
    </svg>
  );
};
```

---

##  API & Configurações

A função aceita um objeto com as seguintes propriedades:

```javascript
QrCodeMatrix({ data: "texto", correctLevel: 2 })
```

| Propriedade | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `data` | `string` | **Obrigatório** | Os dados textuais (ou URL) que serão embutidos no QR Code. |
| `correctLevel` | `number` | `2` | O nível de redundância para correção de erros (ver tabela abaixo). |

### Níveis de Correção de Erro (`correctLevel`)

| Valor | Nível | Capacidade de Recuperação | Ideal para |
| :--- | :--- | :--- | :--- |
| **`1`** | **L** (Low) | Recupere até ~7% de perda | Telas limpas, dados longos. |
| **`0`** | **M** (Medium) | Recupere até ~15% de perda | Configuração padrão mais comum. |
| **`3`** | **Q** (Quarter) | Recupere até ~25% de perda | Ambientes com pequenas marcas/logos. |
| **`2`** | **H** (High) | Recupere até ~30% de perda | Impressão física sujeita a rasgos/sujeira. |

---

## Entendendo a Matriz de Saída

A matriz retornada possui dimensões `N x N` (onde `N` varia de 21 a 177, dependendo do volume de dados). Cada elemento da matriz representa o estado e a semântica do módulo na coordenada correspondente:

* `0`: Módulo de fundo/branco desativado.
* `1` / `2` / `4` / `5` / `6` / `7`: Módulos pretos ou de posicionamento ativo (padrões de alinhamento, sincronia ou dados).
* `null`: Espaço vazio ou não atribuído.

---

##  Detalhes de Implementação (Sob o Capô)

A lógica interna foi desenvolvida baseando-se nas especificações internacionais do formato QR Code (ISO/IEC 18004):
1. **Conversão UTF-8:** Transforma strings Javascript em bytes compatíveis com 8-bit antes da análise de tamanho.
2. **Buffer de Bits (`QRBitBuffer`):** Compacta os bytes no formato contínuo de bits exigido pelo padrão.
3. **Gerador Polinomial (`QRPolynomial` & `QRMath`):** Cria os polinômios geradores usando aritmética de Campos de Galois ($GF(2^8)$).
4. **Mascaramento:** Testa automaticamente os 8 padrões de máscara (`PATTERN000` a `PATTERN111`) escolhendo o que resulta em menos pontos de penalidade (`getLostPoint`), otimizando a legibilidade por scanners.

---

##  Licença

Este projeto está sob a licença MIT. Sinta-se livre para usar, modificar e distribuir em seus projetos comerciais ou pessoais!
