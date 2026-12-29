# Super admin: plano do design

Situação em 29/12/2026: **pausado a pedido do usuário.** Para retomar, vá direto a [Onde paramos](#onde-paramos).

## O que é

Painel do dono da plataforma, com acesso a todas as redes. Será um projeto novo, separado do `diceduc-web`, com layout e cores próprios. **Por enquanto só o design no Figma: não criar projeto.**

- Arquivo: [DICEDUC - Super admin (modelos)](https://www.figma.com/design/cMw3pQfGqz8VP3n0Bv955L), `fileKey` `cMw3pQfGqz8VP3n0Bv955L`, time "estudo"
- Páginas: `Telas` (`0:1`) e `Componentes` (`7:254`)
- O usuário escolheu o modelo "Mapa" entre seis. Os outros cinco foram apagados.
- **Referência de tudo:** tela `01 Mapa` (`2:636`).

## Como trabalhar

A sessão principal pensa, especifica e confere. Um subagente Sonnet 5.6 desenha, com pedido fechado (ids, medidas e textos), para economizar tokens.

O agente deve carregar as skills `figma:figma-use` e `figma:figma-generate-design` antes de usar `use_figma`. Cuidados aprendidos:

- Um `use_figma` que falha é desfeito por inteiro.
- Ao procurar nó por nome, filtrar também por `type`: o texto "Acessos" do menu tem o mesmo nome do quadro "Acessos".
- Toda chamada começa na primeira página. Trocar de página antes de criar ou ler.

## Regras visuais

**Fonte:** Bricolage Grotesque. Título da página 38 Bold (28 no celular); subtítulo 17 Regular; seção 18 SemiBold; linha 15 SemiBold; apoio 14 Regular. Mínimo 13.

**Cores:** sempre pelas variáveis da coleção `Cores`.

| Variável | Valor | Uso |
|---|---|---|
| `bg` | `#F4F2FB` | fundo da página |
| `white` | `#FFFFFF` | campos e seletores |
| `ink` | `#1D1440` | texto |
| `soft` | `#625A85` | texto de apoio |
| `line` | `#D8D1F0` | linhas e bordas |
| `v1` | `#2F1A8A` | ação principal, item ativo, blocos |
| `v2` | `#4A2FBD` | ação em texto, blocos |
| `v3` | `#6A52CF` | blocos |
| `v4` | `#CFC5F7` | menu ativo, etiqueta neutra, barras, blocos |
| `alert` / `alertBg` | `#B42B1C` / `#FFE0DA` | suspensão, erro, perigo |
| `onV` / `onVsoft` | `#FFFFFF` / `#E1DAFF` | texto sobre violeta |

`cap` (`#1D1440`) sobrou das legendas dos modelos e pode ser removida se nada a usar.

**Formas:** pílula em menu, botão, campo, filtro e etiqueta; bloco do mapa com raio 8. Botão e campo com 44 de altura. Listas são linhas de 1px sobre o fundo. Sem sombra (só em diálogo), sem degradê, sem cartão em volta de seção, sem rótulo em caixa alta, sem "→" nem "·".

**Estrutura:** computador 1440x1000, menu de 208, conteúdo com margens 32/32/28/32 e espaço 24. Celular 390x844, margem 16, topo de 56.

**Textos:** português simples e frases curtas. Dados sempre fictícios; e-mails com final `.example`.

## Onde paramos

O agente foi interrompido no meio. O estado abaixo foi lido direto do Figma depois da parada.

### Componentes (página `Componentes`)

| Componente | Id | Variantes | Situação |
|---|---|---|---|
| Menu lateral | `7:259` | Mapa, Escolas, Acessos, Auditoria | com defeito, ver pendência 2 |
| Botão | `7:268` | Principal, Secundário, Perigo, Texto | feito |
| Campo | `7:282` | Vazio, Preenchido, Erro | feito |
| Etiqueta | `7:287` | Neutra, Alerta | feito |
| Filtro | `7:296` | Normal, Ativo | feito |

### Telas

| Tela | Id | Situação |
|---|---|---|
| 01 Mapa | `2:636` | aprovada; o menu ainda não é instância do componente |
| 02 Entrar | `7:297` | desenhada, na **página errada** (`Componentes`) |
| 03 Rede aberta | `7:320` | desenhada, na **página errada**; o menu é um quadro solto |
| 04 Cadastrar rede | `8:2` | desenhada |
| 05 Escolas | `8:134` | desenhada |
| 06 Acessos | `9:182` | desenhada |
| 07 Auditoria | `9:410` | desenhada |
| 08 Mapa, celular | não existe | **não iniciada** |
| 09 Rede aberta, celular | não existe | **não iniciada** |

As telas 02 a 07 foram vistas só em imagem reduzida, sem conferência final, e o usuário ainda não as aprovou.

### Pendências, na ordem

1. [ ] Levar `02 Entrar` (x=1540, y=0) e `03 Rede aberta` (x=3080, y=0) para a página `Telas`. As posições estão livres.
2. [ ] Corrigir o `Menu lateral`: na página `Componentes`, itens aparecem em preto (na variante Mapa, o item ativo vira uma faixa preta). As variáveis certas estão ligadas, mas a cor gravada é preta; tentar ligar as cores de novo. Nas telas 04 a 07 as instâncias aparecem certas.
3. [ ] Trocar o menu de `01 Mapa` e de `03` por instância do componente, sem mudar a aparência.
4. [ ] Desenhar `08` em x=0, y=2200 e `09` em x=490, y=2200 (especificação abaixo).
5. [ ] Conferir as telas 02 a 07 em tamanho real: texto cortado, colunas alinhadas, contraste e fonte.
6. [ ] Mostrar ao usuário e esperar a aprovação.

### Especificação do que falta desenhar

**08 Mapa, celular** (390). Topo de 56: botão de menu, "Diceduc" e iniciais AC. Título "19.854 alunos em 48 escolas" em 28. Mapa vertical de 358 por cerca de 420, proporcional, com as 8 redes e os números da `01`; os blocos pequenos dividem a última linha e nenhum texto pode ficar cortado. Abaixo, "Precisam de você" com os 3 itens da `01`, com a ação embaixo do texto.

**09 Rede aberta, celular** (390). Topo com voltar. Mesmo conteúdo da `03`: título em 28, "Entrar como administrador" na largura toda, "Editar" e "Suspender rede" lado a lado. Escolas em lista (nome, alunos e barra `v4` proporcional), com 6 linhas e "Mostrar as outras 8 escolas".

## Depois da aprovação

- Telas de Pessoas, Acadêmico, Financeiro, Privacidade e Sistema.
- Diálogos: suspender rede e senha temporária do administrador.
- Restante do celular e tema escuro.
- Antes de criar o projeto: conferir na API o que já existe. "Entrar como" e suspender rede foram desenhados sem essa conferência.
