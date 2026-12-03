# Revisão de acessibilidade — Entrega 3

## Contraste de cor (WCAG 2.1 AA)
Mínimos: 4,5:1 para texto normal e 3:1 para elementos não textuais (bordas, foco).

| Par de cores | Razão | Mínimo | Resultado |
|---|---|---|---|
| Texto `#1f2933` / fundo branco | 14,76:1 | 4,5 | Passa |
| Link `#9a3412` / branco | 7,31:1 | 4,5 | Passa |
| Link `#9a3412` / fundo do aside `#fff7ed` | 6,88:1 | 4,5 | Passa |
| Botão: branco / `#9a3412` | 7,31:1 | 4,5 | Passa |
| Botão (hover): branco / `#7c2d12` | 9,37:1 | 4,5 | Passa |
| Menu e rodapé: branco / `#1f2933` | 14,76:1 | 4,5 | Passa |
| Borda de campos e cards `#6b7280` / branco | 4,83:1 | 3 | Passa |
| Erro: `#b91c1c` / `#fef2f2` | 5,91:1 | 4,5 | Passa |
| Foco azul `#1d4ed8` / branco | 6,70:1 | 3 | Passa |
| **Foco azul `#1d4ed8` / cabeçalho escuro** | **2,20:1** | 3 | **Falhava** |
| Foco amarelo `#fde047` / cabeçalho escuro (correção) | 11,19:1 | 3 | Passa |

**Problema encontrado e corrigido:** o contorno de foco azul quase não aparecia sobre o
cabeçalho e o rodapé escuros. Nesses locais o foco agora é amarelo.

## Outras correções
- Foco com `:focus-visible` (aparece no teclado, não no clique do mouse).
- Erros do formulário com texto + ícone "⚠" + borda: a cor não é o único sinal (WCAG 1.4.1).
- Mensagens e dicas ligadas aos campos com `aria-describedby`.
- Grupo de rádio com `fieldset` + `legend`.
- `autocomplete` nos campos de nome, e-mail e telefone.
- `nav aria-label="Principal"` e `aria-current="page"` no link da página atual.
- Links repetidos ("Ver detalhes", "Pedir orçamento") ganharam o nome do produto para leitores de tela.
- Áreas de toque do menu e das categorias com pelo menos 44 px de altura.
- `prefers-reduced-motion` respeitado.

## Como testar
1. Navegue só com Tab/Shift+Tab: o foco deve ser sempre visível.
2. Em `contato.html`, clique em "Enviar pedido" com o formulário vazio: o envio é bloqueado.
3. Redimensione de 320 px a 1280 px: não deve haver barra de rolagem horizontal.
