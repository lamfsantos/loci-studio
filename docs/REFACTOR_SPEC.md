# Spec de Refatoração — Evolução para Viewer Genérico de Sprites 2D

> **Status:** Draft / Planejamento  
> **Data:** 2026-12-26  
> **Contexto:** Transferência do repositório de `Loci2D/loci-studio` para `lamfsantos/loci-studio`

---

## 1. Contexto e Histórico

Em dezembro de 2026, durante a organização da página inicial e da recepção da organização **`Loci2D`** no GitHub, este repositório foi **transferido de `Loci2D/loci-studio` para `lamfsantos/loci-studio`**.

### Por que o repositório saiu da organização `Loci2D`?
- A org `Loci2D` precisava manter o foco claro nos seus pilares públicos:
  - **`loci2d`** (core da engine / servidor autoritativo e determinístico em Rust)
  - **`sdk-love2d`** (SDK oficial para Love2D)
  - **`loci-arena`** (primeira implementação real de jogo)
- O `loci-studio` nasceu acoplado ao fluxo interno de sprites do `loci-arena` (PixelLab 32px, 8 direções, convenções da personagem Arya, notas para Trello), e não como uma ferramenta genérica da engine.
- Em vez de arquivar ou descartar o projeto, a decisão foi movê-lo para o perfil pessoal para que ele possa ser refatorado com calma em uma **ferramenta genérica e reutilizável para inspeção de sprites 2D**, sem depender de `loci2d` ou `loci-arena`.

---

## 2. Diagnóstico dos Problemas Atuais

Uma revisão do código revelou cinco problemas principais que impedem adoção externa e dificultam até o uso interno:

### 2.1. Acoplamento rígido a 8 direções
- `src/character_loader.lua` fixa `CharacterLoader.DIRECTIONS` com 8 direções, implementa `angle_to_direction` com setores de 45° e assume `"south"` como fallback.
- `src/anim.lua` e `src/screen_arena.lua` (`DIR_LABELS`) também assumem 8 direções.
- **Consequência prática:** se um jogo decide mudar de 8 direções para **2 direções** (`south-east` e `south-west`, estilo *Vampire Survivors*, com espelhamento horizontal para reduzir carga de arte), a ferramenta exige refatoração em múltiplos arquivos.

### 2.2. Nomes de estado fixos em português
- `src/character_loader.lua` (linhas 118–134) identifica papéis de estado via `if/elseif` com strings fixas em português:
  - `rotacao` / `idle` / `parado`
  - `andando` / `walk`
  - `correndo` / `run`
  - `ataque` / `attack`
  - `ataque_furia` / `furia`
  - `morte` / `death`
  - `espada_voa` / `voa` / `projetil`
- `src/screen_arena.lua` (linha 97) ainda força `state_walk = "andando"` diretamente no `init`.
- **Consequência prática:** qualquer sprite com convenção de nomes diferente não funciona corretamente sem alterar código.

### 2.3. Mistura de inspeção de sprites com simulação de gameplay
- Hoje o app tenta simular conceitos de jogo (slots de skill `melee` / `projectile` / `dash` / `area`, lunge, velocidade em `px/s`, exportação de config específica) antes de ser um bom viewer.
- `config_export.lua` gera tabelas Lua soltas (`CHARACTER_CONFIG`, `SKILLS_CONFIG`) que não são consumidas automaticamente pelo `loci-arena` nem seguem um formato padrão.
- **Consequência prática:** a ferramenta acaba atuando como uma "mini-engine paralela" que fica desatualizada toda vez que o design do jogo muda.

### 2.4. Fricção de uso elevada
- Para testar um sprite exportado do PixelLab, o usuário precisa:
  1. ter o **Love2D** instalado;
  2. clonar o repositório;
  3. descompactar os assets em `sprites/characters/<nome>/`;
  4. executar `./run.sh` ou `run.bat`.
- Para um preview visual rápido, esse custo de entrada é alto demais — especialmente quando artistas já possuem previews nativos no navegador.

### 2.5. Documentação e descoberta
- O `README.md` está apenas em português (sem versão em inglês).
- Contém referências internas do `loci-arena` (Arya, Trello, legado 16x16).
- Não possui screenshot/GIF demonstrando a interface e o uso real.

---

## 3. Princípio Norteador da Refatoração

> **O viewer não deve conhecer as regras do jogo.**  
> Ele deve ser **orientado a dados**: lê o que existe no asset e adapta a interface dinamicamente, sem exigir nomes fixos de estado ou número fixo de direções.

### Não-objetivos
- Não tentar replicar física, combate, rede ou loop completo de nenhum jogo específico.
- Não exigir que artistas renomeiem pastas/estados para uma convenção proprietária apenas para visualizar sprites.

---

## 4. Propostas de Correção (Arquitetura Alvo)

### 4.1. Carregador orientado a dados (`character_loader.lua`)
- **Estados dinâmicos:** popular a lista de estados diretamente a partir das chaves/pastas encontradas no `metadata.json` (ou estrutura de subpastas com PNGs), removendo a detecção obrigatória por `if/elseif` em português.
- **Direções auto-detectadas:** descobrir quais direções realmente existem no asset carregado:
  - 8 direções → rotação completa de 360°.
  - 4 direções → cardeais ou diagonais.
  - 2 direções (ex.: `south-east` / `south-west`) → alternância esquerda/direita.
  - 1 direção + opção de **espelhamento horizontal (`flip X`)** → cobre estilo *Vampire Survivors* sem nenhum código especial.
