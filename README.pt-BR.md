# skill-stickman-shorts

[English](README.md) | Português

Um plugin do Claude Code com uma skill, `stickman-shorts`.

Faz um short animado sem rosto (boneco de palito ou personagens 2D simples) com ferramentas grátis. O Claude escreve a história, o elenco, os prompts de personagens e de clipes, a narração, o prompt da thumbnail, cinco títulos e a descrição, e salva tudo em um arquivo Markdown. Depois guia você nos passos manuais no Google Flow, ElevenLabs, uma ferramenta de música e CapCut.

## Vídeos de origem

Esta skill foi aprendida de dois vídeos (ela escreve os próprios prompts; os prompts mestre dos criadores não foram mostrados):


## Requisitos

- [Claude Code](https://docs.claude.com/en/docs/claude-code)
- Contas grátis das ferramentas que você usa à mão: Google Flow (imagens e clipes), ElevenLabs (narração), Gemini ou outra ferramenta de música, e CapCut ou outro editor.

## Instalação

**Opção A: dentro do Claude Code** (digite na caixa de conversa):

```
/plugin marketplace add lukeware-hub/skill-stickman-shorts
/plugin install skill-stickman-shorts@skill-stickman-shorts
```

**Opção B: pelo terminal:**

```
claude plugin marketplace add lukeware-hub/skill-stickman-shorts
claude plugin install skill-stickman-shorts@skill-stickman-shorts
```

**Opção C: peça ao Claude.** Diga: "instale o plugin skill-stickman-shorts do marketplace lukeware-hub/skill-stickman-shorts".
O Claude roda os comandos da opção B.

Depois **abra uma nova sessão do Claude Code** (ou reinicie o app) para a skill carregar. Confira com
`claude plugin list`: deve aparecer `skill-stickman-shorts@skill-stickman-shorts`, status enabled.

## Como usar

Peça ao Claude Code com suas palavras; a skill é escolhida pela descrição. Exemplos:

- "faz um short de boneco de palito sobre a história do Egito"
- "cria um vídeo animado de stickman com IA grátis"
- "roteiro e prompts para Google Flow de um canal dark animado"

O Claude pergunta a duração (30 s a 1 min), o idioma e o tema (ou sugere 10 ideias), escreve o pacote e depois guia você pelas ferramentas.

## Limites

- O Claude não gera o vídeo: você roda Google Flow, ElevenLabs e CapCut manualmente.
- Créditos grátis e nomes de ferramentas ou modelos (Omni Flash, Nano Banana etc.) mudam sempre; use o equivalente atual.
- Tudo é gerado por IA: marque como conteúdo sintético ou alterado ao publicar.

## Atualizar e desinstalar

Atualizar (depois abra uma nova sessão):

```
claude plugin marketplace update skill-stickman-shorts
claude plugin update skill-stickman-shorts@skill-stickman-shorts
```

Desinstalar:

```
claude plugin uninstall skill-stickman-shorts@skill-stickman-shorts
claude plugin marketplace remove skill-stickman-shorts
```

## Licença

[MIT](LICENSE)