- **Fallback dinâmico:** usar a primeira direção disponível em vez de assumir `"south"`.
- **Suporte opcional a spritesheets:** avaliar leitura de spritesheet em grade (`frame_w x frame_h`) além de pastas PixelLab.

### 4.2. Separação entre Viewer Puro e Modo Playground
- **Modo Viewer (principal):** foco total em inspeção — lista de estados encontrados, seletor de direções disponíveis, toggle de `flip X`, play/pause, FPS, navegação quadro a quadro, zoom e cor de fundo/grid.
- **Modo Playground / Arena (opcional):** quando o usuário quiser testar movimentação com WASD, **ele mesmo escolhe em dropdowns** qual estado detectado representa:
  - `Idle`
  - `Move`
  - `Action` (opcional)
- Remover qualquer atribuição hardcoded como `state_walk = "andando"`.

### 4.3. Exportação agnóstica
- Em vez de `CHARACTER_CONFIG` / `SKILLS_CONFIG` específicos do `loci-arena`, exportar um formato simples e genérico (ex.: JSON e/ou Lua) contendo apenas o que foi inspecionado:
  - estados encontrados e quantidade de frames
  - direções disponíveis e uso de `flip X`
  - FPS recomendado e tamanho base do frame
- Manter opcionalmente uma camada de preset/template se algum projeto específico precisar de exportação customizada.

### 4.4. Experiência de importação e distribuição *zero-install*
- **Drag & drop / seletor de pasta:** permitir arrastar uma pasta ou `.zip` exportado do PixelLab direto na janela do app (usando `love.directorydropped` / `love.filedropped`).
- **Releases empacotadas via GitHub Actions:** gerar executáveis standalone com Love2D (Windows `.exe`/`.zip`, Linux `.AppImage`, macOS) para eliminar o pré-requisito de instalação.
- **Avaliar build web (`love.js`):** permitir abrir o viewer direto no navegador sem download.

### 4.5. Identidade, documentação e apresentação
- Definir se o nome `loci-studio` será mantido ou alterado para algo desvinculado da marca `Loci2D`.
- Reescrever `README.md` em inglês como idioma principal + `README.pt-BR.md` como secundário, removendo referências a Arya, Trello e `loci-arena`.
- Documentar claramente os formatos de importação suportados (PixelLab `metadata.json`, pasta de frames, e o que mais for adicionado).
- Adicionar GIF/screenshot curto mostrando a ferramenta em ação.

---

## 5. Plano de Implementação Sugerido (por Fases)

### Fase 1 — Desacoplamento Core (Mínimo Viável)
- [ ] Refatorar `src/character_loader.lua` para auto-detectar estados e direções sem nomes hardcoded.
- [ ] Remover fallbacks fixos para `"south"` e `state_walk = "andando"`.
- [ ] Atualizar `src/anim.lua` para respeitar as direções disponíveis do asset e suportar `flip X`.
- [ ] Validar com pelo menos 3 casos de teste: 8 direções (PixelLab), 2 direções (`south-east`/`south-west`), e 1 direção + `flip X`.

### Fase 2 — Separação Viewer vs. Playground
- [ ] Reorganizar a tela principal como Viewer puro (estados dinâmicos, direções detectadas, `flip X`, play/pause, FPS, frame-by-frame).
- [ ] No modo Playground/Arena, adicionar mapeamento manual (dropdowns) para `Idle` / `Move` / `Action`.
- [ ] Revisar ou simplificar `config_export.lua` para um formato JSON/Lua genérico.

### Fase 3 — Usabilidade e Distribuição Zero-Install
- [ ] Implementar drag & drop (`love.directorydropped` / `love.filedropped`).
- [ ] Configurar workflow de GitHub Actions para releases standalone (Linux/Windows).
- [ ] Avaliar viabilidade de deploy web com `love.js`.

### Fase 4 — Documentação e Polimento
- [ ] Decidir nome final do repositório/projeto.
- [ ] Reescrever `README.md` (EN) + `README.pt-BR.md` (PT-BR) sem dependências de `loci-arena`.
- [ ] Incluir guia objetivo de formatos suportados e screenshot/GIF.

---

## 6. Questões em Aberto

1. **Manter o nome `loci-studio` ou renomear?** Como o repositório saiu da org `Loci2D`, faz sentido avaliar um nome mais genérico e autoexplicativo.
2. **Manter retrocompatibilidade com PNG avulso 16x16?** Pode ser mantido apenas como um caso particular de "1 estado, 1 direção, 1 frame" sem lógica especial.
3. **Priorizar desktop empacotado ou versão web (`love.js`)?** Para máxima adoção de artistas, web ganha em zero-fricção, mas desktop empacotado tem menor esforço inicial com o código Love2D atual.
4. **Manter os slots de habilidade (melee/dash/area/projectile) no playground?** Avaliar se agregam valor ou se devem sair do escopo para simplificar a manutenção.
